<script lang="ts">
	import '../app.css';
	import Loading from '$lib/components/sections/Loading.svelte';
	// import Header from '$lib/components/sections/Header.svelte';

	let { children } = $props();
</script>

<div class="app">
	<!-- <Header /> -->
	<!-- <Loading/> -->
	<main class="flex flex-col flex-1 w-full border-gray-500">
		{@render children()}
	</main>
</div>

<style >
	.app {
		overflow: hidden;
		display: flex;
		flex-direction: column;
		/* width: 100vw; */
		/* min-height: 100vh; */
	}

	main {

		/* box-sizing: border-box; */
		margin: 0 1rem;
		border-left: 2px solid gray;
		border-right: 2px solid gray;
	}
</style>
