# AGENTS.md — Weather Explorer

## Project Overview

A single-page, self-contained English teaching application for children aged 5–8. It covers 5 weather words across 4 interactive learning modules. There is no build step, no backend, and no package dependencies — only `index.html`, `netlify.toml`, and documentation files.

## Repository Layout

```
/
├── index.html          # Entire application — HTML, CSS, and JS in one file
├── netlify.toml        # Deployment config: root publish dir, security headers
├── README.md           # User-facing project description
└── AGENTS.md           # This file — architecture notes for AI agents
```

## Architecture

### Single-file design

All logic lives in `index.html`. This is intentional: the target environment is a teacher opening a URL on a classroom projector. No build artifacts, no JS frameworks, no CDN failures possible.

### Structure inside index.html

1. **`<style>` block** — all CSS, using CSS custom properties (`--var`) for the palette. Sections are clearly separated with `/* ══ heading ══ */` comments.
2. **HTML body** — four `<section class="section">` elements, one per learning part. Only the active section has class `active` (display: block); others are `display: none`.
3. **`<script>` block** — plain ES6 JS:
   - `WEATHER`, `QUIZ_SCENES`, `SENTENCES`, `CITIES` — static data arrays
   - Builder functions (`buildWordCards`, `buildSentences`, `buildCities`) — generate DOM from data
   - Quiz state: module-level vars `qIndex`, `qScore`, `wrongAttempt`
   - `speak(text, lang, rate, pitch, onEnd)` — wraps `SpeechSynthesisUtterance`
   - `speakSequence(steps)` — chains multiple speech calls with delays
   - `getBestVoice(lang)` — scans `speechSynthesis.getVoices()` for a female voice first

### Speech Synthesis

`getBestVoice` filters `speechSynthesis.getVoices()` by language prefix then searches voice names for female keywords (`samantha`, `victoria`, `karen`, etc.). Falls back to first matching voice, then no voice (browser default). A short `setTimeout(80ms)` before `speak()` is needed on mobile browsers where cancelling and immediately speaking causes silence.

### CSS Animation approach

Weather animations are purely CSS:
- **Rain** — `repeating-linear-gradient` animated via `background-position`
- **Snow** — absolutely-positioned `❄️` elements with `@keyframes flakeFall`
- **Wind** — `scaleX` + `translateX` on gradient divs + `rotate` on tree emoji
- **Sun** — infinite `rotate` on the emoji
- All animations use `transform`/`opacity` only (no layout-triggering properties)

### Quiz flow

`renderQuiz()` is called at init and after each answer. It reads `qIndex` to show the correct scene and question. `checkAnswer()` compares lowercased input to `QUIZ_SCENES[qIndex].w`. Correct answers increment `qScore` and advance `qIndex`; incorrect answers show a hint and reset the input. After 5 questions, `showResult()` renders the star rating screen.

## Conventions

- No comments in CSS/JS unless the WHY is non-obvious.
- Data arrays are the single source of truth — adding a new city means one object in `CITIES`, nothing else.
- All card/list rendering is done via builder functions at init; no innerHTML scattered across event handlers.
- `aria-label`, `role="button"`, `tabindex="0"`, and `onkeydown` are added to all interactive non-button elements for keyboard accessibility.

## Non-obvious Decisions

- **Fonts loaded from Google Fonts** — Fredoka One (display headings) + Nunito (body). Both are highly legible at large sizes; Fredoka One's rounded strokes match the playful child aesthetic without looking childish.
- **No framework** — React/Vue would add complexity and require a build step; a teacher just needs to open a URL.
- **`wrongAttempt` flag** — tracks whether the user got the answer wrong before getting it right, so `qScore` only counts first-attempt correct answers.
- **`setTimeout(80ms)` before speak** — works around a Chrome/Safari race condition where `cancel()` followed by immediate `speak()` drops the utterance.
