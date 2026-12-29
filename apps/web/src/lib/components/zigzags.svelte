<script lang="ts">
  const path = (x: number) => `M${x} 0 L${x + 36} 30 L${x} 60`

  const tile = (paths: string[]) =>
    `url("data:image/svg+xml,${encodeURIComponent(
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 60"><path d="${paths.join(' ')}" fill="none" stroke="black" stroke-width="20" stroke-linejoin="round" stroke-linecap="round"/></svg>`
    )}")`

  const single = tile([path(12)])
  const double = tile([path(12), path(72)])
</script>

<div
  class="zigzag"
  aria-hidden="true"
  data-side="start"
  style:--single={single}
  style:--double={double}
></div>
<div
  class="zigzag"
  aria-hidden="true"
  data-side="end"
  style:--single={single}
  style:--double={double}
></div>

<style>
  .zigzag {
    --width: 14rem;
    --tile: var(--single);
    display: none;
    position: fixed;
    z-index: -1;
    inset-block: 0;
    inline-size: var(--width);
    background: var(--background-l1);
    mask:
      var(--tile) center top / var(--width) calc(var(--width) / 2) repeat,
      linear-gradient(
          to bottom,
          transparent var(--header-height),
          black calc(var(--header-height) + 6rem)
        )
        no-repeat;
    mask-composite: intersect;
    pointer-events: none;

    /* single zigzag on medium screens */
    @media (width >= 48rem) {
      display: block;
    }

    /* double zigzag on large screens */
    @media (width >= 80rem) {
      --tile: var(--double);
    }

    &[data-side='start'] {
      inset-inline-start: 3%;
    }

    &[data-side='end'] {
      inset-inline-end: 3%;
      transform: scaleX(-1);
    }
  }
</style>
