<script lang="ts">
  const NAV_LINKS = [
    { name: 'Home', href: '/home' },
    { name: 'Catalog', href: '/catalog' },
    { name: 'Collection', href: '/collection' },
    { name: 'About', href: '/about' },
    { name: 'Blog', href: '/Blog' }
  ];
</script>

<header class="border-b-4 border-indigo-500" id='header'>
  <div class="flex items-center justify-evenly gap-6 p-6">
    <a href="/" class="text-3xl font-bold">
      <span class="text-red-400">E</span><span class="">den</span>
    </a>
    <div class="flex gap-3" id="menu">
      {#each NAV_LINKS as item}
        <a href={item.href} class="text-xl uppercase font-bold">{item.name}</a>
      {/each}
    </div>
  </div>
</header>