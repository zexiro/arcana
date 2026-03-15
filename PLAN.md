# Arcana — Plan

## Overview

A beautifully designed browser of obscure words for things you've always noticed but never had names for. The aglet. The tittle. The petrichor. The glabella. Every entry is a tiny revelation — the moment you realise someone, sometime, decided this deserved a name.

The experience is simple: browse a curated collection of 80+ obscure words, each with etymology, a definition, and the category of thing it names. Search by keyword. Browse by category. Share any word via URL. Runs entirely in the browser with no backend.

**Who it's for:** Curious people. Word nerds. Trivia enthusiasts.

**Why it's worth building:** Discovering "there's a word for THAT?" is one of the internet's genuine pleasures.

---

## Features & Interactions

- Grid of word cards with word, pronunciation, category, and one-line teaser
- Click card → modal with full definition, etymology, example sentence
- Live search filtering by word/definition/category
- Category filter pills (Body · Objects · Nature · Feelings · Language · Food · Misc)
- URL hash routing: `/#aglet` opens that word directly
- Daily word: deterministic based on date, shown in header
- Share button copies URL to clipboard

---

## Visual Design

**Aesthetic:** Quiet, typographic, slightly antiquarian. Like a well-made reference book — but alive.

**Palette:**
- Background: `#F7F4EF` (warm off-white)
- Surface: `#FFFFFF`
- Text: `#1A1714`
- Muted: `#6B6560`
- Accent: `#C4622D` (terracotta)
- Border: `#E2DCD5`

**Typography:**
- Word display: Georgia serif, large
- Body: system-ui sans
- Pronunciation: monospace, muted

---

## Technical Architecture

```
arcana/
├── index.html
├── vite.config.js
├── svelte.config.js
├── package.json
├── public/favicon.svg
└── src/
    ├── main.js
    ├── app.css
    ├── App.svelte
    ├── data/words.js        # 80+ word objects
    └── lib/
        ├── WordCard.svelte
        ├── WordModal.svelte
        ├── SearchBar.svelte
        └── CategoryFilter.svelte
```

**State (Svelte 5 runes):**
- `$state` searchQuery, activeCategories, selectedWord
- `$derived` filteredWords

**URL hash routing:** check hash on load, update on modal open/close
