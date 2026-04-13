# Changelog

All notable changes to this project will be documented in this file.

## [0.0.4.0] - 2026-04-13

### Changed

- Email modal now offers three side-by-side buttons — Gmail, Outlook, and Yahoo Mail — each opening the matching compose window with recipient, subject, and body pre-filled. The single "Ouvrir Gmail" button is replaced.
- Added an amber warning banner in the email modal reminding the user to attach the invoice PDF manually before sending.

## [0.0.3.0] - 2026-04-12

### Changed

- "Envoyer →", "Relancer →", and "Préparer l'email →" buttons now open an in-app modal instead of launching the system mail client. Chrome blocks `mailto:` links when no email client is configured, making the old buttons silently do nothing. The modal shows Destinataire, Objet, and Message with a "Copier" button for each field.
- `buildMailtoUrl` replaced by `buildEmailParts` which returns `{to, subject, body}` directly. No more URL encoding or mailto scheme.
- Removed duplicate `openReminder` function (the dead `window.location.href` version that was never called).

## [0.0.2.0] - 2026-04-12

### Fixed

- Email buttons now work reliably — replaced `window.location.href = 'mailto:...'` (blocked in modern browsers when called outside a user gesture) with a programmatic `<a>` click via `openMailto()`. Both "Ouvrir mon email" (success screen) and "Relancer" (invoice list) now open the user's mail client as expected.
- "Ouvrir mon email" button on the success screen changed from `<a href="#">` (which scrolled to the top of the page on click) to `<button onclick="openSuccessEmail()">` — no more page jump before the profile was set.
- Added "Envoyer →" button directly in the invoice list for pending invoices, so sending an initial invoice email no longer requires going through the success screen.
- Reminder button (`openReminder`) now uses the same `openMailto()` helper instead of the previous `window.location.href` approach.

## [0.0.1.0] - 2026-04-12

### Fixed

- PDF generation now works reliably — replaced html2pdf.js (which produced blank PDFs when used with Tailwind CDN) with native `window.print()`. The browser's built-in "Save as PDF" produces a proper invoice every time.
- Success message now correctly says "Boîte d'impression ouverte" instead of the misleading "PDF téléchargé", with clear instructions to choose "Enregistrer en PDF".
- Print session is now protected against double-clicks, iOS Safari (which never fires `afterprint`), and exceptions during template rendering — no more stuck print states or wrong-invoice printing.
- Page margins corrected from 0 to 10 mm so invoice content is not clipped by printer hardware margins.

