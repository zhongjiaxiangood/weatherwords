# Weather Explorer

An interactive English weather vocabulary teaching site for early primary school children (ages 5–8). Designed for classroom use, no installation required — works in any modern browser.

## What It Does

Weather Explorer guides children through four progressive learning stages:

| Part | Focus | Interaction |
|------|-------|-------------|
| Part 1 · 单词学习 | Learn 5 weather words | Click a card → hear English word → Chinese name → example sentence |
| Part 2 · 情景应用 | Match weather to scene pictures | Observe an animated scene → type the correct English word |
| Part 3 · 句型练习 | Practice "It's ___ today." sentences | Click a card → hear the sentence → reveal Chinese translation |
| Part 4 · 天气小主播 | Role-play as a global weather broadcaster | Click a city → hear the full forecast sentence |

**Vocabulary covered:** sunny, cloudy, rainy, snowy, windy

## Key Technologies

- **Pure HTML / CSS / JavaScript** — zero dependencies, zero build step
- **Web Speech API** — browser-native text-to-speech; automatically selects the best English/Chinese female voice
- **CSS animations** — animated weather scenes (falling rain, drifting snow, bending trees, rotating sun)
- **Netlify static hosting** — served directly from the repository root

## Running Locally

Open `index.html` in any modern browser:

```bash
# Option A: direct file open
open index.html

# Option B: local HTTP server (recommended for speech API on some browsers)
npx serve .
# then visit http://localhost:3000
```

> **Note:** Speech synthesis requires a browser that supports the Web Speech API (Chrome, Edge, Safari, Firefox 98+). For best voice quality, use Chrome on desktop.
