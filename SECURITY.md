# Security Policy

ArcLift reads a sensitive file: your whole Arc sidebar. Its security model is deliberately small and easy to verify.

## What ArcLift guarantees

- **No backend.** It’s one static `index.html` on GitHub Pages: no build step, no dependencies, no third-party code.
- **No network access.** The page’s Content-Security-Policy is `default-src 'none'`, `connect-src 'none'` and `form-action 'none'`. The browser refuses every outgoing request (fetch, XHR, beacons, images, fonts, frames, form posts), so your file can’t leave the tab.
- **No unknown scripts.** Only the two inline scripts in `index.html` can run, each pinned by its SHA-256 hash. Scripts get no `'unsafe-inline'` and no `'unsafe-eval'`.
- **No HTML injection.** Trusted Types (`require-trusted-types-for 'script'; trusted-types 'none'`) blocks sinks such as `innerHTML` and `document.write` in browsers that support it. ArcLift doesn’t use those sinks anyway.
- **Untrusted input handled as text.** Tab titles and URLs from your file are rendered only through `textContent`. They’re HTML-escaped in the bookmarks export and Markdown-escaped in the `.md` export.
- **No storage.** Nothing is written to cookies, `localStorage` or IndexedDB. Close the tab and your data is gone.

## Verify it yourself

1. Open DevTools → **Network**, load a file and export. After the page loads, no requests are made.
2. Check that the live page matches the source at a given commit:
   ```bash
   curl -s https://abtx2323.github.io/arclift/ | shasum -a 256
   git show main:index.html | shasum -a 256
   ```
3. Or skip trust entirely: clone the repo (or save the page), turn off Wi-Fi, and open `index.html` locally.

## Known limits

- GitHub Pages can’t send custom HTTP headers, so the CSP is delivered with a `<meta>` tag. A meta CSP can’t set `frame-ancestors`, so another site could embed ArcLift in an iframe. The browser’s same-origin policy still stops that site from reading your file or your exports.
- The trust anchor is this repository and its owner’s GitHub account. If you don’t want to trust future changes, keep a local copy of `index.html` from a commit you’ve reviewed.

## Reporting a vulnerability

Please **don’t open a public issue** for security problems. Report privately through GitHub: **Security** tab → **Report a vulnerability** ([direct link](https://github.com/abtx2323/arclift/security/advisories/new)). Include steps to reproduce and, if possible, a minimal anonymized `StorableSidebar.json`.

## Supported versions

Only the latest commit on `main`, which is what GitHub Pages serves.
