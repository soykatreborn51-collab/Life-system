# LIFE SYSTEM — first prototype

## What's included
- Solo Leveling-inspired dark blue interface
- Daily quests and categories
- XP and levels
- Japanese vocabulary log
- Academic chapter tracker with CQ / MCQ / Basic
- Reward wallet (manual taka balance)
- Local data storage and JSON backup
- Basic offline caching support

## Android testing
This is a web app prototype. For the installable PWA experience, it needs to be served from a secure HTTPS website (or localhost). Opening index.html directly from a file manager may allow basic testing, but service-worker/offline installation will not work reliably from a file URL.

To make it installable:
1. Upload the files to a static HTTPS host (for example GitHub Pages or Netlify).
2. Open the HTTPS URL in Chrome on Android.
3. Use Chrome menu → Install app / Add to Home screen.

The app stores data locally in the browser on the device. Export backups regularly. Do not clear browser data unless backed up.

This is an early prototype, not a finished release. Sound, richer animations, prayer schedule, flexible recurring progression, edit/delete controls, and better history are planned for later iterations.
