<script>
  import { onMount } from 'svelte';

  const { word, onclose } = $props();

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

  let copied = $state(false);
  let dialogEl;

  function handleKeydown(e) {
    if (e.key === 'Escape') onclose();
  }

  function handleBackdropClick(e) {
    if (e.target === e.currentTarget) onclose();
  }

  async function share() {
    const url = `${location.origin}${location.pathname}#${word.slug}`;
    try {
      await navigator.clipboard.writeText(url);
      copied = true;
      setTimeout(() => copied = false, 2000);
    } catch {
      // fallback: select the text
    }
  }

  onMount(() => {
    // Update URL hash
    history.replaceState(null, '', `#${word.slug}`);

    // Trap focus
    dialogEl?.focus();

    return () => {
      history.replaceState(null, '', location.pathname);
    };
  });
</script>

<svelte:window onkeydown={handleKeydown} />

<!-- svelte-ignore a11y_click_events_have_key_events -->
<div
  class="backdrop"
  role="presentation"
  onclick={handleBackdropClick}
>
  <div
    class="modal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modal-word"
    bind:this={dialogEl}
    tabindex="-1"
  >
    <button class="close" onclick={onclose} aria-label="Close">×</button>

    <div class="header">
      <span class="tag">{categoryLabels[word.category]}</span>
      <h1 id="modal-word" class="word">{word.word}</h1>
      <p class="pronunciation">{word.pronunciation}</p>
    </div>

    <div class="body">
      <section>
        <h3 class="section-label">Definition</h3>
        <p class="text">{word.definition}</p>
      </section>

      <section>
        <h3 class="section-label">Etymology</h3>
        <p class="text">{word.etymology}</p>
      </section>

      <section>
        <h3 class="section-label">In use</h3>
        <blockquote class="example">"{word.example}"</blockquote>
      </section>

      {#if word.didYouKnow}
        <section class="did-you-know">
          <h3 class="section-label">Did you know</h3>
          <p class="text">{word.didYouKnow}</p>
        </section>
      {/if}
    </div>

    <div class="footer">
      <button class="share-btn" onclick={share}>
        {#if copied}
          ✓ Link copied
        {:else}
          Share this word
        {/if}
      </button>
    </div>
  </div>
</div>

<style>
  .backdrop {
    position: fixed;
    inset: 0;
    background: rgba(26, 23, 20, 0.45);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 1rem;
    backdrop-filter: blur(2px);
    animation: fade-in 0.15s ease;
  }

  @keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .modal {
    background: var(--surface);
    border-radius: 12px;
    width: 100%;
    max-width: 560px;
    max-height: 90vh;
    overflow-y: auto;
    box-shadow: 0 20px 60px rgba(26, 23, 20, 0.25), 0 4px 16px rgba(26, 23, 20, 0.1);
    position: relative;
    animation: slide-up 0.2s ease;
    outline: none;
  }

  @keyframes slide-up {
    from { transform: translateY(12px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
  }

  .close {
    position: absolute;
    top: 1rem;
    right: 1rem;
    width: 2rem;
    height: 2rem;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.25rem;
    color: var(--muted);
    border-radius: 4px;
    transition: color 0.1s, background 0.1s;
    line-height: 1;
  }

  .close:hover {
    color: var(--text);
    background: var(--bg);
  }

  .close:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }

  .header {
    padding: 2rem 2rem 1.25rem;
    border-bottom: 1px solid var(--border);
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
    display: inline-block;
    margin-bottom: 0.75rem;
  }

  .word {
    font-family: var(--font-serif);
    font-size: 2rem;
    font-weight: normal;
    color: var(--text);
    line-height: 1.15;
    letter-spacing: -0.02em;
  }

  .pronunciation {
    font-family: var(--font-mono);
    font-size: 0.8125rem;
    color: var(--muted);
    margin-top: 0.35rem;
  }

  .body {
    padding: 1.5rem 2rem;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .section-label {
    font-size: 0.6875rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 0.5rem;
  }

  .text {
    font-size: 0.9375rem;
    line-height: 1.7;
    color: var(--text);
  }

  .example {
    font-family: var(--font-serif);
    font-size: 0.9375rem;
    font-style: italic;
    line-height: 1.7;
    color: var(--muted);
    padding-left: 1rem;
    border-left: 2px solid var(--border);
  }

  .did-you-know {
    background: var(--bg);
    padding: 1rem 1.25rem;
    border-radius: 6px;
  }

  .footer {
    padding: 1rem 2rem 1.5rem;
    border-top: 1px solid var(--border);
  }

  .share-btn {
    font-size: 0.8125rem;
    font-weight: 600;
    color: var(--accent);
    padding: 0.5rem 1rem;
    border: 1.5px solid var(--accent);
    border-radius: 6px;
    transition: background 0.1s, color 0.1s;
    cursor: pointer;
  }

  .share-btn:hover {
    background: var(--accent);
    color: white;
  }

  .share-btn:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }

  @media (max-width: 600px) {
    .backdrop {
      align-items: flex-end;
      padding: 0;
    }

    .modal {
      max-height: 92vh;
      border-radius: 16px 16px 0 0;
      animation: slide-up-mobile 0.25s ease;
    }

    @keyframes slide-up-mobile {
      from { transform: translateY(100%); }
      to { transform: translateY(0); }
    }

    .header {
      padding: 1.5rem 1.25rem 1rem;
    }

    .body {
      padding: 1.25rem 1.25rem;
    }

    .footer {
      padding: 0.75rem 1.25rem 1.25rem;
    }
  }
</style>
