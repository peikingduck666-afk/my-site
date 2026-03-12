<script lang="ts">
	import { onMount } from 'svelte';

	type OpenLibraryDoc = {
		key: string;
		title: string;
		author_name?: string[];
		first_publish_year?: number;
		cover_i?: number;
		subject?: string[];
		ratings_average?: number;
	};

	type SearchResponse = {
		numFound: number;
		docs: OpenLibraryDoc[];
	};

	type BookCard = {
		key: string;
		title: string;
		author: string;
		year: string;
		cover: string;
		description: string;
	};

	let search = '';
	let loading = false;
	let error = '';

	let favoriteBooks: BookCard[] = [];
	let searchResults: BookCard[] = [];

	const favoriteQueries = [
        'Surveiller et punir',
        'Les aventures de la dialectique',
        'Précis de décomposition',
		'Dialectic of Enlightenment',
		'Illuminationen Walter Benjamin',
		'Echange symbolique et la mort',
		'Gaming Alexander Galloway',
	];

	function getCoverUrl(coverId?: number) {
		return coverId
			? `https://covers.openlibrary.org/b/id/${coverId}-L.jpg`
			: 'https://placehold.co/320x480?text=No+Cover';
	}

	function toBookCard(doc: OpenLibraryDoc): BookCard {
		return {
			key: doc.key,
			title: doc.title || 'Untitled',
			author: doc.author_name?.join(', ') || 'Unknown author',
			year: doc.first_publish_year ? String(doc.first_publish_year) : 'Unknown year',
			cover: getCoverUrl(doc.cover_i),
			description:
				doc.subject?.slice(0, 4).join(' • ') ||
				'',		};
	}

	async function fetchOneFavorite(query: string): Promise<BookCard | null> {
		try {
			const res = await fetch(
				`https://openlibrary.org/search.json?q=${encodeURIComponent(query)}&limit=1`
			);
			if (!res.ok) return null;

			const data: SearchResponse = await res.json();
			const doc = data.docs?.[0];
			return doc ? toBookCard(doc) : null;
		} catch {
			return null;
		}
	}

	async function loadFavorites() {
		const results = await Promise.all(favoriteQueries.map((q) => fetchOneFavorite(q)));

		favoriteBooks = results.filter((book): book is BookCard => book !== null);
	}

	async function runSearch() {
		if (!search.trim()) {
			searchResults = [];
			error = '';
			return;
		}

		loading = true;
		error = '';

		try {
			const res = await fetch(
				`https://openlibrary.org/search.json?q=${encodeURIComponent(search)}&limit=12`
			);

			if (!res.ok) {
				throw new Error('Failed to fetch books.');
			}

			const data: SearchResponse = await res.json();
			searchResults = data.docs.map(toBookCard);

			if (searchResults.length === 0) {
				error = 'No books found. Try another title, author, or keyword.';
			}
		} catch (e) {
			error = 'Something went wrong while fetching from Open Library.';
			console.error(e);
		} finally {
			loading = false;
		}
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Enter') {
			runSearch();
		}
	}

	onMount(() => {
		loadFavorites();
	});
</script>

<svelte:head>
	<title>Books | My Website</title>
	<meta
		name="description"
		content="A favorite books and reading page powered by the Open Library API."
	/>
</svelte:head>

