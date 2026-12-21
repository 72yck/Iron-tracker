IRON TRACKER PWA

Files:
- index.html: workout tracker
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icon-192.png / icon-512.png: app icons

IMPORTANT:
A PWA must be served from HTTPS (or localhost) to install and use its service worker.
Uploading these files to a static HTTPS host (for example, GitHub Pages or Netlify) is required.
Workout state is stored in this browser's localStorage on this device. It is not synced.
Use Safari on iPhone, open the HTTPS site, tap Share > Add to Home Screen.
For best results, keep the same Safari profile and do not clear website data.
This is a web app, not a native iOS Home Screen widget.
