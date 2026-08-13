# HH Goa 2026 — Builder ID Card

A single-page, client-side generator for the **HH Goa 2026** builder ID card. Upload a photo, add your name and stack, and get a ready-to-share badge in seconds — no login, no backend, no waiting.

🔗 **Live demo:** https://hh-goa-2026-puce.vercel.app/

## Features

- 📸 **Photo upload** — tap to browse or drag-and-drop (JPG, PNG, HEIC)
- ✍️ **Name & stack fields** — live-updates the card as you type
- 🎲 **Random builder title** — themed title generator (design, frontend, backend, AI/ML, founder, product, and more) with a reroll button
- 🖼️ **Live canvas preview** — 1080×1350 card rendered in real time
- ⬇️ **Download as PNG** — one click to save your card
- 🐦 **Share to X** — uses the Web Share API where supported, falls back to download + pre-filled tweet intent

## Tech Stack

- Plain HTML, CSS, and vanilla JavaScript — no build step, no dependencies
- `<canvas>` for card rendering
- Google Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)

## Getting Started

Just open `index.html` in a browser — that's it.

```bash
git clone https://github.com/HarshAwasth-i/id-card.git
cd id-card
open index.html   # or double-click the file
```

### Hosting on GitHub Pages

1. Go to **Settings → Pages** in this repo
2. Under **Source**, select the `main` branch and root folder
3. Save — GitHub will give you a live URL to share

## Project Structure

```
id-card/
└── index.html   # everything — markup, styles, and script in one file
```

## Credits

Built for **Hacker House Goa 2026**. `#FrameInGoa`
