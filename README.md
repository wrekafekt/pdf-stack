# PDF Stack Web

A static, client-side PDF reader, merger and print helper. PDF data stays in browser memory and is never uploaded. The app uses locally hosted PDF.js and PDF-lib, with no analytics or external JavaScript requests. The print button opens a merged PDF in the browser's native viewer; use the viewer's Print control for the complete batch. Desktop source prototype and samples are included.

## Local development

Use any static HTTP server from this directory, such as `python -m http.server 8000`, then visit `http://localhost:8000`. The service worker caches only public assets to support use offline after first load. Local PDFs are not written to Cache Storage. Clear the queue or close the tab to release them.

## GitHub Pages

Create a repository, commit the files in this folder, then enable Settings > Pages > Deploy from a branch > main > / (root). Do not add node_modules or any credentials. No backend or API keys are required. Host assets with standard MIME types (including JavaScript modules and WebAssembly). GitHub Pages provides these.

## Limitations

Password-protected PDFs, advanced XFA forms, original digital signature validity, bookmarks, OCR and annotation editing are outside this prototype's scope. The merge copies pages, and printing depends on the installed browser PDF viewer and printer. The desktop app package is a source edition and requires Python 3.12.

## Third-party code

PDF.js 5.6.205 (Apache 2.0) and pdf-lib 1.17.1 (MIT) are vendored from their npm packages. See `vendor/` for licenses and the asset directories for applicable notices. Additional bundled library notices are provided in `vendor/NOTICES.md`.

## Verification

Tested with headless Chromium: loading sample and local PDFs, page rendering, reordering, merged six-page download, print-viewer handoff, clearing, 390-pixel mobile layout, and offline reload plus merging after cache preparation. The output was checked for document text/page order. The test observed no external requests. Actual physical printer output and other browser engines were not tested.
