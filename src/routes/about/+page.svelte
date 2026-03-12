<script lang="ts">
	type Project = {
		id: number;
		title: string;
		description: string;
		tags: string[];
		date: string;
		expanded: boolean;
		image?: string;
	};

	let projects = $state<Project[]>([
		{
			id: 1,
			title: 'My two cats',
			description:
				'The grey cat is doudou, and the white cat is lilcat; my uncle give me doudou when I was 14 as a present and I pick lilcat up in a frozen winter in 2023.',
			tags: ['Cute', 'Cats'],
			date: 'March 2026',
			image: '/Cats.jpg',
			expanded: false
			
		},
		{
			id: 2,
			title: 'NewYear Feast!',
			description:
				'We made dumplings together in new year eve, fill with lamb-carrot and shrimp-egg-squash. I cook three dishes: braised fish, sweet and sour rib and oxtail soup. ',
			tags: ['Cooking', 'Feast'],
			date: 'February 2026',
			image: '/feast.jpg',
			expanded: false
		},
		{
			id: 3,
			title: 'where do the plants go?',
			description:
				'Is someone inside watering it?',
			tags: ['Narure', 'Uchicago'],
			date: 'February 2026',
			image: '/plant.jpg',
			expanded: false
		},
	]);

	let projectCount = $derived(projects.length);

	function toggleProject(id: number) {
		projects = projects.map((project) =>
			project.id === id ? { ...project, expanded: !project.expanded } : project
		);
	}
</script>

<h1>Cats, Cooking, and the world around me</h1>
<p class="subtitle">{projectCount} Posts here...about my daily life!</p>

<div class="projects-grid">
	{#each projects as project (project.id)}
		<article class="project-card" aria-labelledby={`project-title-${project.id}`}>
			<div class="card-header">
				<h2 id={`project-title-${project.id}`}>{project.title}</h2>
				<span class="date">{project.date}</span>
			</div>

			<div class="tags" aria-label="Project tags">
				{#each project.tags as tag (`${project.id}-${tag}`)}
					<span class="tag">{tag}</span>
				{/each}
			</div>

{#if project.expanded}
	<div id={`project-description-${project.id}`} class="expanded-content">
		<p class="description">{project.description}</p>

		{#if project.image}
			<img
				class="project-image"
				src={project.image}
				alt={project.title}
			/>
		{/if}
	</div>
{/if}
			<button
				class="toggle-btn"
				type="button"
				onclick={() => toggleProject(project.id)}
				aria-expanded={project.expanded}
				aria-controls={`project-description-${project.id}`}
			>
				{project.expanded ? 'Show Less' : 'Show More'}
			</button>
		</article>
	{/each}
</div>

<style>
	h1 {
		margin-bottom: 0.25rem;
	}

	.subtitle {
		color: #666;
		margin-bottom: 2rem;
	}

	.projects-grid {
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.project-card {
		background: white;
		border: 1px solid #ddd;
		border-radius: 8px;
		padding: 1.5rem;
		transition: box-shadow 0.2s;
	}

	.project-card:hover {
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
	}

	.card-header {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		gap: 1rem;
		margin-bottom: 0.75rem;
	}

	.card-header h2 {
		margin: 0;
		font-size: 1.25rem;
	}

	.date {
		color: #888;
		font-size: 0.85rem;
		white-space: nowrap;
	}

	.tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		margin-bottom: 0.75rem;
	}

	.tag {
		background: #f0e8e0;
		color: #6b4c3b;
		padding: 0.2rem 0.65rem;
		border-radius: 12px;
		font-size: 0.8rem;
	}

	.description {
		color: #444;
		line-height: 1.6;
		margin-bottom: 0.75rem;
		padding-top: 0.75rem;
		border-top: 1px solid #eee;
	}

	.toggle-btn {
		background: none;
		border: 1px solid #ccc;
		color: #555;
		padding: 0.45rem 0.9rem;
		border-radius: 6px;
		cursor: pointer;
		font-size: 0.9rem;
		font-family: inherit;
	}

	.toggle-btn:hover {
		border-color: #8b0000;
		color: #8b0000;
	}

	@media (max-width: 640px) {
		.card-header {
			flex-direction: column;
		}
	}
	.expanded-content {
	padding-top: 0.75rem;
	border-top: 1px solid #eee;
	margin-bottom: 0.75rem;
}

	.description {
	color: #444;
	line-height: 1.6;
	margin-bottom: 0.75rem;
}

	.project-image {
	width: 100%;
	max-width: 320px;
	height: auto;
	border-radius: 8px;
	display: block;
	margin-top: 0.5rem;
}
</style>