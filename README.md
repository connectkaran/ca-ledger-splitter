# CA Ledger Splitter

Static GitHub Pages package for the S Mittal & Co. ledger confirmation splitter.

## Publish on GitHub Pages

1. Create or open a GitHub repository.
2. Upload `index.html` from this folder to the repository root.
3. In GitHub, open `Settings > Pages`.
4. Select `Deploy from a branch`, branch `main`, folder `/root`.
5. Save and wait for GitHub Pages to publish.

## What it does

- Reads a combined ledger PDF in the browser.
- Detects each ledger name between `To :` and `From :`.
- Treats every new `To :` page as a new ledger.
- Attaches following pages to the previous ledger when no new party marker is found.
- Downloads a ZIP containing one PDF per party.

The app is fully static. PDF processing happens locally in the browser using CDN-hosted PDF.js, PDF-Lib and JSZip.
