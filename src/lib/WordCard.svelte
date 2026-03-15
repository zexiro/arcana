<script>
  const { word, onclick } = $props();

  const categoryLabels = {
    body: 'Body',
    objects: 'Objects',
    nature: 'Nature',
    feelings: 'Feelings',
    language: 'Language',
    food: 'Food & Drink',
    architecture: 'Architecture',
    misc: 'Misc',
  };
</script>

<button
  class="card"
  onclick={onclick}
  aria-label="View definition of {word.word}"
>
  <span class="tag">{categoryLabels[word.category]}</span>
  <h2 class="word">{word.word}</h2>
  <p class="pronunciation">{word.pronunciation}</p>
  <p class="teaser">{word.teaser}</p>
</button>

<style>
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 1.25rem 1.25rem 1.5rem;
    text-align: left;
    cursor: pointer;
    transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
    box-shadow: var(--shadow);
    position: relative;
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .card:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow-hover);
    border-color: #CFC9C1;
  }

  .card:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }

  .tag {
    font-size: 0.6875rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--accent);
    background: var(--accent-bg);
    padding: 0.2em 0.6em;
    border-radius: 4px;
    align-self: flex-start;
    margin-bottom: 0.5rem;
  }

  .word {
    font-family: var(--font-serif);
    font-size: 1.375rem;
    font-weight: normal;
    color: var(--text);
    line-height: 1.2;
    letter-spacing: -0.01em;
  }

  .pronunciation {
    font-family: var(--font-mono);
    font-size: 0.75rem;
    color: var(--muted);
    margin-top: 0.1rem;
  }

  .teaser {
    font-size: 0.875rem;
    color: var(--muted);
    line-height: 1.5;
    margin-top: 0.5rem;
  }
</style>
