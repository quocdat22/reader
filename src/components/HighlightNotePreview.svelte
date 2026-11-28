<script lang="ts">
  import { untrack } from "svelte";
  import {
    computePopoverPosition,
    formatHighlightNotePreview,
  } from "../lib/domain/highlights";
  import type { AppStore } from "../lib/state/app-store.svelte";

  const PREVIEW_GAP_PX = 6;

  interface Props {
    store: AppStore;
    getViewportEl?: () => HTMLElement | null;
  }

  let { store, getViewportEl }: Props = $props();
  let previewEl = $state<HTMLDivElement | null>(null);
  let previewSize = $state({ width: 220, height: 34 });
  let containerSize = $state({ width: 800, height: 600 });

  const hover = $derived(
    store.activeHighlightPopover === null ? store.hoveredHighlightNote : null,
  );
  const doc = $derived(store.activeDoc);
  const highlight = $derived.by(() => {
    if (!hover || !doc || doc.documentId !== hover.documentId) {
      return null;
    }
    return (
      doc.highlights.items.find((item) => item.id === hover.highlightId) ?? null
    );
  });
  const previewText = $derived(formatHighlightNotePreview(highlight?.note));

  const position = $derived.by(() => {
    if (!hover) {
      return { left: 8, top: 8, placement: "above" as const };
    }
    return computePopoverPosition({
      anchorRect: hover.anchorRect,
      popoverWidth: previewSize.width,
      popoverHeight: previewSize.height,
      containerWidth: containerSize.width,
      containerHeight: containerSize.height,
      gap: PREVIEW_GAP_PX,
    });
  });

  $effect(() => {
    const el = previewEl;
    const activeHover = hover;
    void previewText;
    if (!el || !activeHover) {
      return;
    }

    const hostEl = el.parentElement;
    const vpEl = getViewportEl?.() ?? null;

    const measure = () => {
      const nextWidth = el.offsetWidth || 220;
      const nextHeight = el.offsetHeight || 34;
      const nextContainerW =
        vpEl?.clientWidth || hostEl?.clientWidth || window.innerWidth;
      const nextContainerH =
        vpEl?.clientHeight || hostEl?.clientHeight || window.innerHeight;
      untrack(() => {
        if (
          previewSize.width !== nextWidth ||
          previewSize.height !== nextHeight
        ) {
          previewSize = { width: nextWidth, height: nextHeight };
        }
        if (
          containerSize.width !== nextContainerW ||
          containerSize.height !== nextContainerH
        ) {
          containerSize = { width: nextContainerW, height: nextContainerH };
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
</script>

{#if hover && highlight && previewText}
  <div
    id="highlight-note-preview"
    class={`highlight-note-preview highlight-note-preview--${highlight.color}`}
    role="tooltip"
    data-placement={position.placement}
    style:left={`${position.left}px`}
    style:top={`${position.top}px`}
    bind:this={previewEl}
  >
    <p class="note-preview-text">{previewText}</p>
  </div>
{/if}

<style>
  .highlight-note-preview {
    position: absolute;
    z-index: 14;
    max-width: min(260px, calc(100% - 16px));
    padding: 6px 10px 6px 9px;
    background-color: var(--surface-paper);
    border: 1px solid var(--border-strong);
    border-left-width: 3px;
    border-radius: var(--radius-md);
    box-shadow:
      0 3px 10px rgba(26, 31, 43, 0.1),
      0 1px 2px rgba(26, 31, 43, 0.06);
    pointer-events: none;
    user-select: none;
    animation: note-preview-in 90ms ease;
  }

  .highlight-note-preview--yellow {
    border-left-color: var(--hl-yellow-swatch);
  }

  .highlight-note-preview--green {
    border-left-color: var(--hl-green-swatch);
  }

  .highlight-note-preview--pink {
    border-left-color: var(--hl-pink-swatch);
  }

  .note-preview-text {
    margin: 0;
    color: var(--ink-primary);
    font-size: 12px;
    font-weight: 400;
    line-height: 1.45;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    display: -webkit-box;
    -webkit-line-clamp: 4;
    line-clamp: 4;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  @keyframes note-preview-in {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }
</style>
