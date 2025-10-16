<script lang="ts">
  import { cn } from "$lib/utils";
  import { fly } from "svelte/transition";

  type TProps = {
    isOpen: Boolean;
    text: string;
    styles?: string;
  }

  let {isOpen = $bindable(), text, styles}: TProps = $props()
</script>

<div data-id='description' class={cn("absolute top-1 left-4 w-max z-2", styles)}>
  <div class="relative">
    <button type="button" class="w-7 h-6" onclick={() => isOpen = !isOpen} aria-label='button description'>
      <svg viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg">
        <polygon points="15,8 50,8 50,30 35,56 0,56 0,35" fill="none" stroke="red" stroke-width="3"/>
      </svg>
    </button>
    {#if isOpen}
      <div transition:fly={{y: 3}} class={cn(`absolute top-3 right-0 border-2 border-red-500 px-3 w-fit z-10 bg-white`)}>
        <span class="text-xs text-red-400 shadow-xl">{text}</span>
      </div>
    {/if}
  </div>
</div>