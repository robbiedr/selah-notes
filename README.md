# Selah — Sermon Notes PWA

A lightweight, distraction-free, **zero-backend** Progressive Web App for taking, organizing, and reviewing sermon notes—built with a single HTML file and hosted for free on GitHub Pages.

## ✨ Features

- **Single-Page Notion-Style Editor:** Dedicated header fields (_Sermon Title, Series, Speaker, Date, Passage_) with a continuous writing canvas.
- **Mobile-First Collapsible Toolbar:** Keeps **`+ Verse`**, **`Scan`**, **`Link`**, and **`Aa`** on the main row, with expandable formatting (`H1`, `H2`, `H3`, `B`, `I`, Highlight, Bullet & Numbered lists).
- **Smart Bible Verse Linking:** Automatically detects references like `Romans 8:28` or `Psalm 23:1-3`, fetches the **World English Bible (WEB)** via `bible-api.com` (no API key required), caches verses offline, and includes a quick **Read in ESV.org ↗** link.
- **In-Browser Slide OCR:** Snap a photo or upload a sermon slide using **Tesseract.js (WebAssembly)** with automatic text cleanup and optional compressed slide image retention (`IndexedDB`).
- **Local-First Storage:** Auto-saves every keystroke to **IndexedDB (`SelahDB`)** so your notes persist offline with generous storage capacity.
- **Exports & Sharing (100% Client-Side):**
  - Print / Export as **PDF**
  - Save summary card as **PNG** (`html2canvas`)
  - Shareable read-only link (`#view=` via `lz-string`)
  - Local **JSON Backup** download
- **Dark & Light Mode** plus a built-in **`390×812` Mobile Preview** toggle.

## 🚀 Live App

Once deployed via GitHub Pages, your app will be available at:
`https://<YOUR-USERNAME>.github.io/selah-notes/`

### Install on Android

1. Open the live URL in **Chrome**.
2. Tap the **⋮** menu → **Add to Home screen / Install app**.

## 📁 Repository Structure

```text
selah-notes/
├── index.html                  # Main single-file PWA
├── README.md                   # Project documentation
├── CHANGELOG.md                # Release history
├── CONTRIBUTING.md             # Update & deployment workflow
└── .github/
    └── workflows/
        └── deploy.yml          # Automated GitHub Pages CI/CD
```

## 🛠️ Local Preview

Because Selah is a zero-build static site, you can simply open `index.html` in any modern browser. For camera/OCR testing on mobile, serve it over HTTPS (GitHub Pages handles this automatically).

## 📄 Bible Text Attribution

- Scripture quotations are fetched live from [bible-api.com](https://bible-api.com) using the **World English Bible (WEB)** (public domain).
- External ESV links direct to [www.esv.org](https://www.esv.org).

## 📜 License

Personal / non-commercial use. Feel free to fork and customize for your own church note-taking workflow.
