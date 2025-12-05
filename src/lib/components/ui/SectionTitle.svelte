<script lang="ts">
  import { cn } from "$lib/utils";

  type TProps = {
    children: any;
    variant: 'center' | 'left'
  }

  let { children, variant = 'center' }: TProps = $props();
</script>


{#if variant === 'center'}
  <div class={cn(
    `relative h-max max-w-max min-w-md px-15 py-6`,
    `before:content-[''] before:absolute before:w-full before:h-full before:top-0 before:left-0 before:bg-[#4c465e52] before:[clip-path:polygon(0%_0%,100%_0%,100%_61%,85%_100%,15%_100%,0%_61%)]`,
    `after:content-[''] after:absolute after:top-0 after:left-0 after:w-full after:h-full after:scale-x-[99.2%] after:scale-y-[95.5%] after:bg-[#f8f7fe] after:[clip-path:polygon(0%_0%,100%_0%,100%_60%,85%_100%,15%_100%,0%_60%)]`
  )}>
    <div class="relative z-1 title text-center text-2xl uppercase font-bold">
      {@render children()}
    </div>
  </div>
{:else if variant === 'left'}
  <div class={cn(
    `relative max-w-max min-w-md pb-6 h-20 flex flex-col justify-center align-middle`,
    `form before:content-[''] before:absolute before:w-full before:h-full before:inset-0 before:bg-[#4c465e52] before:[clip-path:polygon(0_0,100%_0,100%_55%,90%_100%,50%_100%,40%_71.5%,0_71.5%)]`,
    `after:content-[''] after:absolute after:top-0 after:left-0 after:w-full after:h-full after:scale-x-99 after:scale-y-[95%] after:bg-[#f8f7fe] after:[clip-path:polygon(0_0,100%_0,100%_55%,90%_100%,50%_100%,40%_70%,0_70%)]`
  )}>
    <div class="relative z-1 titleasd text-center text-2xl uppercase font-bold h-max">
      {@render children()}
    </div>
  </div>
{/if}

