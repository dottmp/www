<script lang="ts">
	import '@fontsource-variable/ibm-plex-sans';
	import '@fontsource/ibm-plex-serif/100.css';
	import '@fontsource/ibm-plex-serif/200.css';
	import '@fontsource/ibm-plex-serif/300.css';
	import '@fontsource/ibm-plex-serif/400.css';
	import '@fontsource/ibm-plex-serif/500.css';
	import '@fontsource/ibm-plex-serif/600.css';
	import '@fontsource/ibm-plex-serif/700.css';
	import '@fontsource/ibm-plex-mono';

	import '$lib/styles/index.css';

	import { ModeWatcher } from 'mode-watcher';

	import { page } from '$app/state';
	import favicon from '$lib/assets/favicon.svg';
	import LlmTocLink from '$lib/components/llm-toc-link.svelte';
	import Starfield from '$lib/components/starfield.svelte';
	import '$lib/vim';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="canonical" href={page.url.href} />
	<meta property="og:type" content="website" />

	{#if page.data.meta?.title}
		<title>{page.data.meta.title}</title>
		<meta property="og:title" content={page.data.meta.title} />
	{/if}

	{#if page.data.meta?.description}
		<meta name="description" content={page.data.meta.description} />
		<meta property="og:description" content={page.data.meta.description} />
	{/if}

	{#if page.data.meta?.image}
		<meta property="og:image" content={page.data.meta.image} />
	{/if}

	{#if page.data.meta?.url}
		<meta property="og:url" content={page.data.meta.url} />
	{/if}
</svelte:head>

<!------------------------------------------------------------------------>
<!-- global                                                             -->
<!------------------------------------------------------------------------>
<ModeWatcher defaultMode="dark" />
<Starfield class="fixed h-screen w-screen" />
<LlmTocLink />
<!------------------------------------------------------------------------>
<!-- content                                                             -->
<!------------------------------------------------------------------------>
<div class="flex min-h-dvh flex-col antialiased">
	{@render children()}
</div>
