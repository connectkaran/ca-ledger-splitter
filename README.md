# CA Ledger Splitter

Static GitHub Pages package for a browser-based CA PDF utility.

## Publish on GitHub Pages

1. Create or open a GitHub repository.
2. Upload `index.html` from this folder to the repository root.
3. In GitHub, open `Settings > Pages`.
4. Select `Deploy from a branch`, branch `main`, folder `/root`.
5. Save and wait for GitHub Pages to publish.

## What it does

- Splits a combined ledger PDF into party-wise PDFs.
- Detects ledger names from Tally-style `To`, `From`, and `Ledger` headings.
- Merges multiple selected PDFs into one file.
- Compresses PDFs by rebuilding pages at reduced DPI and JPEG quality, with an automatic smallest-output fallback.
- Downloads split/compressed multi-file output as ZIP files.

The app is fully static. PDF processing happens locally in the browser using CDN-hosted PDF.js, PDF-Lib and JSZip.
