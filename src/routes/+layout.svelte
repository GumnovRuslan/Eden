<script lang="ts">
	import '../app.css';
	import Loading from '$lib/components/sections/Loading.svelte';
	// import Header from '$lib/components/sections/Header.svelte';

	let { children } = $props();
</script>

<div class="app">
	<!-- <Header /> -->
	<Loading/>
	<main class="border-gray-500">
		{@render children()}
	</main>
</div>

<style >
	.app {
		/* overflow: hidden; */
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		margin: 0 1rem;
		border-left: 2px solid gray;
		border-right: 2px solid gray;
	}

	main {
		flex: 1;
		display: flex;
		flex-direction: column;
		width: 100%;
		box-sizing: border-box;
	}
</style>
