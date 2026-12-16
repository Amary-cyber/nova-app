# NOVA PWA — prototype 0.1

NOVA is an installable web-app prototype designed for iPhone Safari.

## Features in this prototype
- Home dashboard and local file library using IndexedDB
- Import files from the iOS Files picker
- Local video/audio playback
- Direct HTTP(S) download attempt (subject to CORS and server rules)
- Open web addresses in Safari
- AES-GCM encrypted private vault (password-derived key)
- Offline app shell via service worker
- Light/dark appearance

## Install on iPhone
The files must first be hosted on an HTTPS website:
1. Upload the contents of this folder to a static hosting provider.
2. Open the HTTPS URL in Safari on iPhone.
3. Tap Share → Add to Home Screen → Add.

A local ZIP cannot be installed as an app directly on iPhone.

## Important limitations
This is a prototype, not a production App Store app.
PWA cannot become a full Safari replacement. Many websites block embedding or cross-origin fetches;
this prototype opens sites in Safari and can only fetch direct links whose servers allow CORS.
iOS background downloads and background audio are more limited than native iOS.
Files imported into the app are stored in browser-managed local storage and can be removed by iOS
if storage is cleared. Export important files elsewhere.
The vault encrypts files in browser storage, but large files may exceed browser storage/memory limits.
For production, implement streaming encryption, robust IndexedDB quota handling, backups and security review.
