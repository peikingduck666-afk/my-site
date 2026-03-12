<script lang="ts">
	import './layout.css';
	import { resolve } from '$app/paths';
	import type { Pathname } from '$app/types';

	let { children } = $props();

	const navLinks: { href: Pathname; label: string }[] = [
		{ href: '/', label: 'Home' },
		{ href: '/about', label: 'My Life' },
		{ href: '/projects', label: 'Writings' },
		{ href: '/weather', label: 'Weather' },
		{ href: '/books', label: 'Books' }
	];
</script>

<a class="skip-link" href="#main-content">Skip to main content</a>

<header>
	<nav aria-label="Primary navigation">
		<div class="nav-inner">
			<a href={resolve('/')} class="site-title">Zelin Cui</a>

			<div class="nav-links">
				{#each navLinks as link (link.href)}
					<a href={resolve(link.href)}>{link.label}</a>
				{/each}
			</div>
		</div>
	</nav>
</header>

<main id="main-content">{@render children()}</main>

<footer>
	<p>© 2026 Zelin Cui · Built with SvelteKit · Book data from Open Library</p>
</footer>

<style>
	:global(html) {
		scroll-behavior: smooth;
	}

	:global(body) {
		margin: 0;
		font-family: Georgia, 'Times New Roman', serif;
		color: #1a1a1a;
		background-color: #fafafa;
		line-height: 1.6;
	}

	:global(*) {
		box-sizing: border-box;
	}

	:global(a) {
		color: #8b0000;
		text-decoration: none;
	}

	:global(a:hover) {
		text-decoration: underline;
	}

	:global(a:focus-visible),
	:global(button:focus-visible),
	:global(input:focus-visible),
	:global(select:focus-visible) {
		outline: 3px solid #c96c00;
		outline-offset: 2px;
	}

	.skip-link {
		position: absolute;
		left: 1rem;
		top: -3rem;
		background: white;
		color: #1a1a1a;
		padding: 0.6rem 0.9rem;
		border: 2px solid #8b0000;
		border-radius: 6px;
		z-index: 200;
	}

	.skip-link:focus {
		top: 1rem;
	}

	nav {
		background-color: #1a1a1a;
		padding: 0.75rem 1.5rem;
		position: sticky;
		top: 0;
		z-index: 100;
	}

	.nav-inner {
		max-width: 960px;
		margin: 0 auto;
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 1rem;
	}

	.site-title {
		color: white;
		font-size: 1.3rem;
		font-weight: bold;
		text-decoration: none;
	}

	.site-title:hover {
		color: #ddd;
		text-decoration: none;
	}

	.nav-links {
		display: flex;
		gap: 1.25rem;
		flex-wrap: wrap;
		justify-content: flex-end;
	}

	.nav-links a {
		color: #ccc;
		text-decoration: none;
		font-size: 0.95rem;
	}

	.nav-links a:hover {
		color: white;
		text-decoration: none;
	}

	main {
		max-width: 960px;
		margin: 2rem auto;
		padding: 0 1.5rem;
		min-height: 60vh;
	}

	footer {
		text-align: center;
		padding: 2rem 1rem;
		color: #888;
		font-size: 0.85rem;
		border-top: 1px solid #e0e0e0;
		margin-top: 3rem;
	}

	@media (max-width: 640px) {
		.nav-inner {
			align-items: flex-start;
			flex-direction: column;
		}

		.nav-links {
			gap: 0.9rem;
		}
	}
</style>