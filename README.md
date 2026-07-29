# Codex Concordance

**🔮 Live App: https://dfislayer.github.io/codex-concordance/**

> Offline-first PWA encyclopedia of esoteric traditions, rituals, entities & correspondences. Search by intent, filter by status, explore cross-linked practices.

[![PWA Ready](https://img.shields.io/badge/PWA-Ready-%23A67C3D?style=flat-square)](https://dfislayer.github.io/codex-concordance/)
[![Offline](https://img.shields.io/badge/Works-Offline-%236E8B5C?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-%23B8AD93?style=flat-square)](#)

---

### ✨ What It Is

Codex Concordance is an esoteric reference library that brings together:

- **Rituals & Methods** — Practices grouped by tradition with timing, source, and status
- **Correspondences A-Z** — Herbs, stones, colors, tools, symbols, animals, tarot
- **Traditions Index** — Open / Closed / Contested status with context notes
- **Entities Index** — Divinities, spirits, prophets & mythological figures
- **Cross-References** — Every ritual links to its correspondences and vice versa

All data is 100% client-side. No tracking, no backend, fully private.

### 📲 Install as an App (PWA)

This is a Progressive Web App — it installs like a native app and works offline.

**Android / Desktop Chrome:**
1. Open the live URL
2. Menu (⋮) → **Install app** / **Add to Home screen**

**iPhone:**
1. Open in Safari
2. Share button → **Add to Home Screen**

Once installed, the app caches everything on first load — including Wikipedia reference images.

### 🔍 Features

- **Intent Search** — Type "protection" or "sleep" to find matching goals/rituals
- **Visual Plates** — Botanical, mineral, wildlife, tarot, rune, chakra, zodiac & planetary reference images pulled from Wikipedia/Wikimedia Commons with graceful fallbacks
- **Status System** — Clear labeling for open practices vs. closed/restricted content that is flagged, not detailed
- **Offline First** — Service worker caches app shell + images. Works after first visit with no connection
- **Responsive & Themed** — Parchment/gold dark library aesthetic, mobile-optimized

### 🛠 Tech Stack

- Single-file vanilla HTML/CSS/JS (no build step)
- Service Worker (`sw.js`) + Web Manifest (`manifest.json`) for PWA installability
- Wikipedia & Wikimedia Commons JSONP API for reference images (CORS-safe for file:// and GitHub Pages)
- Hand-drawn SVG runes & chakra symbols (no external image dependencies)

### 📁 Project Structure

```
/
├── index.html      # Entire app + data (ENTITIES, TRADITIONS, CORR)
├── manifest.json   # PWA manifest
├── sw.js           # Offline cache + fetch handler
├── icon-192.png    # App icon 192x192
├── icon-512.png    # App icon 512x512
└── README.md
```

### 🚀 Deploy Your Own

1. Fork this repo
2. Settings → Pages → Source: **Deploy from a branch** → Branch: **main / (root)**
3. Your URL will be `https://YOURUSERNAME.github.io/codex-concordance/`

No build, no npm, no env vars.

### 🖼️ Image Credits

Reference images are fetched live from Wikipedia / Wikimedia Commons and remain under their original licenses. The app only hotlinks thumbnails via `Special:FilePath` and links back to the source page.

### 🤝 Contributing

Found a mismatched image (like Chimera showing a rose) or a cropping issue? Open an issue or PR. Manual overrides live in `MANUAL_IMAGE_OVERRIDES` in `index.html`.

### 📜 License

MIT — Use freely, respect closed traditions.

---

**Live URL again:** **https://dfislayer.github.io/codex-concordance/**
