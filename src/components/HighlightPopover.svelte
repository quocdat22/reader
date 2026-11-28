<script lang="ts">
  import { tick, untrack } from "svelte";
  import {
    HIGHLIGHT_COLORS,
    POPOVER_NOTE_MIN_HEIGHT_PX,
    POPOVER_NOTE_MIN_WIDTH_PX,
    clampPopoverNoteSize,
    computeDraggedPopoverPosition,
    computePopoverPosition,
    computeResizedPopoverBounds,
    hasHighlightNote,
    type PopoverResizeEdge,
    type PopoverSize,
  } from "../lib/domain/highlights";
  import { HIGHLIGHT_CLICK_DRAG_THRESHOLD_PX } from "../lib/engines/highlight-layer";
  import type { HighlightColor } from "../lib/ipc/types";
  import type { AppActions } from "../lib/state/actions";
  import type { AppStore } from "../lib/state/app-store.svelte";
  import CopyIcon from "./icons/CopyIcon.svelte";
  import NoteIcon from "./icons/NoteIcon.svelte";
  import TrashIcon from "./icons/TrashIcon.svelte";

  const HIGHLIGHT_COLOR_LABELS: Record<HighlightColor, string> = {
    yellow: "Yellow",
    green: "Green",
    pink: "Pink",
  };

  interface Props {
    store: AppStore;
    actions: AppActions;
    getViewportEl?: () => HTMLElement | null;
    onPopoverElement?: (el: HTMLElement | null) => void;
  }

  let { store, actions, getViewportEl, onPopoverElement }: Props = $props();
  let popoverEl = $state<HTMLDivElement | null>(null);
  let noteBtnEl = $state<HTMLButtonElement | null>(null);
  let noteInputEl = $state<HTMLTextAreaElement | null>(null);
  let popoverSize = $state({ width: 184, height: 32 });
  let containerSize = $state({ width: 800, height: 600 });
  let customNoteSize = $state<PopoverSize | null>(null);
  let pinnedOrigin = $state<{
    readonly left: number;
    readonly top: number;
  } | null>(null);
  let isDragging = $state(false);
  let isResizing = $state(false);
  let noteDraft = $state("");

  let activeGestureCleanup: (() => void) | null = null;
  let syncedHighlightId: string | null = null;
  let syncedNoteSeq = -1;
  let wasNoteOpen = false;

  const popover = $derived(store.activeHighlightPopover);
  const noteOpen = $derived(Boolean(popover?.noteOpen));
  const doc = $derived(store.activeDoc);
  const highlight = $derived.by(() => {
    if (!popover || !doc || doc.documentId !== popover.documentId) {
      return null;
    }
    return (
      doc.highlights.items.find((item) => item.id === popover.highlightId) ??
      null
    );
  });

  const hasNote = $derived(hasHighlightNote(highlight));
  const noteButtonLabel = $derived(
    noteOpen ? "Hide note" : hasNote ? "Edit note" : "Add note",
  );
  const noteSaveStatus = $derived.by(() => {
    const saveState = store.highlightNoteSaveState;
    if (!saveState || !highlight || saveState.highlightId !== highlight.id) {
      return "idle" as const;
    }
    return saveState.status;
  });
  const noteStatusText = $derived(
    noteSaveStatus === "saving"
      ? "Saving…"
      : noteSaveStatus === "saved"
        ? "Saved"
        : "",
  );
  const canClearNote = $derived(noteDraft.trim().length > 0 || hasNote);

  const effectiveNoteSize = $derived.by(() => {
    if (!noteOpen || !customNoteSize) {
      return null;
    }
    return clampPopoverNoteSize({
      width: customNoteSize.width,
      height: customNoteSize.height,
      containerWidth: containerSize.width,
      containerHeight: containerSize.height,
    });
  });

  const position = $derived.by(() => {
    if (!popover) {
      return { left: 8, top: 8, placement: "above" as const };
    }
    const targetWidth =
      noteOpen && effectiveNoteSize
        ? effectiveNoteSize.width
        : popoverSize.width;
    const targetHeight =
      noteOpen && effectiveNoteSize
        ? effectiveNoteSize.height
        : popoverSize.height;
    const base = computePopoverPosition({
      anchorRect: popover.anchorRect,
      popoverWidth: targetWidth,
      popoverHeight: targetHeight,
      containerWidth: containerSize.width,
      containerHeight: containerSize.height,
    });
    if (pinnedOrigin) {
      const clamped = computeDraggedPopoverPosition({
        startLeft: pinnedOrigin.left,
        startTop: pinnedOrigin.top,
        deltaX: 0,
        deltaY: 0,
        popoverWidth: targetWidth,
        popoverHeight: targetHeight,
        containerWidth: containerSize.width,
        containerHeight: containerSize.height,
      });
      return {
        left: clamped.left,
        top: clamped.top,
        placement: base.placement,
      };
    }
    return base;
  });

  $effect(() => {
    onPopoverElement?.(popoverEl);
    return () => {
      onPopoverElement?.(null);
    };
  });

  $effect(() => {
    if (popover && !highlight) {
      actions.closeHighlightPopover();
    }
  });

  // Synchronize local draft only on highlight change, note panel open, or explicit clear/rollback
  // so debounced background persistence never resets caret position while typing.
  $effect(() => {
    const id = highlight?.id ?? null;
    const open = noteOpen;
    const syncSeq = store.highlightNoteSyncSeq;
    if (!id) {
      syncedHighlightId = null;
      wasNoteOpen = false;
      noteDraft = "";
      return;
    }
    const shouldSync =
      id !== syncedHighlightId ||
      (open && !wasNoteOpen) ||
      syncSeq !== syncedNoteSeq;
    syncedHighlightId = id;
    syncedNoteSeq = syncSeq;
    wasNoteOpen = open;
    if (shouldSync) {
      noteDraft = untrack(() => highlight?.note ?? "");
    }
  });

  $effect(() => {
    const activeId = highlight?.id ?? null;
    const textarea = noteInputEl;
    if (!noteOpen || !activeId || !textarea) {
      return;
    }
    let cancelled = false;
    void tick().then(() => {
      if (cancelled || !noteInputEl) {
        return;
      }
      noteInputEl.focus();
      const end = noteInputEl.value.length;
      noteInputEl.setSelectionRange(end, end);
    });
    return () => {
      cancelled = true;
    };
  });

  $effect(() => {
    void popover?.documentId;
    void popover?.highlightId;
    activeGestureCleanup?.();
    pinnedOrigin = null;
    customNoteSize = null;
    return () => {
      activeGestureCleanup?.();
    };
  });

  $effect(() => {
    if (!noteOpen) {
      if (isResizing) {
        activeGestureCleanup?.();
      }
      customNoteSize = null;
    }
  });

  // Track popover size across compact <-> expanded note transitions so clamping/flipping stays crisp.
  $effect(() => {
    const el = popoverEl;
    const isExpanded = noteOpen;
    if (!el || !popover) {
      return;
    }

    const measure = () => {
      const nextWidth =
        el.offsetWidth || (isExpanded ? POPOVER_NOTE_MIN_WIDTH_PX : 184);
      const nextHeight =
        el.offsetHeight || (isExpanded ? POPOVER_NOTE_MIN_HEIGHT_PX : 32);
      untrack(() => {
        if (
          popoverSize.width !== nextWidth ||
          popoverSize.height !== nextHeight
        ) {
          popoverSize = { width: nextWidth, height: nextHeight };
        }
      });
    };

    measure();
    const observer =
      typeof ResizeObserver === "function" ? new ResizeObserver(measure) : null;
    observer?.observe(el);

    return () => {
      observer?.disconnect();
    };
  });

  $effect(() => {
    const el = popoverEl;
    const activePopover = popover;
    if (!el || !activePopover) {
      return;
    }

    const hostEl = el.parentElement;
    const vpEl = getViewportEl?.() ?? null;

    const initialContainerW =
      vpEl?.clientWidth || hostEl?.clientWidth || window.innerWidth;
    const initialContainerH =
      vpEl?.clientHeight || hostEl?.clientHeight || window.innerHeight;

    untrack(() => {
      containerSize = { width: initialContainerW, height: initialContainerH };
    });

    const initialHostW = hostEl?.clientWidth ?? 0;
    const initialHostH = hostEl?.clientHeight ?? 0;
    let viewportDragOrigin: { readonly x: number; readonly y: number } | null =
      null;

    const handleWindowResize = () => {
      actions.closeHighlightPopover();
    };

    const handleWindowPointerDown = (event: PointerEvent) => {
      const target = event.target;
      if (target instanceof Node && el.contains(target)) {
        return;
      }
      // Let `#viewport` manage highlight switching vs margin dismissal so click swaps stay flicker-free.
      if (vpEl && target instanceof Node && vpEl.contains(target)) {
        viewportDragOrigin = { x: event.clientX, y: event.clientY };
        return;
      }
      viewportDragOrigin = null;
      actions.closeHighlightPopover();
    };

    const handleWindowPointerMove = (event: PointerEvent) => {
      if (!viewportDragOrigin || (event.buttons & 1) === 0) {
        return;
      }
      const dist = Math.hypot(
        event.clientX - viewportDragOrigin.x,
        event.clientY - viewportDragOrigin.y,
      );
      if (dist > HIGHLIGHT_CLICK_DRAG_THRESHOLD_PX) {
        viewportDragOrigin = null;
        actions.closeHighlightPopover();
      }
    };

    const clearViewportDrag = () => {
      if (!viewportDragOrigin) {
        return;
      }
      viewportDragOrigin = null;
      if (typeof window.getSelection === "function") {
        const selection = window.getSelection();
        if (selection && !selection.isCollapsed && selection.rangeCount > 0) {
          actions.closeHighlightPopover();
        }
      }
    };

    const resizeObserver =
      typeof ResizeObserver === "function" && hostEl
        ? new ResizeObserver(() => {
            if (
              hostEl.clientWidth !== initialHostW ||
              hostEl.clientHeight !== initialHostH
            ) {
              actions.closeHighlightPopover();
            }
          })
        : null;
    if (resizeObserver && hostEl) {
      resizeObserver.observe(hostEl);
    }

    window.addEventListener("resize", handleWindowResize);
    window.addEventListener("pointerdown", handleWindowPointerDown, true);
    window.addEventListener("pointermove", handleWindowPointerMove);
    window.addEventListener("pointerup", clearViewportDrag);
    window.addEventListener("pointercancel", clearViewportDrag);

    return () => {
      resizeObserver?.disconnect();
      window.removeEventListener("resize", handleWindowResize);
      window.removeEventListener("pointerdown", handleWindowPointerDown, true);
      window.removeEventListener("pointermove", handleWindowPointerMove);
      window.removeEventListener("pointerup", clearViewportDrag);
      window.removeEventListener("pointercancel", clearViewportDrag);
    };
  });

  function handleColorSelect(color: HighlightColor): void {
    if (!popover) {
      return;
    }
    void actions.recolorHighlight(
      popover.documentId,
      popover.highlightId,
      color,
    );
  }

  function handleNoteToggle(): void {
    if (!popover) {
      return;
    }
    const closing = Boolean(popover.noteOpen);
    actions.toggleHighlightPopoverNote();
    if (closing) {
      noteBtnEl?.focus();
    }
  }

  function handleNoteInput(event: Event): void {
    if (!popover || !(event.currentTarget instanceof HTMLTextAreaElement)) {
      return;
    }
    const nextValue = event.currentTarget.value;
    noteDraft = nextValue;
    void actions.updateHighlightNote(
      popover.documentId,
      popover.highlightId,
      nextValue,
    );
  }

  function handleNoteKeyDown(event: KeyboardEvent): void {
    if (event.isComposing || event.keyCode === 229) {
      return;
    }
    if (
      event.key === "Enter" &&
      (event.ctrlKey || event.metaKey) &&
      !event.altKey &&
      !event.shiftKey
    ) {
      event.preventDefault();
      actions.closeHighlightPopover();
      actions.requestFocus("viewport");
    }
  }

  function handleClearNote(): void {
    if (!popover) {
      return;
    }
    noteDraft = "";
    void actions.clearHighlightNote(popover.documentId, popover.highlightId);
    noteBtnEl?.focus();
  }

  function handleCopy(): void {
    if (!popover) {
      return;
    }
    void actions.copyHighlightQuote(popover.documentId, popover.highlightId);
    actions.closeHighlightPopover();
    actions.requestFocus("viewport");
  }

  function handleDelete(): void {
    if (!popover) {
      return;
    }
    void actions.deleteHighlight(popover.documentId, popover.highlightId);
    actions.requestFocus("viewport");
  }

  function handleDragPointerDown(event: PointerEvent): void {
    if (event.button !== 0 || !popoverEl) {
      return;
    }
    if (event.target instanceof Element && event.target.closest("button")) {
      return;
    }
    event.preventDefault();
    event.stopPropagation();
    activeGestureCleanup?.();

    const barEl = event.currentTarget;
    const pointerId = event.pointerId;
    if (
      barEl instanceof HTMLElement &&
      typeof barEl.setPointerCapture === "function"
    ) {
      try {
        barEl.setPointerCapture(pointerId);
      } catch {
        // Ignore capture failures on synthetic test events.
      }
    }

    const startX = event.clientX;
    const startY = event.clientY;
    const startLeft = position.left;
    const startTop = position.top;
    const width = popoverEl.offsetWidth || popoverSize.width;
    const height = popoverEl.offsetHeight || popoverSize.height;

    isDragging = true;

    const handleMove = (moveEvent: PointerEvent) => {
      pinnedOrigin = computeDraggedPopoverPosition({
        startLeft,
        startTop,
        deltaX: moveEvent.clientX - startX,
        deltaY: moveEvent.clientY - startY,
        popoverWidth: width,
        popoverHeight: height,
        containerWidth: containerSize.width,
        containerHeight: containerSize.height,
      });
    };

    const finish = () => {
      window.removeEventListener("pointermove", handleMove);
      window.removeEventListener("pointerup", finish);
      window.removeEventListener("pointercancel", finish);
      if (
        barEl instanceof HTMLElement &&
        typeof barEl.releasePointerCapture === "function"
      ) {
        try {
          barEl.releasePointerCapture(pointerId);
        } catch {
          // Ignore if capture was already released.
        }
      }
      isDragging = false;
      activeGestureCleanup = null;
    };

    activeGestureCleanup = finish;
    window.addEventListener("pointermove", handleMove);
    window.addEventListener("pointerup", finish);
    window.addEventListener("pointercancel", finish);
  }

  function handleDragReset(event: MouseEvent): void {
    if (event.target instanceof Element && event.target.closest("button")) {
      return;
    }
    event.preventDefault();
    event.stopPropagation();
    pinnedOrigin = null;
  }

  function handleResizePointerDown(
    edge: PopoverResizeEdge,
    event: PointerEvent,
  ): void {
    if (event.button !== 0 || !popoverEl || !noteOpen) {
      return;
    }
    event.preventDefault();
    event.stopPropagation();
    activeGestureCleanup?.();

    const handleEl = event.currentTarget;
    const pointerId = event.pointerId;
    if (
      handleEl instanceof HTMLElement &&
      typeof handleEl.setPointerCapture === "function"
    ) {
      try {
        handleEl.setPointerCapture(pointerId);
      } catch {
        // Ignore capture failures on synthetic test events.
      }
    }

    const startX = event.clientX;
    const startY = event.clientY;
    const startLeft = position.left;
    const startTop = position.top;
    const startWidth = popoverEl.offsetWidth || POPOVER_NOTE_MIN_WIDTH_PX;
    const startHeight = popoverEl.offsetHeight || POPOVER_NOTE_MIN_HEIGHT_PX;

    isResizing = true;

    const handleMove = (moveEvent: PointerEvent) => {
      const next = computeResizedPopoverBounds({
        edge,
        startLeft,
        startTop,
        startWidth,
        startHeight,
        deltaX: moveEvent.clientX - startX,
        deltaY: moveEvent.clientY - startY,
        containerWidth: containerSize.width,
        containerHeight: containerSize.height,
      });
      customNoteSize = { width: next.width, height: next.height };
      popoverSize = { width: next.width, height: next.height };
      pinnedOrigin = { left: next.left, top: next.top };
    };

    const finish = () => {
      window.removeEventListener("pointermove", handleMove);
      window.removeEventListener("pointerup", finish);
      window.removeEventListener("pointercancel", finish);
      if (
        handleEl instanceof HTMLElement &&
        typeof handleEl.releasePointerCapture === "function"
      ) {
        try {
          handleEl.releasePointerCapture(pointerId);
        } catch {
          // Ignore if capture was already released.
        }
      }
      isResizing = false;
      activeGestureCleanup = null;
    };

    activeGestureCleanup = finish;
    window.addEventListener("pointermove", handleMove);
    window.addEventListener("pointerup", finish);
    window.addEventListener("pointercancel", finish);
  }

  function handleResizeReset(event: MouseEvent): void {
    event.preventDefault();
    event.stopPropagation();
    customNoteSize = null;
  }
