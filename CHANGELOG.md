# Changelog

All notable changes to this project will be documented in this file.

## [0.0.1.0] - 2026-04-12

### Fixed

- PDF generation now works reliably — replaced html2pdf.js (which produced blank PDFs when used with Tailwind CDN) with native `window.print()`. The browser's built-in "Save as PDF" produces a proper invoice every time.
- Success message now correctly says "Boîte d'impression ouverte" instead of the misleading "PDF téléchargé", with clear instructions to choose "Enregistrer en PDF".
- Print session is now protected against double-clicks, iOS Safari (which never fires `afterprint`), and exceptions during template rendering — no more stuck print states or wrong-invoice printing.
- Page margins corrected from 0 to 10 mm so invoice content is not clipped by printer hardware margins.

