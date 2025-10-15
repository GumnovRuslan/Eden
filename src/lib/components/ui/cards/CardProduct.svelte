<script lang="ts">
  import { cn } from "$lib/utils";

  type TProps = {
    image: string;
    title: string;
    size: string;
    price: string
  }

  let {
    image,
    title,
    size,
    price
  }: TProps = $props()
</script>

<div 
  data-id='card'
  class={cn(
    `relative w-[260px] aspect-4/5 transition-transform ease-in-out duration-200 [filter:drop-shadow(6px_6px_2px_rgba(0,0,0,0.20))]`,
    `before:content-[''] before:absolute before:w-full before:h-full before:inset-0 before:bg-[#4c465e52] before:[clip-path:polygon(8%_0%,100%_0,100%_92%,92%_100%,0_100%,0_8%)]`,
    `hover:transform hover:-translate-y-1`
  )}>
  
  <div class={cn(
    "relative z-1 w-full h-full",
    `before:content-[''] before:absolute before:bg-[#4a465e52] before:w-1 before:h-16 before:left-0.5 before:top-1/2 before:z-1`,
    `after:content-[''] after:absolute after:bg-[#4a465e52] after:w-1 after:h-16 after:right-0.5 after:top-9 after:z-1`
  )}>
    
    <div data-id='card-inner' class={cn("absolute inset-[1.5px] bg-[#f8f7fe] [clip-path:polygon(8%_0%,100%_0,100%_92%,92%_100%,0_100%,0_8%)] flex flex-col gap-3 p-4 z-0",)}>
      <div class="relative w-7 h-6">
        <svg viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg">
          <polygon points="15,8 50,8 50,30 35,56 0,56 0,35" fill="none" stroke="red" stroke-width="3"/>
        </svg>
        <div class="absolute top-3 left-0 border-2 border-red-500 px-3 w-fit z-10 bg-white">
          <span class="text-xs text-red-400">Description</span>
        </div>
      </div>

      <div class="flex flex-1 justify-center items-center rounded-xl overflow-hidden">
        <img class="w-full h-full object-contain" src={image} alt={title} />
      </div>

      <div class="flex flex-col gap-1">
        <h3 class="font-semibold">{title}</h3>
        <p class="text-[#777] text-sm">{size}</p>
        <span class="self-end font-bold text-md">{price}</span>
      </div>
    </div>
  </div>
</div>