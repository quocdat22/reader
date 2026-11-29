# Reader — Technical & Design Specification

Concise architectural, interface, and visual specification for `reader` (`com.rookie.reader`), a minimalist Tauri v2 document reader targeting **PDF in v1** with a clean Rust boundary for future document formats.

> [!NOTE]
> This document is the frozen v1 baseline. Post-v1 amendments are tracked in [docs/CHANGES.md](CHANGES.md) without altering baseline prose below.

---

## 1. Product Scope

### v1 Goals
- **Open documents**: Native file dialog (`Ctrl+O`), window drag-and-drop, CLI / OS "Open With" argument, and recent files list.
- **Reading viewport**: Continuous vertical scroll with virtualized lazy page rendering and crisp HiDPI (`devicePixelRatio`) canvas output.
- **Zoom & navigation**: Fit-width, fit-page, discrete zoom steps (`+` / `-` / `Ctrl+Wheel` / `Ctrl+0`), and direct page jump.
- **Table of Contents**: Toggleable left outline drawer displaying collapsible document bookmarks/chapters.
- **In-document search**: `Ctrl+F` search bar with match counter (`current / total`), prev/next navigation, and page-level highlight boxes.
- **Text selection & copy**: Lightweight transparent HTML text overlay aligned from MuPDF geometry so native selection and `Ctrl+C` copy work cleanly.
- **Session continuity**: Remember last page and zoom setting per file; show a concise recent files list on the empty state.
- **Minimal multi-tab window**: Open multiple documents as tabs inside a single window; opening an already-open file focuses its existing tab; closing the last tab returns to the empty state.

