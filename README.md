# My Car Hub (installable app)

A personal car-ownership hub for a new driver in Egypt. It is a web app that installs on your phone with its own icon (your Range Rover Velar photo). No build step: just static files.

## Files

- `index.html` is the whole app
- `manifest.webmanifest` and `sw.js` make it installable and let it open offline after the first visit
- `icon-1024.png`, `icon-512.png`, `icon-192.png`, `maskable-512.png`, `apple-touch-icon.png` and `favicon-32.png` are the app icons
- `.nojekyll` tells GitHub Pages to publish the files as they are

## Publish on GitHub Pages (required for installing)

An app like this can only be installed from a secure web address (https). It will not install from a zip, a downloaded file or by opening `index.html` from your phone's files.

1. Create a repository and upload everything in this folder.
2. Settings → Pages → Deploy from a branch → `main` and `/ (root)` → Save.
3. Wait a minute, then open `https://<your-username>.github.io/<repo-name>/` on your phone.

## Install on your phone

- **Android (Chrome):** menu (⋮) → Install app (or Add to Home screen).
- **iPhone (Safari):** Share button → Add to Home Screen. It must be Safari.

## Good to know

- Your ticks, notes, photos and saved PDFs are stored in your own browser on that device. They do not sync between devices.
- Fonts and the PDF reader load from the internet when needed.
