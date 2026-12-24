# Lift Log

A mobile-first workout tracker for a 4-day Upper/Lower lifting split plus conditioning work. It ships as a single self-contained `index.html` built with React, with no backend. Open the file (or visit the hosted page) and it just works.

**Live app:** https://michaelangelo-kodjoe.github.io/Workout_Tracker/ — installable to your home screen (Add to Home Screen / Install app), and works offline once installed.

## What it does

- **Onboarding**: first-time users get a short welcome flow — name, optional body weight, and an intro to the recovery map — before landing on Home.
- **Home**: a personalized greeting, a program builder that generates your 4-day split based on the equipment you have, and a recovery map showing which muscles are ready to train.
- **Log**: today's workout — set-by-set logging, suggested weights based on your history, swappable exercises, and automatic exercise rotation so lifts refresh themselves every few sessions instead of going stale. Also where conditioning (cardio) sessions are logged.
- **History**: a log of past sessions with weekly trends.
- **Strength**: progress tracking — overall strength, separate Upper/Lower strength trends, body weight, and per-exercise history.
- **Settings**: rest timer preferences, exercise rotation preferences, workout editing, and backup/restore of your data.

## How data works

Everything is stored **locally on the device** — there's no backend and no sync. Use **Settings → Your data** to export/import a backup; that's the only way to move data between devices or survive clearing browser data.

## Tech notes

This repository holds the **built app**, which is what GitHub Pages serves. The editable source (React components, app logic, styles and the build script) is kept outside this repository.

`index.html` is generated, so changes made to it here are overwritten by the next release. A few supporting files make it installable as a PWA: `manifest.json`, `sw.js` (offline app-shell caching), and the icon PNGs. Browsers require these as separate same-origin files.

## Running locally

Serve the folder locally (the service worker and install features need `http://`, not `file://`):

```bash
python3 -m http.server 8934
```

Then open http://localhost:8934.

## Deployment

This repo is hosted on GitHub Pages, served from the `main` branch. Pushing to `main` updates the live site directly. Pages does not build anything.

A release is a commit on `main` with the newly built `index.html` and a bumped `CACHE_VERSION` in `sw.js`. Browsers only notice a new version by byte-diffing `sw.js`, so without the bump installed copies stay on a stale shell.

### Rollback

1. `git revert <release-commit>` on `main`.
2. Set `CACHE_VERSION` in `sw.js` and `BUILD_ID` in `index.html` to a new, higher value so installed copies notice the change.
3. Push `main`.

## Exercise photos

The demo photos in `photos/` come from the [free-exercise-db](https://github.com/yuhonas/free-exercise-db) project (Unlicense). Where those photos originally came from is unconfirmed, so they are used here for personal use only and would need replacing before any wider or App Store release. They are resized to 260 px wide and kept in one folder so they are easy to swap or remove.
