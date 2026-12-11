<script lang="ts">
	import { onDestroy } from 'svelte';
	import type { HTMLAttributes } from 'svelte/elements';

	import { afterNavigate } from '$app/navigation';
	import { cn } from '$lib/utils/cn';

	interface Star {
		id: number;
		x: number;
		y: number;
		size: number;
		opacity: number;
		symbol: string;
		spinner: boolean;
		offset: number;
	}

	const charSets = ' .+*';
	const STARS_AMOUNT = 40;

	const SPINNER_FRAMES = ['·', '✢', '✳', '✶', '✻', '✽'];
	const FRAME_MS = 120;
	const CYCLE_FRAMES = 6;
	const SPINNER_RATIO = 0.1;
	const WINK_CHANCE = 1 / 3;
	const NAV_SETTLE_MS = 620;
	const FIRST_SETTLE_MS = 150;
	const IDLE_MIN_MS = 18_000;
	const IDLE_MAX_MS = 40_000;

	export type StarfieldProps = WithoutChildrenOrChild<HTMLAttributes<HTMLDivElement>>;

	let { class: classname, ...props }: StarfieldProps = $props();

	let stars = $state<Star[]>([]);

	// -1 means idle. otherwise index into SPINNER_FRAMES
	let frame = $state(-1);

	let cycle: ReturnType<typeof setInterval> | undefined;
	let navWink: ReturnType<typeof setTimeout> | undefined;
	let idleWink: ReturnType<typeof setTimeout> | undefined;
	let firstSettle: ReturnType<typeof setTimeout> | undefined;

	const reducedMotion = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches;

	function stopCycle() {
		if (cycle) clearInterval(cycle);

		cycle = undefined;
		frame = -1;
	}

	function startCycle() {
		stopCycle();

		if (reducedMotion()) return;

		let tick = 0;
		frame = 0;

		cycle = setInterval(() => {
			tick += 1;
			if (tick >= CYCLE_FRAMES) {
				stopCycle();

				return;
			}
			frame = tick;
		}, FRAME_MS);
	}

	function wink() {
		clearTimeout(navWink);
		navWink = undefined;

		if (!reducedMotion() && !document.hidden) {
			stars = stars.map((star) => ({ ...star, spinner: Math.random() < SPINNER_RATIO }));

			startCycle();
		}

		scheduleIdleWink();
	}

	function scheduleIdleWink() {
		clearTimeout(idleWink);

		if (reducedMotion()) return;

		idleWink = setTimeout(wink, IDLE_MIN_MS + Math.random() * (IDLE_MAX_MS - IDLE_MIN_MS));
	}

	function createStar(id: number): Star {
		return {
			id,
			x: Math.random() * 100,
			y: Math.random() * 100,
			size: 8 + Math.random() * 12,
			opacity: 0.15 + Math.random() * 0.35,
			symbol: charSets[Math.floor(Math.random() * charSets.length)],
			spinner: Math.random() < SPINNER_RATIO,
			offset: Math.floor(Math.random() * SPINNER_FRAMES.length)
		};
	}

	function reposition() {
		stars = Array.from({ length: STARS_AMOUNT }, (_, index) => createStar(index));
	}

	afterNavigate(({ from, to }) => {
		if (from?.url.href === to?.url.href) return;

		reposition();
		stopCycle();
		clearTimeout(navWink);
		clearTimeout(firstSettle);
		navWink = undefined;

		if (from) {
			if (Math.random() < WINK_CHANCE) navWink = setTimeout(wink, NAV_SETTLE_MS);
		} else {
			firstSettle = setTimeout(() => {
				reposition();

				navWink = setTimeout(wink, NAV_SETTLE_MS);
			}, FIRST_SETTLE_MS);
		}

		scheduleIdleWink();
	});

	onDestroy(() => {
		stopCycle();
		clearTimeout(navWink);
		clearTimeout(idleWink);
		clearTimeout(firstSettle);
	});
</script>

<div
	class={cn('relative -z-10 flex-1 overflow-hidden font-mono text-foreground/50', classname)}
	{...props}
>
	{#each stars as star (star.id)}
		{@const winking = star.spinner && frame >= 0}
		{@const opacity = winking ? Math.min(1, star.opacity * 3) : star.opacity}
		<div
			class="star absolute"
			style="left: {star.x}%; top: {star.y}%; font-size: {star.size}px; opacity: {opacity};"
		>
			{winking ? SPINNER_FRAMES[(frame + star.offset) % SPINNER_FRAMES.length] : star.symbol}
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
