<script lang="ts">
	import type { HTMLAttributes } from 'svelte/elements';

	import { cn } from '$lib/utils/cn';

	export type AsciiPrintProps = WithElementRef<HTMLAttributes<HTMLDivElement>> & {
		text: string;
		/** `static` paints the whole banner at once; `typing` types it out. */
		mode?: 'static' | 'typing';
		/** Characters revealed per tick in typing mode. */
		chunkSize?: number;
		/** Milliseconds per tick in typing mode; 0 uses requestAnimationFrame. */
		delay?: number;
	};

	let {
		text,
		mode = 'typing',
		chunkSize = 16,
		delay = 0,
		class: className,
		children
	}: AsciiPrintProps = $props();

	const lines = $derived(text.split('\n').length);

	let typed = $state('');
	let done = $state(false);

	$effect(() => {
		typed = '';
		done = false;

		if (mode !== 'typing') {
			done = true;
			return;
		}

		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
			typed = text;
			done = true;
			return;
		}

		const chars = [...text];
		let index = 0;
		let cancelled = false;
		let timeout: ReturnType<typeof setTimeout> | undefined;
		let frame = 0;

		const tick = () => {
			if (cancelled) return;

			const chunk = chars.slice(index, index + chunkSize).join('');
			if (!chunk) {
				typed = text;
				done = true;
				return;
			}

			index += chunkSize;
			typed = chars.slice(0, index).join('') + '█';

			if (delay > 0) timeout = setTimeout(tick, delay);
			else frame = requestAnimationFrame(tick);
		};

		frame = requestAnimationFrame(tick);

		return () => {
			cancelled = true;
			cancelAnimationFrame(frame);
			clearTimeout(timeout);
		};
	});
</script>

<div
	style="background: transparent"
	style:min-height={mode === 'typing' ? `${lines}lh` : undefined}
	aria-hidden="true"
	class={cn('font-mono text-xs leading-3 -tracking-widest whitespace-pre', className)}
>
	{mode === 'typing' ? typed : text}{#if mode === 'static' || done}{@render children?.()}{/if}
</div>
