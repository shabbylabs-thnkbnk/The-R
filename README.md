# The R — installable web app (PWA)

A self-contained offline web app. No build step, no dependencies.

## Put it online (GitHub Pages)
1. Create a new GitHub repo and upload every file in this folder (keep them together, same level).
2. Repo **Settings -> Pages -> Build and deployment -> Deploy from a branch**, pick `main` / `/root`, Save.
3. Open the Pages URL it gives you (https). On iPhone use **Share -> Add to Home Screen**; on Android/desktop Chrome use the **Install** icon in the address bar.

## Files
- `index.html` - the app
- `manifest.webmanifest` - install metadata
- `sw.js` - service worker (offline cache `the-r-v1`)
- `icon-*.png`, `apple-touch-icon.png` - app icons

Must be served over **https** (GitHub Pages is) for install + offline to work.
Updating: change `index.html`, then bump the cache name in `sw.js` so devices pull the new version.
