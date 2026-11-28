<script lang="ts">
  interface Props {
    size?: number;
  }

  let { size = 14 }: Props = $props();
</script>

<svg
  width={size}
  height={size}
  viewBox="0 0 16 16"
  fill="none"
  aria-hidden="true"
>
  <path
    d="M3.25 2.25h9.5A1.25 1.25 0 0 1 14 3.5v6.45c0 .33-.13.65-.37.88l-2.8 2.8c-.23.24-.55.37-.88.37H3.25A1.25 1.25 0 0 1 2 12.75V3.5a1.25 1.25 0 0 1 1.25-1.25Z"
    stroke="currentColor"
    stroke-width="1.4"
    stroke-linejoin="round"
  />
  <path
    d="M9.75 13.9V10.5a.75.75 0 0 1 .75-.75h3.4"
    stroke="currentColor"
    stroke-width="1.4"
    stroke-linecap="round"
    stroke-linejoin="round"
  />
  <path
    d="M4.75 5.5h6.5M4.75 8.25h4"
    stroke="currentColor"
    stroke-width="1.4"
    stroke-linecap="round"
  />
</svg>
