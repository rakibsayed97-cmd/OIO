# OIO Workspace (Installable PWA)

## Files Included
- `index.html` — Main app with Assigned ID login (`OIOA01`, `OIOA02`, `OIOB00`–`OIOB09`), schedule, reminders, attendance voting, and project spotlight.
- `manifest.json` — App metadata and icon definitions for home screen installation.
- `service-worker.js` — Offline/fast-load caching.
- `icons/icon-192.png` & `icons/icon-512.png` — App icons.

## How to Deploy & Install
1. Unzip this folder (`oio_pwa_app.zip`).
2. Upload the unzipped folder to **Netlify Drop** (`https://app.netlify.com/drop`) or push its contents to a **GitHub Pages** repository.
3. Open the generated `https://` link on your phone or computer:
   - **Android / Desktop Chrome:** Tap **Install App** (or Browser Menu → **Install app**).
   - **iPhone / iPad Safari:** Tap **Share** → **Add to Home Screen**.
