MOVE PILOT V7 PHONE APP (PWA)

This folder is ready to host as a Progressive Web App.

Files:
- index.html: Move Pilot V7 app
- manifest.webmanifest: phone app metadata
- service-worker.js: install/offline shell support
- icon-192.png / icon-512.png: app icons

IMPORTANT
PWA installation requires the files to be hosted over HTTPS. Opening index.html directly from a local file will run the app, but iPhone/Android installation features and service worker will not work correctly until it is online.

After hosting:
iPhone: open the URL in Safari > Share > Add to Home Screen.
Android: open the URL in Chrome > Install app / Add to Home Screen.

Use the same Supabase Project URL, publishable key, and existing Move Pilot logins.
