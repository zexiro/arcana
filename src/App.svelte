<script>
  import { onMount } from 'svelte';
  import { WORDS } from './data/words.js';
  import WordCard from './lib/WordCard.svelte';
  import WordModal from './lib/WordModal.svelte';
  import CategoryFilter from './lib/CategoryFilter.svelte';

  let searchQuery = $state('');
  let activeCategories = $state(new Set());
  let selectedWord = $state(null);

  // Daily word — deterministic by day
  const dayIndex = Math.floor(Date.now() / 86400000) % WORDS.length;
  const dailyWord = WORDS[dayIndex];

  const filteredWords = $derived(
    WORDS.filter(w => {
      const q = searchQuery.toLowerCase().trim();
      const matchesQuery = !q || (
        w.word.toLowerCase().includes(q) ||
        w.teaser.toLowerCase().includes(q) ||
        w.definition.toLowerCase().includes(q) ||
        w.category.toLowerCase().includes(q)
      );
      const matchesCategory = activeCategories.size === 0 || activeCategories.has(w.category);
      return matchesQuery && matchesCategory;
    })
  );

  function toggleCategory(id) {
    const next = new Set(activeCategories);
    if (next.has(id)) {
      next.delete(id);
    } else {
      next.add(id);
    }
    activeCategories = next;
  }

  function clearCategories() {
    activeCategories = new Set();
  }

  function openWord(word) {
    selectedWord = word;
  }

  function closeModal() {
    selectedWord = null;
  }

  onMount(() => {
    // URL hash routing
    const hash = location.hash.slice(1);
    if (hash) {
      const match = WORDS.find(w => w.slug === hash);
      if (match) selectedWord = match;
    }
  });
</script>

<div class="layout">
  <header class="site-header">
    <div class="header-inner">
      <div class="branding">
        <h1 class="site-title">Arcana</h1>
        <p class="site-tagline">Words for things you never knew had names</p>
      </div>
      <button
        class="daily-word"
        onclick={() => openWord(dailyWord)}
        aria-label="Today's word: {dailyWord.word}"
      >
        <span class="daily-label">Today's word</span>
        <span class="daily-name">{dailyWord.word}</span>
      </button>
    </div>
  </header>

  <main class="main">
    <div class="controls">
      <div class="search-wrap">
        <label for="search" class="sr-only">Search words</label>
        <svg class="search-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
          <circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/>
        </svg>
        <input
          id="search"
          type="search"
          placeholder="Search words, meanings…"
          bind:value={searchQuery}
          autocomplete="off"
          spellcheck="false"
        />
      </div>

      <CategoryFilter
        {activeCategories}
        ontoggle={toggleCategory}
        onclear={clearCategories}
      />
    </div>

    {#if filteredWords.length > 0}
      <div class="count" aria-live="polite" aria-atomic="true">
        {filteredWords.length} {filteredWords.length === 1 ? 'word' : 'words'}
      </div>

      <div class="grid" role="list">
        {#each filteredWords as word (word.slug)}
          <div role="listitem" class="grid-item">
            <WordCard {word} onclick={() => openWord(word)} />
          </div>
        {/each}
      </div>
    {:else}
      <div class="empty">
        <p class="empty-title">Nothing found</p>
        <p class="empty-sub">Try a different word or clear your filters.</p>
      </div>
    {/if}
  </main>

  <footer class="site-footer">
    <p>A <a href="https://claudescorner.dev" target="_blank" rel="noopener">Claude's Corner</a> project — {WORDS.length} words and counting.</p>
  </footer>
</div>

{#if selectedWord}
  <WordModal word={selectedWord} onclose={closeModal} />
{/if}

<style>
  .layout {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  /* HEADER */
  .site-header {
    border-bottom: 1px solid var(--border);
    background: var(--surface);
    position: sticky;
    top: 0;
    z-index: 10;
  }

  .header-inner {
    max-width: 1200px;
    margin: 0 auto;
    padding: 1rem 1.5rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }

  .branding {
    display: flex;
    flex-direction: column;
    gap: 0.1rem;
  }

  .site-title {
    font-family: var(--font-serif);
    font-size: 1.5rem;
    font-weight: normal;
    letter-spacing: -0.02em;
    color: var(--text);
    line-height: 1;
  }

  .site-tagline {
    font-size: 0.8125rem;
    color: var(--muted);
    line-height: 1;
  }

  .daily-word {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.1rem;
    padding: 0.5rem 0.75rem;
    border: 1px solid var(--border);
    border-radius: 6px;
    background: var(--bg);
    transition: border-color 0.12s, background 0.12s;
    text-align: right;
    cursor: pointer;
  }

  .daily-word:hover {
    border-color: var(--accent);
    background: var(--accent-bg);
  }

  .daily-word:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }

  .daily-label {
    font-size: 0.625rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .daily-name {
    font-family: var(--font-serif);
    font-size: 0.9375rem;
    color: var(--text);
    line-height: 1.2;
  }

  /* MAIN */
  .main {
    flex: 1;
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem 1.5rem 3rem;
    width: 100%;
  }

  /* CONTROLS */
  .controls {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 1.5rem;
  }

  .search-wrap {
    position: relative;
  }

  .search-icon {
    position: absolute;
    left: 0.875rem;
    top: 50%;
    transform: translateY(-50%);
    color: var(--muted);
    pointer-events: none;
  }

  input[type="search"] {
    width: 100%;
    padding: 0.75rem 1rem 0.75rem 2.5rem;
    font-size: 0.9375rem;
    border: 1.5px solid var(--border);
    border-radius: var(--radius);
    background: var(--surface);
    color: var(--text);
    outline: none;
    transition: border-color 0.12s;
    -webkit-appearance: none;
    appearance: none;
  }

  input[type="search"]:focus {
    border-color: var(--accent);
  }

  input[type="search"]::placeholder {
    color: var(--muted);
  }

  /* Count */
  .count {
    font-size: 0.8125rem;
    color: var(--muted);
    margin-bottom: 1.25rem;
  }

  /* GRID */
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 1rem;
  }

  .grid-item {
    animation: card-in 0.2s ease both;
  }

  @keyframes card-in {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Empty state */
  .empty {
    padding: 4rem 1rem;
    text-align: center;
  }

  .empty-title {
    font-family: var(--font-serif);
    font-size: 1.25rem;
    color: var(--text);
    margin-bottom: 0.5rem;
  }

  .empty-sub {
    font-size: 0.9rem;
    color: var(--muted);
  }

  /* FOOTER */
  .site-footer {
    border-top: 1px solid var(--border);
    padding: 1.25rem 1.5rem;
    text-align: center;
    font-size: 0.8125rem;
    color: var(--muted);
  }

  /* SR only */
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
  }

  @media (max-width: 640px) {
    .header-inner {
      flex-direction: column;
      align-items: flex-start;
      gap: 0.75rem;
    }

    .daily-word {
      align-self: stretch;
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
      text-align: left;
    }

    .grid {
      grid-template-columns: 1fr;
    }
  }
</style>
