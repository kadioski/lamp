# Notes

A running log for agents: every error or problem hit while working on this
project goes here, with what caused it and how it was fixed. Add new entries
at the bottom so any future chat can read what was already tried.

## Site facts

- The whole site is `index.html` (inline CSS and JS, no build step, no assets).
- Public URL: https://kadioski.github.io/lamp/ — deployed by
  `.github/workflows/pages.yml` on every push to `main`.
- The FreeMilk preview link (`lamp-tp7c--preview.freemilk.app`) is private and
  only opens inside the FreeMilk app's browser; other browsers show FreeMilk's
  "There's no site here" page. Use the GitHub Pages link for sharing.

## Problems and fixes

### 1. Cat walked backwards out of the scene

- **Problem:** the cat faced left but walked off to the right when the lamp
  was switched on.
- **Fix:** `.cat-art` wraps the cat artwork and `.cat.right .cat-art` mirrors
  it with `scaleX(-1)`; the cat gets the `right` class the moment it starts
  leaving, so it turns around first.

### 2. Preview link dead outside the FreeMilk app

- **Problem:** opening `https://lamp-tp7c--preview.freemilk.app` in Chrome
  showed "There's no site here".
- **Cause:** it is a private preview link, served only to the app's own
  browser. Nothing wrong with the files.
- **Fix:** published the site to GitHub Pages and shared that link instead.

### 3. GitHub Pages deploy failed with "Resource not accessible by integration"

- **Problem:** `actions/configure-pages@v5` failed with
  `HttpError: Resource not accessible by integration` when creating the Pages
  site on a brand-new repository; re-running the job did not help.
- **Cause:** GitHub Pages had never been enabled for the new repo, and the
  workflow's `GITHUB_TOKEN` is not allowed to create the Pages site itself.
- **Fix:** in the repo, **Settings → Pages → Source → GitHub Actions** (this
  saves automatically), then re-run the deploy workflow. It has worked since.

### 4. iOS motion permission

- **Problem:** tilt/motion events never fire on iOS Safari until permission is
  granted from a user gesture.
- **Fix:** the first tap on the lamp calls
  `DeviceMotionEvent.requestPermission()`; if it is declined the cord simply
  stays still. Android Chrome needs no prompt and starts listening on load.

### 5. Checking the page in the background browser

- **Problem:** while the FreeMilk app is not on screen, the browser paints in
  static mode: `requestAnimationFrame` loops and CSS transitions do not
  advance, so the cat/cord look frozen or missing in screenshots.
- **Workaround:** this is a check-tool limitation, not a site bug. Verify
  logic with `eval` on computed styles, or look while the app is on screen.
