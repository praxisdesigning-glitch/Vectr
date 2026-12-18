# VECTR — Fresh portfolio starter

This is a completely new static-site build. It does not reuse the previous portfolio's HTML, editor code, or content schema. The earlier files were used only as a reference for the expected ease of editing.

## Files
- `index.html` — public responsive portfolio
- `editor.html` — responsive visual content editor with live preview
- `content.json` — public site content

## Preview locally
Open `index.html` in a browser. For best results, run a local static server (for example `python -m http.server 8000`) and visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Upload all three files to the root of a GitHub repository.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`.
4. The public website is the repository Pages URL. The editor is at `/editor.html`.

## Editor workflow
- Edit text in the Content tab.
- Manage project cards and upload a cover image in Projects.
- Adjust default theme and services in Settings.
- Export `content.json` and replace the repository's `content.json` to publish changes.
- Import a previously exported `content.json` to restore a saved version.

## Important
The editor is intentionally a lightweight client-side editor. It stores a working copy in the current browser and exports `content.json`; it does not write directly to GitHub. Do not place private credentials or GitHub tokens in this public static editor. For real client-side editing on a deployed site, upload the exported file through the repository interface or add a properly authenticated publishing workflow later.

The project cards are clearly marked starter placeholders, not claims about completed client work. Replace them with real project details and artwork before launch.
