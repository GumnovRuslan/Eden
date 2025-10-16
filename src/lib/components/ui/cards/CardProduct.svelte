<script lang="ts">
  import { cn } from "$lib/utils";
  import { fly } from "svelte/transition";
  import DescriptionCard from "./DescriptionCard.svelte";

  type TProps = {
    size?: 'default' | 'long'
    data: {
      image: string;
      title: string;
      size: string;
      price: string;
    }
  }

  let {
    size = 'default',
    data
  }: TProps = $props()
  let isOpenDescription = $state(false)
</script>

<div 
  data-id='card'
  class={cn(
    `relative w-[260px] ${size == 'default' ? 'aspect-4/5' : 'aspect-3/5'} h-max transition-transform ease-in-out duration-200 `,
    `before:content-[''] before:absolute before:w-full before:h-full before:inset-0 before:bg-[#4c465e52] before:[clip-path:polygon(8%_0%,100%_0,100%_92%,92%_100%,0_100%,0_8%)]`,
  )}>
  <DescriptionCard isOpen={isOpenDescription} text="Description"/>
  <div class={cn(
    "relative z-1 w-full h-full [filter:drop-shadow(6px_6px_2px_rgba(0,0,0,0.20))]",
    `before:content-[''] before:absolute before:bg-[#4a465e52] before:w-1 before:h-16 before:left-0.5 before:top-1/2 before:z-1`,
    `after:content-[''] after:absolute after:bg-[#4a465e52] after:w-1 after:h-16 after:right-0.5 after:top-9 after:z-1`
  )}>
    
    <div data-id='card-inner' class={cn("absolute inset-[1.5px] bg-[#f8f7fe] [clip-path:polygon(8%_0%,100%_0,100%_92%,92%_100%,0_100%,0_8%)] flex flex-col gap-3 p-4 z-0",)}>

      <div class="flex flex-1 justify-center items-center rounded-xl overflow-hidden">
        <img class="w-full h-full object-contain" src={data.image} alt={data.title} />
      </div>

      <div class="flex flex-col gap-1">
        <h3 class="font-semibold">{data.title}</h3>
        <p class="text-[#777] text-sm">{data.size}</p>
        <span class="self-end font-bold text-md">{data.price}</span>
      </div>
    </div>
  </div>
</div>