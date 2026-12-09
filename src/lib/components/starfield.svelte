<script lang="ts">
	import type { HTMLAttributes } from 'svelte/elements';

	import { afterNavigate } from '$app/navigation';
	import { cn } from '$lib/utils/cn';

	interface Star {
		x: number;
		y: number;
		size: number;
		opacity: number;
		symbol: string;
	}

	const charSets = ' .+*';
	const STARS_AMOUNT = 40;

	export type StarfieldProps = WithoutChildrenOrChild<HTMLAttributes<HTMLDivElement>>;

	let { class: classname, ...props }: StarfieldProps = $props();

	let stars = $state<Star[]>([]);

	function createStar(): Star {
		return {
			x: Math.random() * 100,
			y: Math.random() * 100,
			size: 8 + Math.random() * 12,
			opacity: 0.15 + Math.random() * 0.35,
			symbol: charSets[Math.floor(Math.random() * charSets.length)]
		};
	}

	function reposition() {
		stars = Array.from({ length: STARS_AMOUNT }, createStar);
	}

	afterNavigate(({ from, to }) => {
		if (from?.url.href === to?.url.href) return;
		reposition();
	});
</script>

<div
	class={cn('relative -z-10 flex-1 overflow-hidden font-mono text-foreground/50', classname)}
	{...props}
>
	{#each stars as star, index (index)}
		<div
			class="star absolute"
			style="left: {star.x}%; top: {star.y}%; font-size: {star.size}px; opacity: {star.opacity};"
		>
			{star.symbol}
		</div>
	{/each}
</div>

<style>
	.star {
		transition:
			left 600ms steps(6, end),
			top 600ms steps(6, end),
			font-size 600ms steps(6, end),
			opacity 600ms steps(6, end);
	}

	@media (prefers-reduced-motion: reduce) {
		.star {
			transition: none;
		}
	}
</style>
