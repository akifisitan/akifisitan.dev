<script lang="ts">
	type Project = {
		name: string;
		description: string;
		link?: string;
		icon: string;
	};
	let { project }: { project: Project } = $props();
</script>

{#if project.link}
	<a
		href={project.link}
		target="_blank"
		rel="noopener noreferrer"
		class="flex rounded-lg px-3.5 py-2 text-zinc-950 opacity-50 transition-all duration-200 ease-out hover:bg-[#9fd02311] hover:opacity-100 dark:text-zinc-50"
	>
		<img
			class="mr-5 size-9 shrink-0 self-center"
			src="icons/{project.icon}.svg"
			alt="{project.name} icon"
		/>
		<div>
			<h3>{project.name}</h3>
			<p class="text-sm opacity-50">{project.description}</p>
		</div>
	</a>
{:else}
	<div
		class="flex rounded-lg px-3.5 py-2 text-zinc-950 opacity-50 transition-all duration-200 ease-out select-none hover:bg-[#9fd02311] hover:opacity-100 dark:text-zinc-50"
	>
		<img
			class="mr-5 size-9 shrink-0 self-center"
			src="icons/{project.icon}.svg"
			alt="{project.name} icon"
		/>
		<div>
			<h3>{project.name}</h3>
			<p class="text-sm opacity-50">{project.description}</p>
		</div>
	</div>
{/if}
