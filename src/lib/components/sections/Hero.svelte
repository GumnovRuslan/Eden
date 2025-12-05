<script lang="ts">
  import CardProduct from "../ui/cards/CardProduct.svelte";
  import Ribbon from "../ui/Ribbon.svelte";
  import SectionTitle from "../ui/SectionTitle.svelte";

  const data = {
    title: 'ONIMORI SHOES',
    size: "M/12", 
    price: '$89', 
    image: '/images/svelte-logo.svg'
  }
</script>

<div class="flex flex-col gap-8">
  <!-- <Ribbon text="+ Welcome"/> -->
  <SectionTitle variant='center'><h2>About Us</h2></SectionTitle>
  <SectionTitle variant='left'><h2>About Us</h2></SectionTitle>
  <div class="flex gap-5">
    <CardProduct {data} size='default'/>
    <CardProduct {data} size='long'/>
  </div>
</div>