</script>

{#if popover && highlight}
  <div
    id="highlight-popover"
    class="highlight-popover"
    class:highlight-popover--note-open={noteOpen}
    class:highlight-popover--dragging={isDragging}
    class:highlight-popover--resizing={isResizing}
    role={noteOpen ? "dialog" : undefined}
    aria-label="Highlight actions"
    data-placement={position.placement}
    style:left={`${position.left}px`}
    style:top={`${position.top}px`}
    style:width={noteOpen && effectiveNoteSize
      ? `${effectiveNoteSize.width}px`
      : undefined}
    style:height={noteOpen && effectiveNoteSize
      ? `${effectiveNoteSize.height}px`
      : undefined}
    bind:this={popoverEl}
  >
    <div
      class="popover-bar"
      role="toolbar"
      aria-label="Highlight actions"
      tabindex="-1"
      onpointerdown={handleDragPointerDown}
      ondblclick={handleDragReset}
    >
      <div class="popover-swatches" role="group" aria-label="Highlight color">
        {#each HIGHLIGHT_COLORS as color (color)}
          {@const label = HIGHLIGHT_COLOR_LABELS[color]}
          <button
            type="button"
            class="popover-swatch-btn"
            aria-label={label}
            title={label}
            aria-pressed={highlight.color === color}
            onclick={() => handleColorSelect(color)}
          >
            <span class={`popover-dot popover-dot--${color}`} aria-hidden="true"
            ></span>
          </button>
        {/each}
      </div>

      <span class="popover-sep" aria-hidden="true"></span>

      <div class="popover-actions" role="group" aria-label="Highlight tools">
        <button
          type="button"
          id="highlight-note-btn"
          class="popover-icon-btn popover-note-btn"
          class:popover-note-btn--has-note={hasNote}
          aria-label={noteButtonLabel}
          title={noteButtonLabel}
          aria-pressed={noteOpen}
          aria-expanded={noteOpen}
          aria-controls="highlight-note-panel"
          bind:this={noteBtnEl}
          onclick={handleNoteToggle}
        >
          <NoteIcon />
          {#if hasNote}
            <span class="popover-note-indicator" aria-hidden="true"></span>
          {/if}
        </button>

        <button
          type="button"
          id="highlight-copy-btn"
          class="popover-icon-btn"
          aria-label="Copy quote"
          title="Copy quote"
          onclick={handleCopy}
        >
          <CopyIcon />
        </button>

        <button
          type="button"
          id="highlight-delete-btn"
          class="popover-icon-btn popover-icon-btn--delete"
          aria-label="Delete highlight"
          title="Delete highlight (Del)"
          onclick={handleDelete}
        >
          <TrashIcon />
        </button>
      </div>
    </div>

    {#if noteOpen}
      <div id="highlight-note-panel" class="popover-note-panel">
        <textarea
          id="highlight-note-input"
          class="popover-note-input"
          placeholder="Add a note…"
          aria-label="Highlight note"
          spellcheck={true}
          bind:this={noteInputEl}
          value={noteDraft}
          oninput={handleNoteInput}
          onkeydown={handleNoteKeyDown}></textarea>

        <div class="popover-note-footer">
          <span
            id="highlight-note-status"
            class="popover-note-status"
            aria-live="polite"
          >
            {noteStatusText}
          </span>

          {#if canClearNote}
            <button
              type="button"
              id="highlight-note-clear-btn"
              class="popover-note-clear-btn"
              onclick={handleClearNote}
            >
              Remove note
            </button>
          {/if}
        </div>
      </div>

      <!-- Pointer-only resize affordances keep keyboard Tab order focused on toolbar & note controls -->
      <div
        class="popover-resize-edge popover-resize-edge--right"
        aria-hidden="true"
        onpointerdown={(event) => handleResizePointerDown("right", event)}
      ></div>
      <div
        class="popover-resize-edge popover-resize-edge--bottom"
        aria-hidden="true"
        onpointerdown={(event) => handleResizePointerDown("bottom", event)}
      ></div>
      <div
        id="highlight-popover-resize-handle"
        class="popover-resize-corner"
        aria-hidden="true"
        title="Drag to resize (double-click to reset)"
        onpointerdown={(event) => handleResizePointerDown("corner", event)}
        ondblclick={handleResizeReset}
      ></div>
    {/if}
  </div>
{/if}

<style>
  .highlight-popover {
    position: absolute;
    z-index: 15;
    display: flex;
    flex-direction: column;
    max-width: calc(100% - 16px);
    background-color: var(--surface-paper);
    border: 1px solid var(--border-strong);
    border-radius: var(--radius-md);
    box-shadow:
      0 4px 12px rgba(26, 31, 43, 0.12),
      0 1px 3px rgba(26, 31, 43, 0.08);
    user-select: none;
  }

  .highlight-popover--note-open {
    width: 272px;
    height: 165px;
    min-width: min(272px, calc(100% - 16px));
    min-height: min(165px, calc(100% - 16px));
    max-height: calc(100% - 16px);
  }

  .highlight-popover--dragging,
  .highlight-popover--resizing {
    border-color: var(--accent-cobalt);
  }

  .popover-bar {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: 3px;
    height: 32px;
    padding: 0 5px;
    cursor: grab;
    touch-action: none;
  }

  .popover-bar:focus {
    outline: none;
  }

  .highlight-popover--dragging .popover-bar {
    cursor: grabbing;
  }

  .highlight-popover--note-open .popover-bar {
    justify-content: space-between;
  }

  .popover-swatches,
  .popover-actions {
    display: inline-flex;
    align-items: center;
    gap: 2px;
  }

  .popover-swatch-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 22px;
    height: 22px;
    padding: 0;
    border: none;
    border-radius: var(--radius-sm);
    background: transparent;
    cursor: pointer;
    transition: background-color 90ms ease;
  }

  .popover-swatch-btn:hover {
    background-color: var(--hover-subtle);
  }

  .popover-swatch-btn:focus-visible {
    outline-offset: -1px;
  }

  .popover-dot {
    display: block;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    border: 1px solid transparent;
    transition: box-shadow 90ms ease;
  }

  .popover-dot--yellow {
    background-color: var(--hl-yellow-swatch);
    border-color: var(--hl-yellow-swatch-border);
  }

  .popover-dot--green {
    background-color: var(--hl-green-swatch);
    border-color: var(--hl-green-swatch-border);
  }

  .popover-dot--pink {
    background-color: var(--hl-pink-swatch);
    border-color: var(--hl-pink-swatch-border);
  }

  .popover-swatch-btn[aria-pressed="true"] .popover-dot {
    box-shadow:
      0 0 0 1.5px var(--surface-paper),
      0 0 0 3px var(--ink-primary);
  }

  .popover-sep {
    flex-shrink: 0;
    width: 1px;
    height: 16px;
    margin: 0 2px;
    background-color: var(--border-subtle);
  }

  .highlight-popover--note-open .popover-sep {
    display: none;
  }

  .popover-icon-btn {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    padding: 0;
    border: 1px solid transparent;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--ink-muted);
    cursor: pointer;
    transition:
      background-color 90ms ease,
      color 90ms ease;
  }

  .popover-icon-btn:hover {
    background-color: var(--hover-subtle);
    color: var(--ink-primary);
  }

  .popover-icon-btn:active {
    background-color: var(--active-subtle);
  }

  .popover-note-btn--has-note {
    color: var(--ink-primary);
  }

  .popover-note-btn[aria-pressed="true"] {
    background-color: var(--accent-tint);
    color: var(--accent-cobalt);
  }

  .popover-note-btn[aria-pressed="true"]:hover {
    background-color: var(--accent-tint);
    color: var(--accent-hover);
  }

  .popover-note-indicator {
    position: absolute;
    top: 3px;
    right: 3px;
    width: 5px;
    height: 5px;
    border-radius: 50%;
    background-color: var(--accent-cobalt);
    box-shadow: 0 0 0 1.5px var(--surface-paper);
    pointer-events: none;
  }

  .popover-note-btn[aria-pressed="true"] .popover-note-indicator {
    box-shadow: 0 0 0 1.5px var(--surface-paper);
  }

  .popover-icon-btn--delete:hover,
  .popover-icon-btn--delete:focus-visible {
    background-color: var(--error-bg);
    color: var(--error-ink);
  }

  .popover-note-panel {
    flex: 1 1 auto;
    min-height: 0;
    display: flex;
    flex-direction: column;
    border-top: 1px solid var(--border-subtle);
    padding: 8px 10px 6px;
  }

  .popover-note-input {
    flex: 1 1 auto;
    width: 100%;
    min-height: 0;
    margin: 0;
    padding: 0;
    border: none;
    background: transparent;
    color: var(--ink-primary);
    font-size: 12.5px;
    line-height: 1.48;
    resize: none;
    overflow-y: auto;
    user-select: text;
  }

  .popover-note-input::placeholder {
    color: var(--ink-muted);
  }

  .popover-note-input:focus {
    outline: none;
  }

  .popover-note-input:focus-visible {
    outline: none;
  }

  .popover-note-footer {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    height: 24px;
    margin-top: 4px;
    padding-right: 14px;
  }

  .popover-note-status {
    font-size: 11.5px;
    font-weight: 450;
    color: var(--ink-muted);
    white-space: nowrap;
  }

  .popover-note-clear-btn {
    padding: 2px 6px;
    border: none;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--ink-muted);
    font-size: 11.5px;
    font-weight: 450;
    line-height: 1.3;
    cursor: pointer;
    transition:
      background-color 90ms ease,
      color 90ms ease;
  }

  .popover-note-clear-btn:hover,
  .popover-note-clear-btn:focus-visible {
    background-color: var(--error-bg);
    color: var(--error-ink);
  }

  .popover-resize-edge {
    position: absolute;
    z-index: 2;
    touch-action: none;
  }

  .popover-resize-edge--right {
    top: 32px;
    right: -2px;
    bottom: 12px;
    width: 6px;
    cursor: ew-resize;
  }

  .popover-resize-edge--bottom {
    left: 6px;
    right: 12px;
    bottom: -2px;
    height: 6px;
    cursor: ns-resize;
  }

  .popover-resize-corner {
    position: absolute;
    right: 0;
    bottom: 0;
    z-index: 3;
    width: 14px;
    height: 14px;
    cursor: nwse-resize;
    touch-action: none;
  }

  .popover-resize-corner::before,
  .popover-resize-corner::after {
    content: "";
    position: absolute;
    right: 3px;
    bottom: 3px;
    border-bottom: 1.25px solid var(--border-strong);
    transform: rotate(-45deg);
    transform-origin: bottom right;
    transition: border-color 90ms ease;
  }

  .popover-resize-corner::before {
    width: 8px;
    right: 4px;
    bottom: 6px;
  }

  .popover-resize-corner::after {
    width: 4.5px;
    right: 3.5px;
    bottom: 3px;
  }

  .popover-resize-corner:hover::before,
  .popover-resize-corner:hover::after {
    border-bottom-color: var(--ink-muted);
  }

  .highlight-popover--resizing .popover-resize-corner::before,
  .highlight-popover--resizing .popover-resize-corner::after {
    border-bottom-color: var(--accent-cobalt);
  }
</style>
