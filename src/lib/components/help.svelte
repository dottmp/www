<script lang="ts">
	import type { HTMLAttributes } from 'svelte/elements';

	import { helpStore } from '$lib/stores/help.store';
	import { cn } from '$lib/utils/cn';
	import { vim } from '$lib/vim';
	import type { Map } from '$lib/vim/core/keymap';

	export type DialogProps = WithElementRef<HTMLAttributes<HTMLDialogElement>> & {};

	let dialog: HTMLDialogElement | undefined;

	let { ref = $bindable(null), class: classname, ...props }: DialogProps = $props();

	$effect(() => {
		if ($helpStore.open) {
			dialog?.showModal();
			const timer = setTimeout(() => dialog?.querySelector('button')?.focus());
			return () => clearTimeout(timer);
		}

		dialog?.close();
	});

	function onAction(keymap: Map) {
		keymap.rhs();
		helpStore.set({ open: false });
	}

	function onKeydown(e: KeyboardEvent) {
		if (e.key !== 'ArrowDown' && e.key !== 'ArrowUp') return;
		e.preventDefault();

		const buttons = Array.from(dialog?.querySelectorAll<HTMLButtonElement>('li button') ?? []);
		const current = document.activeElement as HTMLButtonElement;
		const index = buttons.indexOf(current);

		if (e.key === 'ArrowDown') {
			buttons[(index + 1) % buttons.length]?.focus();
		} else {
			buttons[(index - 1 + buttons.length) % buttons.length]?.focus();
		}
	}
</script>

<button onclick={() => helpStore.set({ open: true })} class="btn btn-text">?: help</button>

<dialog
	bind:this={dialog}
	class={cn(
		'm-auto h-fit w-125 overflow-y-auto border border-border bg-background outline-0 ',
		classname
	)}
	aria-labelledby="help-title"
	onclick={(e) => {
		if (e.target === dialog) helpStore.set({ open: false });
	}}
	oncancel={() => helpStore.set({ open: false })}
	onkeydown={onKeydown}
	{...props}
>
	<h2 id="help-title" class="sr-only">Keyboard shortcuts</h2>

	<ul class="size-full">
		{#if $helpStore.open}
			{#each vim.keymap.all() as keymap (keymap.opts?.name)}
				<li>
					<button
						class="grid w-full cursor-pointer grid-cols-8 items-center gap-x-3 px-6 py-2 text-start text-base leading-relaxed text-muted-foreground hover:bg-muted/20 hover:text-foreground focus-visible:text-foreground focus-visible:outline-1 focus-visible:-outline-offset-4 focus-visible:outline-muted-foreground focus-visible:outline-dashed sm:text-sm"
						onclick={() => onAction(keymap)}
					>
						<span class="col-span-2 block">
							{keymap.lhs}
						</span>

						<span class="col-span-6 block">
							{keymap.opts?.desc}
						</span>
					</button>
				</li>
			{/each}
		{/if}
	</ul>
</dialog>
