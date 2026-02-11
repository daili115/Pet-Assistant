# Repository Guidelines

## Project Structure & Module Organization

This is a single-page web app built with Vite. The entry point is `index.html` at the repo root. Static assets and PWA files live in `public/` (photos, icons, `manifest.webmanifest`, `sw.js`). Production output is generated into `dist/` by Vite. There are no separate source or component directories; HTML, CSS, and JavaScript are co-located in `index.html`.

Key paths:
- `index.html`: UI, styles, and app logic
- `public/`: images, icons, manifest, service worker
- `dist/`: build output (generated)

## Build, Test, and Development Commands

- `npm install`: install dependencies.
- `npm run dev -- --host`: start the dev server and allow LAN access for mobile testing.
- `npm run build`: create a production build in `dist/`.
- `npm run preview -- --host`: serve the built app locally for final checks.

## Coding Style & Naming Conventions

Keep changes minimal and readable. Use 2-space indentation in HTML/CSS/JS as in `index.html`. Prefer short, descriptive IDs and class names (e.g., `#startBtn`, `.video-wrap`). Static asset filenames use lowercase or numeric patterns and avoid spaces. There are no linting/formatting tools configured; keep formatting consistent with existing code.

## Testing Guidelines

There are no automated tests in this repository. Manual testing is expected:
- Verify camera permission flows on mobile.
- Confirm PWA install prompt and offline caching.
- Check audio presets and custom audio playback.

## Commit & Pull Request Guidelines

This directory is not a git repository, so no commit history is available. If you initialize git, use a clear convention such as Conventional Commits (`feat:`, `fix:`, `chore:`) and include:
- A short summary
- Steps to verify (e.g., `npm run build`)
- Screenshots or short notes for UI changes

## Security & Configuration Tips

This app uses camera access. Always serve over `http://localhost` or HTTPS for camera permissions. Service worker caching is defined in `public/sw.js`; update the cache name when changing core assets.
