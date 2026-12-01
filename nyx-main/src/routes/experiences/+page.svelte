<script lang="ts">
	import {
		IconArrowRight,
		IconBriefcase,
		IconCalendarEvent,
		IconExternalLink
	} from '@tabler/icons-svelte';
	import { site } from '$lib/config/site';
	import { formatDate } from '$utils/date';

	// site.ts keeps these newest first for the home page; this page reads oldest first
	const entries = [...site.experience].reverse();

	const month = (date: string) => formatDate(date, { yearMonthOnly: true, shortMonth: true });
</script>

<svelte:head>
	<title>Experiences | {site.identity.name}</title>
</svelte:head>

<div class="space-y-8">
	<h1 class="mb-8 flex items-center gap-3 text-3xl font-bold">
		<IconBriefcase size={30} class="text-accent" />
		<span>Experiences</span>
	</h1>

	<ol class="border-surface1 ml-1.5 space-y-6 border-l md:ml-3">
		{#each entries as item (item.company)}
			<li class="relative pl-5 md:pl-8">
				<!-- the dot sits on the timeline, level with the logo -->
				<span
					class="bg-accent absolute top-[35px] -left-[5.5px] size-2.5 rounded-full"
					aria-hidden="true"
				></span>
				<div class="border-surface0 bg-base space-y-3 rounded-xl border p-5 shadow-lg">
					<div class="flex items-center gap-3">
						<div class="flex h-10 min-w-16 shrink-0 items-center justify-center gap-2">
							<img
								src={item.logoUrl}
								alt={item.logoAlt}
								class="h-10 w-auto max-w-16 object-contain"
							/>
							{#if item.secondLogo}
								<img
									src={item.secondLogo.url}
									alt={item.secondLogo.alt}
									class="h-10 w-auto max-w-16 object-contain"
								/>
							{/if}
						</div>
						<div class="min-w-0">
							<h2 class="text-text text-lg font-semibold">{item.company}</h2>
							<p class="text-subtext0 text-sm">{item.role}</p>
						</div>
					</div>
					<p class="text-overlay1 flex items-center gap-1.5 text-xs">
						<IconCalendarEvent size={14} class="shrink-0" />
						{month(item.startDate)} – {item.endDate ? month(item.endDate) : 'Present'}
					</p>
					{#if item.details}
						<p class="text-subtext1 text-sm leading-relaxed">{item.details}</p>
					{/if}
					<div class="flex flex-wrap items-center gap-x-5 gap-y-2 text-sm">
						{#if item.page}
							<a
								href={item.page}
								class="text-accent group inline-flex items-center gap-1 font-medium"
							>
								Read the full story
								<IconArrowRight
									size={16}
									class="transition-transform duration-200 group-hover:translate-x-0.5"
								/>
							</a>
						{/if}
						<a
							href={item.url}
							target="_blank"
							rel="noopener noreferrer"
							class="text-subtext1 hover:text-accent inline-flex items-center gap-1 transition-colors"
						>
							{new URL(item.url).hostname.replace(/^www\./, '')}
							<IconExternalLink size={14} stroke={1.5} />
						</a>
					</div>
				</div>
			</li>
		{/each}
	</ol>
</div>
