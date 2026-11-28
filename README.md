# JECOM Jobs – installer app (installable PWA)

Static files. Host them on any HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages).
- `config.js` → `API_URL` = the Apps Script web app link (ends in /exec). Change it at handover.
- `sw.js` → bump `VERSION` whenever files change, so phones pick up the update.
- Back end: `doPost` in Code.gs (same installer functions as the web app, PIN/token protected).
Install: Android Chrome → "Install" button in the app (or menu → Install app).
iPhone Safari → Share → Add to Home Screen.
