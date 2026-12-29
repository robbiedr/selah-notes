# Changelog

All notable changes to **Selah — Sermon Notes** are documented here.

## [1.0.0] — Initial Public Release

### Added

- **Single-Page Sermon Editor:** Header layout (_Sermon Title_ → _Series_ → _Speaker / Date / Passage_) with continuous auto-saving editor backed by **IndexedDB (`SelahDB`)**.
- **Mobile-First Bottom Toolbar:** Primary row with **`+ Verse`**, **`Scan`**, **`Link`**, and **`Aa`** toggle; collapsible formatting row with `H1`, `H2`, `H3`, `B`, `I`, Highlight, and SVG Bullet/Numbered list icons.
- **Bible Lookup (`bible-api.com` WEB):** Live Scripture fetching with zero API key, automatic `localStorage` offline caching, and direct **ESV.org ↗** links.
- **In-Browser Slide OCR (`Tesseract.js`):** Separate **Take Photo** (rear camera) and **Upload Slide** (gallery) buttons, automatic line-break cleanup, and canvas JPEG compression (`maxWidth: 1280px`, `0.72` quality) for retained slides.
- **Settings Panel:** Sliding toggle switch for **Retain Slide Images** and cache counter with **Clear cache** control.
- **My Sermons Drawer:** Create, switch, search, and delete notes locally.
- **Exports & Sharing:** Print/PDF, PNG summary card (`html2canvas`), compressed `#view=` read-only link (`lz-string`), and JSON backup download.
- **Edge-Case Fixes:** Added `onmousedown="event.preventDefault()"` on toolbar buttons to preserve mobile selection, `escapeHtml()` in the drawer/callouts/OCR blocks, and true read-only mode for `#view=` links.
