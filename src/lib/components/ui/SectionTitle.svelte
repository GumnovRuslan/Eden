<script lang="ts">
  import { cn } from "$lib/utils";

  type TProps = {
    children: any;
    position: 'center' | 'left'
  }

  let { children, position = 'center' }: TProps = $props();
</script>


{#if position === 'center'}
  <div class={cn(
    `relative h-max max-w-max min-w-md px-15 py-6`,
    `before:content-[''] before:absolute before:w-full before:h-full before:inset-0 before:bg-[#4c465e52] before:[clip-path:polygon(0%_0%,100%_0%,100%_60%,85%_100%,15%_100%,0%_60%)]`,
    `after:content-[''] after:absolute after:inset-[2px] after:bg-[#f8f7fe] after:[clip-path:polygon(0%_0%,100%_0%,100%_60%,85%_100%,15%_100%,0%_60%)]`
  )}>
    <div class="relative z-1 title text-center text-2xl uppercase font-bold">
      {@render children()}
    </div>
  </div>
{:else if position === 'left'}
  <div class={cn(
    `relative max-w-max min-w-md pb-6 h-20 flex flex-col justify-center align-middle`,
    `form before:content-[''] before:absolute before:w-full before:h-full before:inset-0 before:bg-[#4c465e52] before:[clip-path:polygon(0_0,100%_0,100%_55%,90%_100%,50%_100%,40%_70%,0_70%)]`,
    `after:content-[''] after:absolute after:inset-[2px] after:bg-[#f8f7fe] after:[clip-path:polygon(0_0,100%_0,100%_55%,90%_100%,50%_100%,40%_70%,0_70%)]`
  )}>
    <div class="relative z-1 titleasd text-center text-2xl uppercase font-bold h-max">
      {@render children()}
    </div>
  </div>
{/if}

