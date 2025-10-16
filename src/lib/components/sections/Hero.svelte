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

<Ribbon text="+ Welcome"/>
<SectionTitle position='center'><h2>About Us</h2></SectionTitle>
<SectionTitle position='left'><h2>About Us</h2></SectionTitle>
<div class="flex gap-5">
  <CardProduct {data} size='default'/>
  <CardProduct {data} size='long'/>
</div>

