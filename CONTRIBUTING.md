# Contributing & Updating Selah

This project uses a **zero-build, single-file** architecture (`index.html`) deployed automatically to **GitHub Pages** via **GitHub Actions**.

## Making Changes

1. Edit `index.html` (or update it via **GitHub.com** or **GitHub Desktop**).
2. Open `index.html` in your browser and run through the quick smoke checks:
   - Title, Series, Speaker, Date, and Passage auto-save on refresh.
   - Bottom toolbar stays flush in Mobile Preview (`390×812`).
   - Tapping `Aa` smoothly expands/collapses formatting icons.
   - Bible references link cleanly and fetch from `bible-api.com`.
   - OCR **Take Photo** and **Upload Slide** extract text without errors.
3. Commit and push to the `main` branch:
   ```bash
   git add index.html
   git commit -m "Describe your update"
   git push origin main
   ```

## Automated Deployment

Every push to `main` triggers `.github/workflows/deploy.yml`, which automatically deploys the latest `index.html` to GitHub Pages in ~30 seconds.
