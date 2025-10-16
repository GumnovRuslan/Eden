<script lang="ts">
  import { cn } from "$lib/utils";
  import { fade } from "svelte/transition";

  let isLoad = $state(true)

  $effect(() => {
    isLoad = false
  })
</script>

{#if isLoad}
  <div transition:fade|global class={cn(
  `fixed left-0 top-0 bg-black  w-full h-dvh z-10`,)}></div>
{/if}
