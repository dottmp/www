<script lang="ts">
	import { onMount } from 'svelte';
	import type { HTMLAttributes } from 'svelte/elements';

	import { cn } from '$lib/utils/cn';

	export type AsciiPrintProps = WithElementRef<HTMLAttributes<HTMLPreElement>> & {
		text: string;
		chunkSize?: number;
		delay?: number;
		reserveSpace?: boolean;
	};

	let {
		text,
		chunkSize = 16,
		delay = 0,
		class: className,
		reserveSpace = false,
		children
	}: AsciiPrintProps = $props();

	const lines = $derived(text.split('\n').length);

	let displayed = $state('');
	let done = $state(false);

	onMount(() => {
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
			displayed = text;
			done = true;
			return;
		}

		const chars = [...text].reverse();
		let banner = '';

		const tick = () => {
			const chunk = Array(chunkSize)
				.fill(null)
				.map(() => chars.pop() ?? '')
				.join('');

			if (!chunk) {
				displayed = banner;
				done = true;
				return;
			}

			banner += chunk;
			displayed = banner + '█';

			if (delay > 0) {
				setTimeout(tick, delay);
			} else {
				requestAnimationFrame(tick);
			}
		};

		requestAnimationFrame(tick);
	});
</script>

<pre
	style="background: transparent"
	style:min-height={reserveSpace ? `${lines}lh` : undefined}
	aria-hidden="true"
	class={cn(
		'font-mono text-xs leading-3 -tracking-widest',
		className
	)}>{displayed}{#if done && children}{@render children()}{/if}</pre>
