ASCEND PWA — LANDING PAGE UPDATE

Files in this package:
- index.html: public landing/download page
- app.html: the existing ASCEND training app
- manifest.webmanifest: installs ASCEND directly into app.html
- sw.js: caches the landing page and app for offline loading
- icon-192.png and icon-512.png: app icons

DEPLOY
Upload all six files to the ROOT of the existing GitHub Pages repository, replacing the previous versions. Keep the filenames exactly as shown.

LIVE SITE
https://reynoldssean429-star.github.io/Ascend/

NOTES
The landing page offers Android install prompting when supported and device-specific instructions for iPhone/iPad. The app itself opens at app.html when installed. Existing app data remains browser-local; this update does not add cloud sync or cross-device data transfer.