> [!NOTE]
> **Amended by [CR-001](changes/001-tab-add-home-screen.md#3-tab-model-and-lifecycle)**: Clicking `+` (`tab-add-btn`) now opens a singleton `Home` tab showing the Home screen instead of launching the OS file dialog directly.

### v1 Non-Goals (Out of Scope)
- Split views or multi-window session sync.
- Dark/Sepia reading modes or PDF page color inversion.
- Clickable internal/external PDF links.
- Bookmarks, highlights, annotations, notes, form filling, editing, or printing.
- Node/npm toolchains, bundlers, or frontend frameworks.
- Multi-format implementations beyond PDF (only the Rust trait boundary is built in v1).

> [!NOTE]
> **Amended by [CR-007](frontend-svelte5/README.md)**: While the runtime remains dependency-minimal with zero CSS frameworks, the frontend architecture moved from vanilla HTML/JS to **Vite + TypeScript + Svelte 5 (Runes)** managed with **pnpm** and compiled into static ES modules under `dist/` (`withGlobalTauri: false`). See [CR-007 Architecture](frontend-svelte5/ARCHITECTURE.md).
>
> **Amended by [CR-009](changes/009-clickable-pdf-links.md#3-pdf-link-extraction--security)**: Standard clickable PDF `/Link` annotations (internal destinations and allowlisted `http`/`https`/`mailto` external URIs) and per-tab navigation history are now implemented post-v1.
>
> **Amended by [CR-010](highlights/ARCHITECTURE.md#1-content-fingerprinting--on-disk-persistence-src-taurisrchighlightsrs)**: Minimalist on-page 3-color text highlights stored per document in app data (`<app_data_dir>/highlights/<fingerprint>.json`) are now implemented post-v1; highlight notes, highlight drawers, undo/redo, markup shapes, form filling, and source PDF modification remain out of scope.
>
> **Amended by [CR-011](changes/011-highlight-notes.md#2-persistence-schema--rust-backend-src-taurisrchighlightsrs)**: Minimalist inline plain-text notes attached to highlights inside `#highlight-popover` (with debounced auto-save stored alongside each `HighlightRecord`) are now implemented post-v1; note/highlight drawers, rich text, undo/redo, markup shapes, form filling, and source PDF modification remain out of scope.

---

## 2. System Architecture

```text
+-------------------------------------------------------------------+
| Frontend: Vanilla HTML / CSS / ES Modules (src/)                  |
|  - Slim Tab Strip + Slim Top Bar, Empty State, TOC, Search Bar    |
|  - Virtualized Canvas Viewport (active tab) + Text/Highlight Layer|
|  - Talks to Rust via window.__TAURI__.core.invoke + events        |
+----------------------------+--------------------------------------+
                             | Tauri IPC (JSON DTOs + Binary RGBA)
+----------------------------v--------------------------------------+
| Backend: Tauri v2 / Rust 2024 (src-tauri/src/)                    |
|  - commands.rs   Thin async #[tauri::command] handlers            |
|  - state.rs      AppState + atomic JSON persistence               |
|  - worker.rs     Single dedicated thread owning open tab backends |
|  - backend/      DocumentBackend trait + PdfBackend (mupdf)       |
+-------------------------------------------------------------------+
```

> [!NOTE]
> **Amended by [CR-007](frontend-svelte5/README.md)**: The WebView frontend (`src/`) is built via Vite (`dist/`) using Svelte 5 reactive UI components (`src/components/`) over a `.svelte.ts` Runes state layer (`src/lib/state/`), pure domain helpers (`src/lib/domain/`), and imperative TypeScript rendering/interaction engines (`src/lib/engines/viewport.ts`, `src/lib/engines/text-layer.ts`, `src/lib/engines/tab-drag.ts`, `src/lib/engines/shortcuts.ts`), communicating with the Rust backend via `src/lib/ipc/client.ts` (`@tauri-apps/api`). See [CR-007 Architecture](frontend-svelte5/ARCHITECTURE.md).

### Target Platforms & MuPDF Engine
- **Primary target**: Windows x64 (`x86_64-pc-windows-msvc`) for development, testing, and bundling. Keep path handling and shortcuts cross-platform-clean (`Ctrl` / `Cmd` awareness, `std::path::PathBuf`).
- **Engine & license**: Statically linked `mupdf` (`0.8`, `AGPL-3.0`) compiled from source via `mupdf-sys` with `default-features = false` and `features = ["base14-fonts", "system-fonts", "bundled-fonts-noto"]` (strict PDF-only format scope, URW Base-14 standard fonts, native OS font fallback via DirectWrite/`font-kit`, and bundled non-CJK Noto Unicode fallback fonts).
- **Build prerequisites (Windows x64)**: Visual Studio C++ Build Tools (`MSBuild`) and LLVM (`libclang` for `bindgen`, auto-discovered on `PATH` or via `LIBCLANG_PATH`).
- **Bundling**: Single self-contained executable — zero external PDF DLLs to fetch, discover, or bundle at runtime.

> [!NOTE]
> **Amended by [CR-005](changes/005-pdfium-render-engine.md#3-engine-binary-fetch--bundling)**: The PDF engine now uses `pdfium-render` (`0.9.6`, `pdfium_8125`, `thread_safe`) dynamically bound to a pinned no-V8 `pdfium.dll` (`chromium/8125`, `Apache-2.0 / BSD-3-Clause`) fetched via `scripts/fetch-pdfium.ps1` and bundled via Tauri `bundle.resources` (removing `mupdf-sys`, `MSBuild`, and `libclang` build requirements).

---

## 3. Rust Backend Design

Apply `rust-best-practices` throughout `src-tauri/src/`.

### Module Layout
```text
src-tauri/src/
  main.rs          Thin binary entrypoint calling reader_lib::run()
  lib.rs           Tauri builder, plugin/state/worker wiring, CLI arg capture
  error.rs         ReaderError (thiserror) + serializable IPC ErrorResponse
  commands.rs      Thin Tauri commands delegating to worker & state
  state.rs         AppState, PersistedState (recents + reading positions), atomic save
  worker.rs        Dedicated MuPDF worker thread, request enum, render cancellation
  backend/
    mod.rs         DocumentBackend trait + core DTOs (NormalizedRect, OutlineItem, ...)
    pdf.rs         PdfBackend (statically linked MuPDF)
```

> [!NOTE]
> **Amended by [CR-010](highlights/ARCHITECTURE.md#1-content-fingerprinting--on-disk-persistence-src-taurisrchighlightsrs)**: Adds `src-tauri/src/highlights.rs` (`compute_document_fingerprint` pure-Rust `SHA-256` fingerprinting and atomic `HighlightStore` integrated into `AppState` and `OpenedDocument`) plus `ReaderError::InvalidHighlight`.

### Lightweight `DocumentBackend` Trait Boundary
Keep the trait focused on fixed-page reading operations needed in v1 without speculative abstractions:

```rust
pub trait DocumentBackend {
    fn metadata(&self) -> &DocumentMetadata;
    fn page_count(&self) -> usize;
    fn page_dimensions(&self) -> &[PageDimensions];
    fn render_page(&mut self, page_index: usize, width_px: u32, height_px: u32) -> Result<RenderedPage, ReaderError>;
    fn outline(&self) -> Result<Vec<OutlineItem>, ReaderError>;
    fn page_text(&self, page_index: usize) -> Result<Vec<TextSpan>, ReaderError>;
    fn search(&self, query: &str) -> Result<Vec<SearchMatch>, ReaderError>;
}
```

- `PdfBackend` is the sole v1 implementation.
- Opening a file dispatches by extension/magic header through a small factory function (`backend::open(path) -> Result<Box<dyn DocumentBackend>, ReaderError>`).

> [!NOTE]
> **Amended by [CR-009](changes/009-clickable-pdf-links.md#3-pdf-link-extraction--security)**: `DocumentBackend` adds `page_links(&self, page_index: usize) -> Result<Vec<PageLink>, ReaderError>` for normalized `/Link` annotation extraction.

### Concurrency & Render Cancellation (`worker.rs`)
- All document operations execute on a single dedicated worker OS thread (`std::thread::Builder::new().name("doc-worker".into())`) that owns the thread-local MuPDF context and every open `Document` handle cleanly without cross-thread FFI lock contention.
- The worker owns a `HashMap<u64, OpenDocument>` mapping monotonic `document_id: u64` to its `Box<dyn DocumentBackend>` and canonical path, so multiple open tabs coexist safely on the single worker thread.
- Opening a file whose canonical path is already loaded returns the existing `document_id` (`already_open: true`) so the frontend focuses that tab without opening a duplicate handle.
- Closing a tab removes its entry from the map and immediately drops its MuPDF document handle.
- Commands send typed `WorkerRequest` messages over a channel with a `tokio::sync::oneshot::Sender` reply channel so Tauri `async fn` commands never block the runtime.
- Maintain a monotonic `render_epoch: AtomicU64`:
  - When the user switches tabs, closes a tab, or rapidly scrolls/zooms, bump the epoch and discard queued stale render requests for older epochs or closed documents.
  - Return a typed `ReaderError::Cancelled` so the frontend ignores superseded renders cleanly.

> [!NOTE]
> **Amended by [CR-005](changes/005-pdfium-render-engine.md#4-process-singleton-thread-safety--streaming)**: `Pdfium` is initialized once in a process-wide `OnceLock` (`thread_safe`) providing `&'static Pdfium` to `PdfDocument<'static>`, while `doc-worker` remains the single runtime execution thread for all open tabs.

### Normalized Coordinate System
- MuPDF uses top-left origin in page points (`page.bounds()`).
- `PdfBackend` renders pages onto opaque-white `RGBA8` pixmaps at maximum 8-bit anti-aliasing (`aa_level = 8`) with exact target pixel transforms, and converts **all** text runs (line/contiguous-run level, splitting on wide column/table gutters) and search highlight quads into **top-left normalized `[0.0, 1.0]` coordinates**:
  ```rust
  #[derive(Debug, Clone, Copy, Serialize)]
  pub struct NormalizedRect {
      pub x: f32,
      pub y: f32,
      pub width: f32,
      pub height: f32,
  }
  ```
- Frontend maps `NormalizedRect` to CSS pixels by multiplying by rendered page CSS `width` and `height`. Zooming never requires re-fetching text or search geometry from Rust.

> [!NOTE]
> **Amended by [CR-005](changes/005-pdfium-render-engine.md#5-coordinate-projection-rendering-outline-text--search)**: `PdfBackend` now projects PDFium's bottom-left user-space rectangles through visible `CropBox ∩ MediaBox` and clockwise `/Rotate` into top-left `[0.0, 1.0]` `NormalizedRect` values.

### Error Handling (`error.rs`)
- Define `ReaderError` with `thiserror`: `Io`, `UnsupportedFormat`, `PasswordProtected`, `InvalidDocument`, `PageOutOfRange`, `DocumentNotFound`, `Cancelled`, `Internal`.
- Implement `serde::Serialize` for `ReaderError` (or convert to `{ code, message }`) so frontend can show clear, actionable errors without parsing raw strings.

---

## 4. IPC Contract

All commands are invoked via `window.__TAURI__.core.invoke`.

> [!NOTE]
> **Amended by [CR-007](frontend-svelte5/README.md)**: Frontend IPC calls now use the typed adapter in `src/lib/ipc/client.ts` backed by `@tauri-apps/api` and `@tauri-apps/plugin-dialog`, with `withGlobalTauri: false` in `src-tauri/tauri.conf.json`. Command signatures, payloads, and binary `render_page` buffers remain unchanged.

| Command | Input | Output | Notes |
| --- | --- | --- | --- |
| `get_initial_file` | — | `Option<String>` | Consumes startup CLI / "Open With" path once. |
| `get_persisted_state` | — | `PersistedState` | Returns recent files and saved reading positions. |
| `open_document` | `{ path: String }` | `OpenDocumentResponse` | Returns `document_id`, `canonical_path`, `metadata`, `page_dimensions`, `saved_position`, `already_open`. Updates recents. |
| `close_document` | `{ document_id: u64 }` | `()` | Drops that tab's document in the worker; frees its MuPDF handles. |
| `render_page` | `{ document_id: u64, page_index: usize, width_px: u32, height_px: u32, epoch: u64 }` | `tauri::ipc::Response` (binary) | Raw payload: `[width: u32 LE][height: u32 LE][RGBA8 pixels]`. Zero JSON/base64/PNG overhead. |
| `get_outline` | `{ document_id: u64 }` | `Vec<OutlineItem>` | Nested tree `{ title, page_index: Option<usize>, children }`. |
| `get_page_text` | `{ document_id: u64, page_index: usize }` | `Vec<TextSpan>` | `{ text: String, rect: NormalizedRect }` for text selection overlay. |
| `search_document` | `{ document_id: u64, query: String }` | `Vec<SearchMatch>` | `{ page_index: usize, rects: Vec<NormalizedRect> }` (case-insensitive substring). |
| `save_reading_state` | `{ path: String, page_index: usize, zoom_mode: ZoomMode, zoom_scale: f32 }` | `()` | Debounced from frontend; atomically persisted. |
| `remove_recent_file` | `{ path: String }` | `PersistedState` | Removes entry from recent files list. |

> [!NOTE]
> **Amended by [CR-008](changes/008-recent-cover-previews.md#3-cover-render-ipc--disk-cache)**: Adds `get_recent_cover` (`{ path: String, max_side_px?: u32 } -> tauri::ipc::Response`) returning `[width: u32 LE][height: u32 LE][RGBA8]` cover thumbnails backed by `<app_data_dir>/covers/` disk caching.
>
> **Amended by [CR-009](changes/009-clickable-pdf-links.md#4-ipc-commands--wire-dtos)**: Adds `get_page_links` (`{ document_id: u64, page_index: usize } -> Vec<PageLink>`) and `open_external_url` (`{ url: String } -> ()`).
>
> **Amended by [CR-010](highlights/ARCHITECTURE.md#2-rust-backend--tauri-ipc-contract)**: Extends `OpenDocumentResponse` with `document_fingerprint` and adds `get_highlights`, `create_highlight`, `update_highlight_color`, and `delete_highlight`.
>
> **Amended by [CR-011](changes/011-highlight-notes.md#3-tauri-ipc-contract-src-taurisrccommandsrs-srclibipc)**: Extends `HighlightRecord` with optional `note` and adds `update_highlight_note`.

### Binary `render_page` Wire Format
- Bytes `0..4`: `width_px` as unsigned 32-bit little-endian (`u32::to_le_bytes`).
- Bytes `4..8`: `height_px` as unsigned 32-bit little-endian.
- Bytes `8..`: tightly packed `RGBA8` (`width_px * height_px * 4` bytes).
- Frontend decodes via `DataView` + `new ImageData(new Uint8ClampedArray(buf, 8), width, height)` and paints directly with `ctx.putImageData(imageData, 0, 0)`.
- Clamp render dimensions on the Rust side (e.g., max `4096` px per side) to guard against OOM on extreme zoom/DPR combinations.

### Persistence Schema (`state.json`)
Stored at `<app_data_dir>/state.json` using atomic write (write to `state.json.tmp`, flush, rename):

```json
{
  "version": 1,
  "recent_files": [
    { "path": "...", "title": "...", "last_opened_unix": 1730000000, "last_page": 12, "page_count": 560 }
  ],
  "positions": {
    "<canonical_path>": { "page_index": 12, "zoom_mode": "fit_width", "zoom_scale": 1.0 }
  }
}
```
- Cap `recent_files` at `10` entries (most recently opened first, deduplicated by canonical path).
- If `state.json` is missing or malformed, log a warning and start with an empty default state without crashing.

> [!NOTE]
> **Amended by [CR-004](changes/004-paginated-unbounded-recents.md#3-persistence-behavior)**: `recent_files` now retains all opened documents (deduplicated by canonical path, most recently opened first) without the 10-entry cap.

---

## 5. Frontend Design & UX Brief

Apply `.agents/skills/frontend-design/SKILL.md` (two-pass design plan + self-critique) before writing CSS/HTML in Phase 3.

### Aesthetic Direction
- **Subject grounding**: A quiet, precision desktop reading room where the **document page is the sole hero** and interface chrome recedes into disciplined, tactile utility.
- **Chrome geometry**:
  - **Slim tab strip** (`~30–32px`, visible only when at least one document is open): quiet horizontal tabs with truncated title, active tab highlight, per-tab close button (`×`, plus middle-click to close), smooth horizontal overflow scrolling, and a subtle `+` button to open another PDF.
  - **Slim persistent document toolbar** (`~36–38px`, single horizontal row beneath the tab strip when a document is active): mouse-discoverable controls without repeating the document title already shown in the active tab; zero bottom status bar, zero decorative gradients or SaaS card stacks.
- **Anti-template guardrails**: Avoid cliché warm-cream + terracotta palettes, near-black + neon accents, all-caps tracked eyebrows, decorative `01/02` numbering, and scattered entrance animations.
- **Restraint**: Neutral quiet canvas framing crisp white PDF pages; spend visual accent deliberately in one place (active tab/focus/selection/current search match).
- **Copywriting**: Plain active verbs in sentence case ("Open PDF", "No outline in this document", "File not found — remove from recent?"). Errors state what happened and how to recover without apologizing.

> [!NOTE]
> **Amended by [CR-001](changes/001-tab-add-home-screen.md#4-ui-shell-and-visual-behavior)**: In **Chrome geometry** above, `+` (`tab-add-btn`) now opens or focuses the singleton `Home` tab; while `Home` is active, the tab strip remains visible and the document toolbar hides.
>
> **Amended by [CR-002](changes/002-integrated-titlebar-window-controls.md#3-window-chrome--layout)**: Native OS window decorations are disabled (`decorations: false`); `#tab-strip` serves as the integrated borderless titlebar (with draggable region and window caption controls) in both `>= 1`-tab and `0`-tab states.
>
> **Amended by [CR-003](changes/003-tab-strip-reorder.md#3-reordering-behavior--visual-feedback)**: Tabs in `#tab-list` support horizontal pointer drag-and-drop reordering with live sibling displacement and overflow edge auto-scroll.
>
> **Amended by [CR-009](changes/009-clickable-pdf-links.md#5-frontend-link-layer--navigation-history)**: The document toolbar adds compact `Back` and `Forward` navigation buttons after `#toc-toggle-btn`, and pages host a visually silent `.link-layer` overlay.
>
> **Amended by [CR-010](highlights/ARCHITECTURE.md#6-visual-design-tokens-toolbar-controls-popover--keyboard-precedence)**: Adds a compact `26×26px` Highlighter Mode toggle button (expanding inline 3 color swatches when active) in `Toolbar.svelte` and the floating `#highlight-popover` (`[Yellow | Green | Pink | Copy | Delete]`) anchored inside `.viewport-host`.
>
> **Amended by [CR-011](changes/011-highlight-notes.md#5-popover-ui--keyboard-rules-srccomponentshighlightpopoversvelte-srclibenginesshortcutsts)**: Adds a Note button (`#highlight-note-btn`) inside `#highlight-popover` (`[Yellow | Green | Pink | Note | Copy | Delete]`) that expands an inline plain-text auto-saving note editor (and opens `#highlight-note-panel` automatically when clicking a highlight that already has a note) while keeping PDF pages free of extra note badges.
>
> **Amended by [CR-012](changes/012-highlight-preselected-text.md#2-interaction-contract--edge-cases)**: Clicking `#highlight-mode-btn` while a visible PDF text selection exists performs a one-shot highlight (keeping `highlighterMode` unchanged and Normal Reading Mode popover-free), toggling Highlighter Mode only when no visible selection exists.

### Core Layout Wireframe

```text
+-------------------------------------------------------------------+
| [ Document A   x ] [ Document B   x ] [ + ]                       |  <- 30-32px slim tab strip
+-------------------------------------------------------------------+
| [TOC]                  [ 12 / 560 ]  [- 100% +] [Fit] [Q] [Open]  |  <- 36-38px slim toolbar
+------------------+------------------------------------------------+
| Outline (drawer) |                                                |
|  > Chapter 1     |              +------------------+              |
|    1.1 Overview  |              |                  |              |
|  v Chapter 2     |              |    PDF Page N    |              |
|    2.1 Details   |              |   (Canvas +      |              |
|                  |              |    Text Layer)   |              |
|                  |              +------------------+              |
+------------------+------------------------------------------------+
```

- **TOC drawer**: Collapsible left pane (~240–260px), closed by default when opening a document (per-tab outline cache, synced to active tab).
- **Search bar**: Compact floating/inline bar tucked cleanly at top-right beneath the toolbar when `Ctrl+F` is active (`[query input]  3 / 24  [<] [>] [x]`), scoped to the active tab.
- **Empty state**: Shown when 0 tabs are open (tab strip & document toolbar hidden). Centered quiet drop target with `Open PDF` primary action, hint for drag-and-drop (`Ctrl+O`), and a crisp borderless/hairline recent files list below when history exists.

> [!NOTE]
> **Amended by [CR-001](changes/001-tab-add-home-screen.md#4-ui-shell-and-visual-behavior)**: The Home screen (`#empty-state`) is also displayed inside the singleton `Home` tab beneath the visible tab strip while other document tabs remain open.
>
> **Amended by [CR-002](changes/002-integrated-titlebar-window-controls.md#3-window-chrome--layout)**: In the `0`-tab Home state, `#app-chrome` stays visible so the borderless `#tab-strip` provides a seamless top drag region and right-aligned window controls above `#empty-state`.
>
> **Amended by [CR-004](changes/004-paginated-unbounded-recents.md#4-paginated-recent-section-ui)**: `#recent-section` paginates the unbounded `recent_files` history at 10 items per page with compact header pagination controls when more than 10 entries exist.
>
> **Amended by [CR-006](changes/006-home-recent-search.md#3-recent-header-search-ui)**: `.recent-header` includes a compact client-side search input filtering recent files by title and path alongside pagination.
>
> **Amended by [CR-008](changes/008-recent-cover-previews.md#4-recent-row-cover-ui--loader)**: Each `#recent-list` row renders a proportional first-page cover thumbnail (`40×52px` slot) on the left with a quiet placeholder for missing/unreadable files.

### Frontend Module Structure (`src/`)
```text
src/
  index.html       Minimal semantic shell
  styles.css       Design tokens + clean flat-specificity layout/component styles
  main.js          App bootstrap, multi-tab coordination, drag-drop & CLI open flow
  api.js           Typed wrapper over window.__TAURI__ invoke/dialog/webview events
  tabs.js          Slim tab strip UI + per-tab view state (page, scroll, zoom, TOC, search)
  viewport.js      Virtualized vertical scroll for active tab, overscan queue, HiDPI canvas
  text-layer.js    Lazy transparent HTML text overlay + search highlight boxes
  toolbar.js       Slim document toolbar state (page jump input, zoom, TOC & search toggles)
  toc.js           Collapsible outline tree drawer (per-tab outline)
  search.js        Ctrl+F search bar, debounced queries, match navigation (per-tab state)
  empty-state.js   Drop zone + recent files list (when no tabs are open)
  shortcuts.js     Centralized keyboard shortcut router
```

> [!NOTE]
> **Amended by [CR-007](frontend-svelte5/README.md)**: The vanilla `src/*.js` and `src/styles.css` modules listed above were replaced at CR-007 Phase 5 by TypeScript/Svelte 5 modules under `src/main.ts`, `src/App.svelte`, `src/components/`, `src/lib/{domain,engines,ipc,state}/`, and `src/styles/`. See [CR-007 Architecture](frontend-svelte5/ARCHITECTURE.md) for the live module tree.
>
> **Amended by [CR-010](highlights/PHASES.md#3-complete-file-creation--modification-map)**: Adds `src/lib/domain/highlights.ts`, `src/lib/engines/highlight-layer.ts`, `src/components/HighlightPopover.svelte`, and icon components under `src/components/icons/` while retaining framework-free engine isolation.
>
> **Amended by [CR-011](changes/011-highlight-notes.md#5-popover-ui--keyboard-rules-srccomponentshighlightpopoversvelte-srclibenginesshortcutsts)**: Adds `src/components/icons/NoteIcon.svelte` and `src/components/HighlightNotePreview.svelte` (read-only hover preview tooltip for noted highlights), and extends `HighlightPopover.svelte`, `src/lib/domain/highlights.ts`, `src/lib/engines/highlight-layer.ts`, and `src/lib/state/actions.ts` with inline note editing and debounced auto-save.

### Virtualized Viewport & Tab Memory Rules
- Keep **only the active tab** mounted in the virtualized viewport DOM; on tab switch, snapshot the outgoing tab's scroll/page/zoom/search state, release its `<canvas>` backing stores (`canvas.width = 0; canvas.height = 0`), bump the render epoch, and mount the target tab immediately from its cached `page_dimensions`.
- Pre-compute full vertical scroll geometry from `page_dimensions` immediately on open/switch (exact per-page aspect ratio + fixed gap).
- Render only visible pages plus an overscan buffer (`±2` pages around viewport).
- Cap rendered canvases in memory (evict canvases beyond `±6` pages from viewport, freeing GPU/backing store by setting `canvas.width = 0; canvas.height = 0`).
- Snap page slot dimensions and `(left, top)` offsets to the physical device pixel grid (`Math.round(css * dpr) / dpr` without half-pixel `translateX(-50%)`), request exact physical `(widthPx, heightPx)` bitmaps matching `slot.width * dpr`, and re-render automatically when `window.devicePixelRatio` changes across displays.
- On zoom change, preserve the reader's vertical scroll anchor relative to the current page, increment the render epoch, and re-render visible pages first.

### Keyboard Shortcuts
| Shortcut | Action |
| --- | --- |
| `Ctrl+O` | Open PDF in a new tab (or focus existing tab) |
| `Ctrl+W` | Close active tab (returns to empty state on last tab) |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Switch to next / previous tab |
| `Ctrl+1` .. `Ctrl+9` | Jump directly to tab 1–9 (`Ctrl+9` jumps to last tab) |
| `Ctrl+F` | Open/focus search bar for active tab |
| `Enter` / `Shift+Enter` | Next / previous search match (when search active) |
| `Ctrl+G` | Focus page number input |
| `Ctrl+B` | Toggle TOC outline drawer |
| `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Zoom in / zoom out / reset fit-width |
| `Ctrl+Wheel` | Smooth step zoom |
| `PageDown` / `PageUp` / `Home` / `End` | Scroll/navigate active document |
| `Esc` | Close search bar or blur active toolbar input |

> [!NOTE]
> **Amended by [CR-001](changes/001-tab-add-home-screen.md#5-keyboard-shortcuts-and-focus-rules)**: `Ctrl+W`, `Ctrl+Tab`/`Ctrl+Shift+Tab`, and `Ctrl+1..9` include the singleton `Home` tab when open; document-only shortcuts remain inactive while `Home` is active.
>
> **Amended by [CR-003](changes/003-tab-strip-reorder.md#4-keyboard-reordering--shortcut-order)**: Focused tabs support `Ctrl+Shift+ArrowLeft` / `Ctrl+Shift+ArrowRight` to reorder tabs; `Ctrl+Tab` and `Ctrl+1..9` follow the reordered tab order.
>
> **Amended by [CR-006](changes/006-home-recent-search.md#4-filtering--keyboard-rules)**: `Ctrl+F` focuses the Home recent-files search input when Home displays recent history; `Esc` clears a non-empty filter before blurring.
>
> **Amended by [CR-009](changes/009-clickable-pdf-links.md#5-frontend-link-layer--navigation-history)**: Adds `Alt+ArrowLeft` / `Alt+ArrowRight` (and mouse buttons `3` / `4`) for per-tab Back/Forward history, plus `Tab` / `Enter` on focusable page links.
>
> **Amended by [CR-010](highlights/ARCHITECTURE.md#64-keyboard-shortcuts-srclibenginesshortcutsts)**: Adds `Ctrl+Shift+H` to toggle Highlighter Mode, unmodified `1`/`2`/`3` to switch active color while in Highlighter Mode, unmodified `Delete`/`Backspace` to remove an inspected highlight while `#highlight-popover` is open, and `Esc` precedence (closing popover before search bar and Highlighter Mode).
>
> **Amended by [CR-011](changes/011-highlight-notes.md#5-popover-ui--keyboard-rules-srccomponentshighlightpopoversvelte-srclibenginesshortcutsts)**: `Esc` and `Ctrl+Enter` inside `#highlight-note-input` flush pending note auto-saves and close `#highlight-popover`, returning focus to `#viewport`, while keeping `Delete`/`Backspace`/`1`/`2`/`3`/`Enter` native inside `<textarea>`.
>
> **Amended by [CR-012](changes/012-highlight-preselected-text.md#2-interaction-contract--edge-cases)**: `Ctrl+Shift+H` highlights a visible pre-selected PDF passage one-shot (preserving `highlighterMode`) and falls back to toggling Highlighter Mode when no visible selection exists.

---

## 6. Testing & Verification Strategy

### Fixture Discovery & Privacy
- Local large PDF fixtures live in `tests/fixtures/` (already in `.gitignore`).
- **Never** hardcode or reference any specific fixture filename in code, tests, docs, or git history.
- Rust integration tests use a shared helper (`src-tauri/tests/common/mod.rs`):
  1. Read `READER_TEST_PDF` environment variable if set.
  2. Otherwise scan `../tests/fixtures/` for the first `*.pdf` file (sorted deterministically).
  3. If no fixture exists, return `None` and skip fixture-dependent assertions cleanly with an explicit note.
- Always keep non-fixture unit tests (error mapping, coordinate normalization, persistence atomic writes, recents dedup/cap, epoch cancellation) unconditional so `cargo test` always exercises core logic even without a local fixture.

### Quality Gates
- **Rust**: `cargo fmt --check`, `cargo clippy --all-targets --all-features --locked -- -D warnings`, `cargo test`.
- **UI**: Two-pass `frontend-design` plan + self-critique, live manual verification in `cargo tauri dev` against a local `tests/fixtures/*.pdf`, responsive resize check, keyboard navigation audit.
- **Hygiene**: `git status --short` must confirm `tests/fixtures/` remains untracked/ignored.
