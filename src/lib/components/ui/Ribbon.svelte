<script lang="ts">
  type TProps = {
    text: string
    speed?: number
  }

  let {text = '+ Welcome', speed = 100}: TProps = $props()
  let repeats: number[] = $state([]);
  let duration: number = $state(0);

  let container: HTMLDivElement;
  let sample: HTMLSpanElement;
  const pixelsPerSecond = speed;

  const calculateRepeats = () => {
    if (!container || !sample) return;

    const containerWidth = container.offsetWidth;
    const spanWidth = sample.offsetWidth;

    if (spanWidth === 0) return;

    const count = Math.ceil(containerWidth / spanWidth) + 1;

    repeats = Array(count * 2).fill(0);

    const totalWidth = spanWidth * count * 2;
    duration = totalWidth / pixelsPerSecond;
    return {repeats, duration}
  }

  $effect.root(() => {
    queueMicrotask(() => calculateRepeats());
  });
</script>

<svelte:window onresize={calculateRepeats} />

<div bind:this={container} class="bg-red-400 w-full overflow-hidden py-3">
  <div
    class="flex w-max whitespace-nowrap animate-scroll"
    style={`animation-duration: ${duration}s`}
  >
    <span
      bind:this={sample}
      class="text-white uppercase font-bold text-lg mx-8 opacity-0 absolute"
    >
      {text}
    </span>

    {#each repeats as _, i (i)}
      <span class="text-white uppercase font-bold text-lg mx-8">{text}</span>
    {/each}
  </div>
</div>

<style>
  @keyframes scroll {
    from { transform: translateX(0) }
    to { transform: translateX(-50%) }
  }

  .animate-scroll {
    animation-name: scroll;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
  }
</style>