# CR-011: Inline Plain-Text Highlight Notes in `#highlight-popover`

- **ID**: `CR-011`
- **Status**: Implemented
- **Extends**: [CR-010: Minimalist On-Page 3-Color Text Highlights](../highlights/README.md)

## 1. Baseline Traceability Matrix

| Affected Baseline Section | Baseline Behavior | Amended Behavior (`CR-011`) |
| --- | --- | --- |
| [SPEC §1 Non-Goals](../SPEC.md#v1-non-goals-out-of-scope) | Highlight notes/comments out of scope (`CR-010`). | Adds minimalist inline plain-text notes attached to highlights inside `#highlight-popover`; sidebars/drawers, rich formatting, undo/redo, and PDF mutation remain out of scope. |
| [SPEC §4 IPC Contract](../SPEC.md#4-ipc-contract) | Highlight CRUD covers `get_highlights`, `create_highlight`, `update_highlight_color`, `delete_highlight`. | Extends `HighlightRecord` with optional `note?: string \| null` and adds `update_highlight_note`. |
| [SPEC §5 Aesthetic Direction](../SPEC.md#aesthetic-direction) | `#highlight-popover` shows `[Yellow \| Green \| Pink \| Copy \| Delete]`. | Adds a **Note** toggle button (`#highlight-note-btn`) inside `#highlight-popover` (`[Yellow \| Green \| Pink \| Note \| Copy \| Delete]`) expanding an inline `272px` auto-saving note editor while keeping PDF pages visually clean. |
| [SPEC §5 Frontend Modules](../SPEC.md#frontend-module-structure-src) | Popover icons include `CopyIcon.svelte` and `TrashIcon.svelte`. | Adds `src/components/icons/NoteIcon.svelte`, `src/components/HighlightNotePreview.svelte`, and extends `HighlightPopover.svelte`, `src/lib/domain/highlights.ts`, `src/lib/engines/highlight-layer.ts`, and `src/lib/state/actions.ts`. |
| [SPEC §5 Keyboard Shortcuts](../SPEC.md#keyboard-shortcuts) | `Esc` closes open `#highlight-popover` from non-editable targets. | `Esc` and `Ctrl+Enter` inside `#highlight-note-input` flush pending auto-saves and close `#highlight-popover`, returning focus to `#viewport`; `Delete`/`Backspace`/`1`/`2`/`3`/`Enter` remain native inside `<textarea>`. |

---

## 2. Persistence Schema & Rust Backend (`src-tauri/src/highlights.rs`)

- Keeps `HIGHLIGHTS_SCHEMA_VERSION = 1` with 100% backward compatibility for existing `<app_data_dir>/highlights/<fingerprint>.json` files:
  ```rust
  pub const MAX_NOTE_BYTES: usize = 32_768;

  pub struct HighlightRecord {
      pub id: String,
      pub color: HighlightColor,
      pub segments: Vec<HighlightSegment>,
      pub quote: String,
      #[serde(default, skip_serializing_if = "Option::is_none")]
      pub note: Option<String>,
      pub created_at_unix: u64,
      pub updated_at_unix: u64,
  }
  ```
- **Sanitization invariants**:
  - Line endings `\r\n` and `\r` normalize to `\n`.
  - Notes exceeding `MAX_NOTE_BYTES` (`32_768` bytes) truncate cleanly on a UTF-8 char boundary.
  - Empty or whitespace-only notes collapse to `None` and omit `"note"` from serialized JSON.
  - `HighlightStore::update_note(&self, fingerprint, id, note)` acquires the store lock, returns an idempotent no-op without rewriting disk when the sanitized note is unchanged, and otherwise writes atomically via `.tmp` + `sync_all()` + `fs::rename`.

---

## 3. Tauri IPC Contract (`src-tauri/src/commands.rs`, `src/lib/ipc/`)

| Command | Input Payload | Output | Behavior |
| --- | --- | --- | --- |
| `update_highlight_note` | `{ fingerprint: String, id: String, note: Option<String> }` | `HighlightRecord` | Runs `HighlightStore::update_note` via `spawn_blocking`; returns `ReaderError::InvalidHighlight` if fingerprint/ID is invalid or highlight is missing. |

---

## 4. Auto-Save Lifecycle & Concurrency (`src/lib/state/actions.ts`)

- Plain multiline edits call `actions.updateHighlightNote(documentId, highlightId, draft)`:
  - Updates `doc.highlights.items` optimistically across all open tabs sharing `documentFingerprint` **without** repainting `.highlight-layer`.
  - Coalesces keystrokes over `HIGHLIGHT_NOTE_DEBOUNCE_MS` (`400ms`) before invoking `update_highlight_note`.
  - Guarantees immediate flush (`flushPendingHighlightNotes`) on collapsing the note panel, switching highlights, closing `#highlight-popover`, scrolling/zooming/navigating, switching/closing tabs, and `beforeunload` (`flushActiveReadingState`).
- **Conflict-free mutations**:
  - `recolorHighlight` and `updateHighlightNote` use independent mutation sequence counters and field-scoped reconciliation so concurrent recolors and note edits never clobber one another.
  - `deleteHighlight` cancels any pending debounced note save immediately.
  - `clearHighlightNote` cancels any pending debounce, persists `null` immediately, and collapses the note panel.
  - Failed saves roll back `note` to the last committed value, increment `store.highlightNoteSyncSeq` so the popover resyncs, and surface a plain sentence-case workspace banner.

---

## 5. Popover UI & Keyboard Rules (`src/components/HighlightPopover.svelte`, `src/lib/engines/shortcuts.ts`)

- **PDF page restraint**: `.highlight-layer` stays completely free of note badges or underlines.
- **Compact vs. auto-expanded opening**:
  - Clicking a highlight **without** a note opens the compact popover bar `[● Yellow | ● Green | ● Pink] | [Note] [Copy] [Delete]` (`title="Add note"`).
  - Clicking a highlight that **already has a note** immediately opens `#highlight-popover` with `#highlight-note-panel` expanded so the note is visible and editable without an extra click (`#highlight-note-btn` displays `aria-pressed="true"` + the `5px` `--accent-cobalt` indicator dot and can still collapse the panel via `Hide note`).
- **Expanded inline note card** (`272×165px` default & minimum, user-movable & resizable within `.viewport-host`):
  - Top rail (`.popover-bar`) balances color swatches left and tool buttons right (`#highlight-note-btn` marked `aria-pressed="true"` / `aria-expanded="true"`), and acts as a drag handle when pressing and holding outside buttons (clamped inside `.viewport-host`, double-click empty bar space to snap back to the highlight anchor).
  - Plain borderless `<textarea id="highlight-note-input">` (`flex: 1`, auto-focused with caret at end) stretches to fill resized dimensions cleanly; users can drag the bottom-right corner grip (`#highlight-popover-resize-handle`, double-click to reset to minimum) or the right/bottom edges while keeping the popover clamped inside `.viewport-host`. Every newly opened or re-expanded note starts at the default minimum size (`272×165px`), and `ResizeObserver` on `#highlight-popover` keeps clamping and above/below flipping accurate across compact ↔ expanded transitions.
  - Quiet `24px` bottom row displays blank at rest (`"Saving…"` / `"Saved"` during/after edits) on the left and `"Remove note"` on the right when content exists.
- **Quick read-only hover preview (`#highlight-note-preview`)**:
  - Hovering over a highlight that already has a note shows a compact, non-interactive (`pointer-events: none`, `role="tooltip"`, `z-index: 14`) note preview after a `180ms` hover-intent delay (swapping immediately when gliding between two noted highlights).
  - Pure note content only (capped at `4` lines / `280` chars with ellipsis via `formatHighlightNotePreview`), styled with a `3px` left accent border matching the highlight's color (`yellow`/`green`/`pink`) and anchored via `computePopoverPosition` (`gap: 6px`).
  - Completely silent for highlights without notes, and suppressed/dismissed immediately while `#highlight-popover` is open, on primary `pointerdown`, during active text selection or drag, over PDF `/Link` annotations, and on scroll/zoom/resize/tab switch.
- **Keyboard handling**:
  - `Esc` inside `#highlight-note-input` flushes pending note saves, closes `#highlight-popover` (Step 2 of the `Esc` ladder, ahead of `SearchBar` and Highlighter Mode), blurs `<textarea>`, and returns focus to `#viewport`.
  - `Ctrl+Enter` / `Cmd+Enter` inside `#highlight-note-input` (guarded against IME composition) flushes and closes `#highlight-popover`.
  - `Delete`, `Backspace`, `1`/`2`/`3`, `Enter`, and `PageUp`/`PageDown`/`Home`/`End` behave natively inside `<textarea>`.
