<script>
  import { CATEGORIES } from '../data/words.js';

  let { activeCategories, ontoggle, onclear } = $props();
</script>

<div class="filter-bar" role="group" aria-label="Filter by category">
  {#each CATEGORIES as cat}
    <button
      class="pill"
      class:active={activeCategories.has(cat.id)}
      aria-pressed={activeCategories.has(cat.id)}
      onclick={() => ontoggle(cat.id)}
    >
      {cat.label}
    </button>
  {/each}

  {#if activeCategories.size > 0}
    <button class="clear" onclick={onclear}>Clear filters</button>
  {/if}
</div>

<style>
  .filter-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
  }

  .pill {
    font-size: 0.8125rem;
    font-weight: 500;
    padding: 0.3em 0.85em;
    border-radius: 100px;
    border: 1.5px solid var(--border);
    color: var(--muted);
    background: var(--surface);
    transition: all 0.12s ease;
    white-space: nowrap;
  }

  .pill:hover {
    border-color: var(--accent);
    color: var(--accent);
    background: var(--accent-bg);
  }

  .pill.active {
    border-color: var(--accent);
    color: var(--accent);
    background: var(--accent-bg);
    font-weight: 600;
  }

  .pill:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }

  .clear {
    font-size: 0.75rem;
    color: var(--muted);
    text-decoration: underline;
    padding: 0.2em 0.4em;
    margin-left: 0.25rem;
  }

  .clear:hover {
    color: var(--text);
  }

  .clear:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }
</style>
