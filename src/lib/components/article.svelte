<script lang="ts">
	import type { HTMLAttributes } from 'svelte/elements';

	import { resolve } from '$app/paths';
	import { cn } from '$lib/utils/cn';
	import { formatDate } from '$lib/utils/date';

	export type ArticleProps = WithoutChildrenOrChild<HTMLAttributes<HTMLElement>> & {
		article: App.Article;
		focusIndex?: number;
	};

	let { article, class: classname, focusIndex, ...props }: ArticleProps = $props();
</script>

<article
	tabindex="-1"
	class={cn(
		'group relative outline-hidden has-[:focus-visible]:bg-foreground/85 motion-safe:transition-colors',
		classname
	)}
	{...props}
>
	<div class="inline-flex items-center gap-2">
		<h2
			class="line-clamp-1 font-medium text-muted-foreground group-has-[:focus-visible]:text-background [.group:hover:not(:has(:focus-visible))_&]:text-foreground"
		>
			<a
				data-focus-index={focusIndex}
				class="outline-none"
				href={resolve(`/articles/${article.slug}`)}
			>
				<span class="absolute -inset-x-4 -inset-y-6 z-20 sm:-inset-x-6"></span>
				<span class="relative z-10">{article.title}</span>
			</a>
		</h2>

		<time
			datetime={article.date}
			class="text-xs leading-0 text-nowrap text-muted-foreground group-has-[:focus-visible]:text-background [.group:hover:not(:has(:focus-visible))_&]:text-foreground"
		>
			{formatDate(new Date(article.date))}
		</time>
	</div>

	<p
		class="text-muted-foreground group-has-[:focus-visible]:text-background [.group:hover:not(:has(:focus-visible))_&]:text-foreground"
	>
		{article.description}
	</p>
</article>
