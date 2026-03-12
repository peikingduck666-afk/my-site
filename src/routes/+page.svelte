<script lang="ts">
	import { resolve } from '$app/paths';
	import type { Pathname } from '$app/types';

	let greeting = $state('');
	let showBio = $state(false);

	const name = 'Zelin Cui';
	const tagline = 'Welome to an always past...';

	const quickLinks: { href: Pathname; title: string; description: string }[] = [
		{
			href: '/about',
			title: 'My life in general',
			description: 'Cats, cooking, and the world around me.'
		},
		{
			href: '/projects',
			title: 'Writings / Translations',
			description: 'Prose, notes, and translations, mostly in Chinese.'
		},
		{
			href: '/weather',
			title: 'Weather of where I lived',
			description: 'A small weather page for the cities I lived...could you imagine rain or sunshine somewhere else?'
		},
		{
			href: '/books',
			title: 'Favorite books',
			description: 'An Open Library page for the books I like!'
		}
	];

	function toggleBio() {
		showBio = !showBio;
	}
</script>

<svelte:head>
	<title>Zelin Cui</title>
	<meta
		name="description"
		content="A personal website about daily life, thoughts, weather, and books."
	/>
</svelte:head>

<section class="hero" aria-labelledby="home-title">
	<p class="eyebrow">Personal website</p>
	<h1 id="home-title">{greeting}</h1>
	<p class="name">{name}</p>
	<p class="tagline">{tagline}</p>

	<div class="hero-actions">
		<button onclick={toggleBio} aria-expanded={showBio} aria-controls="bio-panel">
			{showBio ? 'Hide Bio' : 'Bio'}
		</button>
	</div>
</section>

{#if showBio}
	<section class="bio-section" id="bio-panel">
		<h2>26 / Chinese / two cats / Henan / Oregon / Chicago</h2>
		<p>
			I'm a student at the University of Chicago pursuing a master's degree in Digital Studies.
			Before that, I studied Sociology and Comparative Literature at the University of Oregon.
			My recent interests include LLMs, urban studies, literature. I post my daily life and writings/tanslations here. Hope you enjoy. 
		</p>
	</section>
{/if}

<section class="quick-links" aria-labelledby="explore-title">
	<h2 id="explore-title">Explore</h2>
	<div class="card-row">
		{#each quickLinks as link (link.href)}
			<a href={resolve(link.href)} class="card" data-sveltekit-preload-data="hover">
				<h3>{link.title}</h3>
				<p>{link.description}</p>
			</a>
		{/each}
	</div>
</section>

<style>
	.hero {
		margin-bottom: 2.5rem;
	}

	.eyebrow {
		margin: 0 0 0.4rem;
		font-size: 0.85rem;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: #8b0000;
	}

	.hero h1 {
		margin-bottom: 0.5rem;
		font-size: clamp(2rem, 4.8vw, 3.4rem);
		line-height: 1.1;
	}

	.name {
		font-size: 1.9rem;
		font-weight: 700;
		margin: 0 0 0.5rem 0;
	}

	.tagline {
		margin: 0 0 1.5rem 0;
		color: #444;
		max-width: 44rem;
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.9rem;
		align-items: center;
	}

	button {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.75rem 1.25rem;
		border-radius: 8px;
		font-size: 1rem;
	}

	button {
		border: none;
		background: #8b0000;
		color: white;
		cursor: pointer;
	}

	button:hover {
		opacity: 0.92;
	}

	.bio-section {
		margin: 2rem 0 2.5rem;
		padding: 1.25rem 1.5rem;
		background: #f7f7f7;
		border-radius: 12px;
	}

	
	.quick-links h2 {
		margin-bottom: 1rem;
	}

	.card-row {
		display: grid;
		gap: 1.25rem;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
		margin-top: 1rem;
	}

	.card {
		display: block;
		padding: 1.25rem;
		background: white;
		border: 1px solid #ddd;
		border-radius: 12px;
		text-decoration: none;
		color: inherit;
		transition: transform 0.15s ease, box-shadow 0.15s ease;
	}

	.card:hover {
		transform: translateY(-2px);
		box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
	}

	.card h3 {
		margin: 0 0 0.5rem 0;
		color: #8b0000;
	}

	.card p {
		margin: 0;
		line-height: 1.5;
		color: #444;
	}
</style>