<div class="page">
	<section class="hero">
		<p class="eyebrow">Open Library API</p>
		<h1>My Favorite Books</h1>
		<p class="intro">
			the books I like! 
		</p>
	</section>

	<section class="section-block">
		<div class="section-heading">
			<h2>randomly displayed</h2>
			<p></p>
		</div>

		<div class="book-grid">
			{#each favoriteBooks as book (book.key)}
				<article class="book-card">
					<img src={book.cover} alt={book.title} />
					<div class="book-content">
						<h3>{book.title}</h3>
						<p class="meta">{book.author}</p>
						<p class="meta">{book.year}</p>
						<p class="description">{book.description}</p>
					</div>
				</article>
			{/each}
		</div>
	</section>

	<section class="section-block">
		<div class="section-heading">
			<h2>Search Results</h2>
			<p>Use the search box below to discover more books from Open Library.</p>
		</div>
	<section class="search-panel">
		<div class="search-box">
			<input
				type="text"
				bind:value={search}
				on:keydown={handleKeydown}
				placeholder="Search by title, author, or keyword..."
				aria-label="Search books"
			/>
			<button on:click={runSearch}>Search</button>
		</div>

		{#if loading}
			<p class="status">Loading books...</p>
		{/if}

		{#if error}
			<p class="status error">{error}</p>
		{/if}
	</section>

		{#if searchResults.length > 0}
			<div class="book-grid">
				{#each searchResults as book (book.key)}
					<article class="book-card">
						<img src={book.cover} alt={book.title} />
						<div class="book-content">
							<h3>{book.title}</h3>
							<p class="meta">{book.author}</p>
							<p class="meta">{book.year}</p>
							<p class="description">{book.description}</p>
						</div>
					</article>
				{/each}
			</div>
		{:else if search.trim() && !loading && !error}
			<p class="status">No results yet.</p>
		{/if}
	</section>
</div>

<style>
	:global(body) {
		margin: 0;
		font-family: Arial, Helvetica, sans-serif;
		background: #f6f2eb;
		color: #2f241f;
	}

	.page {
		max-width: 1100px;
		margin: 0 auto;
		padding: 2rem 1.2rem 4rem;
	}

	.hero {
		padding: 2rem 0 1rem;
	}

	.eyebrow {
		font-size: 0.85rem;
		text-transform: uppercase;
		letter-spacing: 0.08em;
		color: #8e6d57;
		margin-bottom: 0.5rem;
	}

	h1 {
		font-size: clamp(2.1rem, 4vw, 3.6rem);
		margin: 0 0 0.8rem;
		line-height: 1.1;
	}

	.intro {
		max-width: 720px;
		font-size: 1.05rem;
		line-height: 1.7;
		color: #5a4a42;
	}

	.search-panel {
		margin: 1.5rem 0 2.2rem;
		padding: 1.2rem;
		background: rgba(255, 255, 255, 0.65);
		border: 1px solid rgba(120, 90, 70, 0.15);
		border-radius: 18px;
		backdrop-filter: blur(8px);
	}

	.search-box {
		display: flex;
		gap: 0.8rem;
		flex-wrap: wrap;
	}

	input {
		flex: 1 1 320px;
		padding: 0.9rem 1rem;
		border-radius: 999px;
		border: 1px solid #ccb8aa;
		font-size: 1rem;
		background: #fffdfb;
	}

	button {
		padding: 0.9rem 1.2rem;
		border-radius: 999px;
		border: none;
		cursor: pointer;
		background: #7d5c49;
		color: white;
		font-size: 0.95rem;
	}

	button:hover {
		background: #684a3a;
	}

	.section-block {
		margin-top: 2.4rem;
	}

	.section-heading h2 {
		margin-bottom: 0.4rem;
		font-size: 1.7rem;
	}

	.section-heading p {
		margin-top: 0;
		color: #6b5a51;
	}

	.book-grid {
		margin-top: 1.2rem;
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
		gap: 1.2rem;
	}

	.book-card {
		background: rgba(255, 255, 255, 0.72);
		border: 1px solid rgba(120, 90, 70, 0.16);
		border-radius: 20px;
		overflow: hidden;
		display: flex;
		flex-direction: column;
		box-shadow: 0 8px 24px rgba(85, 58, 41, 0.08);
	}

	.book-card img {
		width: 100%;
		aspect-ratio: 2 / 3;
		object-fit: cover;
		background: #efe5db;
	}

	.book-content {
		padding: 1rem;
	}

	.book-content h3 {
		margin: 0 0 0.45rem;
		font-size: 1.1rem;
		line-height: 1.35;
	}

	.meta {
		margin: 0.15rem 0;
		color: #755f53;
		font-size: 0.95rem;
	}

	.description {
		margin-top: 0.8rem;
		line-height: 1.55;
		color: #51433c;
		font-size: 0.95rem;
	}
	.status {
		margin-top: 1rem;
		color: #6b5a51;
	}

	.status.error {
		color: #9b3d2f;
	}

	@media (max-width: 640px) {
		.page {
			padding: 1.2rem 0.9rem 3rem;
		}

		.search-box {
			flex-direction: column;
		}

		button {
			width: 100%;
		}
	}
</style>