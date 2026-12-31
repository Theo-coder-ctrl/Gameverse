# GAMEVERSE PWA files

Upload the contents of this folder to the **root of your existing GitHub Pages repository**.

Files:
- `index.html` — your current GAMEVERSE homepage with PWA metadata and service-worker registration
- `manifest.webmanifest` — app name, icon, theme and standalone display settings
- `sw.js` — basic app-shell caching for faster repeat visits and limited offline fallback
- `icons/` — install icons

## Publish
1. Extract this ZIP.
2. In your GitHub repository, replace the old `index.html` with this one.
3. Upload `manifest.webmanifest`, `sw.js`, and the entire `icons` folder beside `index.html`.
4. Commit the changes.
5. Open your GitHub Pages URL over HTTPS and refresh.

## Install
- Android/desktop Chrome or Edge: use the browser menu and choose **Install app** (or **Add to Home screen**).
- iPhone/iPad: open the site in Safari, tap Share, then **Add to Home Screen**.

This PWA does not turn the website into an app-store APK/IPA. Firebase authentication and chat still require an internet connection. The service worker caches the app shell and same-origin files only; it does not cache Firebase requests.
