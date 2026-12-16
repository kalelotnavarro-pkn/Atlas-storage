ATLAS STORAGE — PWA package

Files:
- index.html: app interface
- manifest.webmanifest: install metadata and icons
- service-worker.js: offline app-shell caching
- icons/: home-screen icons

IMPORTANT:
1. Upload the CONTENTS of this folder to a static web host that provides HTTPS.
2. Open the resulting HTTPS website in Chrome on Android.
3. In Chrome, open the three-dot menu and choose "Install app" or "Add to Home screen" (wording may vary).
4. Do not clear Chrome/site storage if you want to keep files stored in this browser origin.

Storage note:
The current prototype stores uploaded files in IndexedDB on this device and in this browser profile. It is not remote cloud storage, does not expand physical phone storage, and does not back up files to another device. Keep originals until you have verified a separate backup.
