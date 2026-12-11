<script lang="ts">
	import type { HTMLAttributes } from 'svelte/elements';

	import { cn } from '$lib/utils/cn';

	export type NavbarProps = WithElementRef<HTMLAttributes<HTMLElement>> & {
		label?: string;
	};

	let {
		ref = $bindable(null),
		children,
		class: classname,
		label = 'Main',
		...props
	}: NavbarProps = $props();
</script>

<header>
	<nav bind:this={ref} aria-label={label} class={cn(classname)} {...props}>
		<div class="mx-auto px-4 py-6 sm:px-6 lg:px-8">{@render children?.()}</div>
	</nav>
</header>
