<svelte:options runes={true} />

<script lang="ts">
  import { onMount } from "svelte";
  import Dygraph from "dygraphs";
  import "dygraphs/dist/dygraph.css";

  let {
    options = {
      data: "",
      fullscreen: false
    },
    class: classes = ""
  }: {
    options: { data: string; fullscreen: boolean };
    class?: string;
  } = $props();

  let element: HTMLElement;
  let legendElement: HTMLDivElement;

  let graph = $state.raw<Dygraph>();

  onMount(() => {
    const chart = new Dygraph(element, options.data, {
      labelsDiv: legendElement
    });
    graph = chart;
    return () => chart.destroy();
  });

  $effect(() => {
    graph?.updateOptions({ file: options.data });
  });

  $effect(() => {
    void options.fullscreen;
    graph?.resize();
  });
</script>

<div class="coordinates" bind:this={legendElement} aria-live="polite"></div>
<div bind:this={element} class={classes}></div>

<style>
  .coordinates {
    position: absolute;
    top: 72px;
    left: 10px;
    right: 10px;
    z-index: 10;
    font-size: 0.95rem;
    line-height: 1.4;
    text-align: center;
    color: var(--body-color);
    font-variant-numeric: tabular-nums;
    pointer-events: none;
  }

  .chart {
    position: absolute;
    inset: 100px 10px 10px 10px;
  }

  .chart :global(.dygraph-axis-label) {
    color: var(--body-color);
  }
</style>
