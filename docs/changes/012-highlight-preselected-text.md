# CR-012: One-Shot Highlighting of Pre-Selected Text

- **ID**: `CR-012`
- **Status**: Implemented
- **Extends**: [CR-010: Minimalist On-Page 3-Color Text Highlights](../highlights/README.md)

## 1. Baseline Traceability Matrix

| Affected Baseline Section | Baseline Behavior | Amended Behavior (`CR-012`) |
| --- | --- | --- |
| [SPEC §5 Aesthetic Direction](../SPEC.md#aesthetic-direction) | Clicking `#highlight-mode-btn` strictly toggles Highlighter Mode and clears any active text selection (`CR-010`). | Clicking `#highlight-mode-btn` while a visible PDF text selection exists inside `#viewport` performs a one-shot highlight using `activeHighlightColor`, clears the selection, and leaves `highlighterMode` unchanged; when no visible selection exists, toggles Highlighter Mode as before. Normal Reading Mode remains completely free of automatic selection popovers. |
| [SPEC §5 Keyboard Shortcuts](../SPEC.md#keyboard-shortcuts) | `Ctrl+Shift+H` strictly toggles Highlighter Mode (`CR-010`). | `Ctrl+Shift+H` highlights a visible pre-selected PDF passage one-shot (preserving current `highlighterMode`), and toggles Highlighter Mode whenever no visible highlightable selection exists. |

---

## 2. Interaction Contract & Edge Cases

1. **One-Shot Pre-Selection Creation**:
   - When a document is active and a non-empty, visible `.text-span` selection exists inside `#viewport`, clicking `#highlight-mode-btn` or pressing `Ctrl+Shift+H` calls `actions.highlightSelectionOrToggleMode()`:
     - Extracts normalized segments and quote via `textLayer.extractSelectionSegments(slotElements, { requireVisible: true })`.
     - Dismisses any open `#highlight-popover` or note hover preview, clears the active browser selection, and delegates to `createHighlightFromSelection` (preserving all `CR-010` near-duplicate deduplication, in-place recolor, same-fingerprint cross-tab sync, and IPC rollback behavior).
     - Leaves `store.highlighterMode` unchanged (stays in Reading Mode when invoked from Reading Mode; stays in Highlighter Mode when invoked over a keyboard selection in Highlighter Mode).
2. **Fallback to Mode Toggle**:
   - When no visible highlightable selection exists (no selection, whitespace-only/degenerate selection, selection inside editable inputs/notes, or a stale selection scrolled completely out of `#viewport`), `#highlight-mode-btn` and `Ctrl+Shift+H` fall back directly to `actions.toggleHighlighterMode()`.
   - Multi-page selections spanning across a page boundary where at least one selected span remains visible inside `#viewport` still resolve as visible and highlight all spanned pages as one unified entity.
3. **Browser Selection Preservation & Quiet Chrome**:
   - `#highlight-mode-btn` (and active `.swatch-btn` buttons) prevent default on primary `mousedown` strictly while `hooks.hasTextSelection?.()` is `true`, ensuring Chromium/WebView2 never collapses the viewport text selection before `onclick` runs while keeping normal focus/blur semantics whenever no PDF selection exists.
   - Zero new chrome or `selectionchange` listeners are added; `#highlight-mode-btn` updates its native tooltip lazily on hover/focus (`"Highlight selection (Ctrl+Shift+H)"` when a visible selection is active, `"Highlighter mode (Ctrl+Shift+H)"` at rest).
4. **Backend & Persistence Impact**:
   - Frontend-only change; zero Rust backend, IPC, or on-disk schema modifications.
