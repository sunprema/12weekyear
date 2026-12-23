# 12 Week Year

A standalone, offline planner built on the idea of treating 12 weeks as a year: a few goals, weekly tactics, and an execution score every week. All data stays in the browser on your device.

Live app: https://sunprema.github.io/12weekyear/

## Install on Android

1. Open the live app in Chrome on your phone.
2. Open the Chrome menu and choose "Add to Home screen", then "Install".

The app then opens full screen from your home screen and works offline.

## Files

- `index.html`: the whole app (markup, styles, script)
- `manifest.webmanifest`: makes it installable
- `sw.js`: offline support
- `icon-192.png`, `icon-512.png`: app icons

## Good to know

- Data is tied to this address and browser. Clearing Chrome's site data erases it, so use Cycle > Backup and restore to save a copy.
- After changing any file, bump `CACHE` in `sw.js` (for example to `12wy-v2`).
