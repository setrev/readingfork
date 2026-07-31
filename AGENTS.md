# AGENTS.md

## Cursor Cloud specific instructions

Reading Block is a **Chrome Manifest V3 extension** (plain JS, no framework). There
is **no build step** and **no runtime dependencies** — the repo root is loaded
directly as an unpacked extension. Node.js is only used to run the unit tests.

### Services / components
- **Extension** (loaded from the repo root via `manifest.json`): a background
  service worker (`src/service-worker.js`), an options/dashboard page
  (`src/options.html` + `src/options.js`), a post-block review popup
  (`src/review.*`), and pure logic modules under `src/lib/`.
- **Google Calendar** is the only external service; it is contacted through the
  user's own Google OAuth client (see `SETUP.md`). There is no backend/server.

### Test / lint / build / run
- **Test:** `npm test` (runs `node --test`; ~15 tests in `test/`). This is the
  primary automated check.
- **Lint:** there is no linter configured (no ESLint/Prettier config, and
  `package.json` defines only a `test` script). Do not assume a lint command exists.
- **Build:** none. Do not run a bundler; load the folder as-is.
- **Run (dev):** load the repo root as an unpacked extension in Chrome:
  `chrome://extensions` → enable **Developer mode** → **Load unpacked** → select
  the repository root (the folder containing `manifest.json`).

### Non-obvious gotchas
- **`--load-extension=<repo>` silently fails to auto-load** in the Chrome build
  on this VM — the extension does not appear. Use **Load unpacked** in
  `chrome://extensions` instead (this reliably loads it). After loading, pin the
  toolbar icon via the puzzle-piece menu so it's clickable.
- The extension **only saves `http(s)` pages** (see the `^https?:` guard in
  `saveCurrentTab`). `file://`, `chrome://`, and the new-tab page are ignored. To
  test the save flow locally, serve a page first, e.g.
  `python3 -m http.server 8099` in a folder with an HTML file, then open
  `http://localhost:8099/<file>.html`.
- **Core save / reading-list / settings features work fully offline** with no
  Google setup: left-click the toolbar icon to save the current tab (a "Saved to
  Reading Block" toast appears near the icon), and right-click the icon → "Reading
  list"/"Settings" (or open `src/options.html`) for the dashboard. The reading
  list is stored in `chrome.storage.local`.
- **Calendar booking is NOT testable without user setup.** It fires only every
  `batchSize` saves (default 5) and requires a real Google OAuth **client ID**
  pasted into `manifest.json` (placeholder `PASTE_YOUR_GOOGLE_CLIENT_ID_HERE...`),
  a Google Cloud project with the Calendar API enabled, and the account added as a
  test user. Full steps are in `SETUP.md`. Without this, the 5th save shows a
  "Saved, but calendar booking failed" toast — that is expected, not a bug.
