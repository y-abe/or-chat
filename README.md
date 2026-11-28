# OpenRouter Chat

A single-page chat that calls the OpenRouter API directly from the browser.

- Nothing is stored: no localStorage, no cookies, no server. The API key and the conversation live only in the page's memory and vanish on reload.
- The model list is rebuilt on every load from OpenRouter's public catalog. Favorites are family slots (Auto, Anthropic, OpenAI, Google main lines) that resolve to the newest matching model.
- Minimal Markdown rendering, KaTeX for math, per-reply token/cost line, dark mode, PWA.

## Use

Open the page, paste your OpenRouter API key, pick a model, and type.

## Files

- `index.html` — the whole app
- `manifest.json`, `sw.js`, `icon-*.png` — PWA support
