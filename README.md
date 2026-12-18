# VECTR — Editorial Motion (preview build)

This is the first implementation pass for the VECTR portfolio refresh. It preserves the existing content model and VECTR STUDIO editing workflow, while applying a cleaner editorial / motion-led visual direction to the public site.

## Files
- `index.html` — responsive public portfolio.
- `editor.html` — VECTR STUDIO visual editor.
- `content.json` — editable site content, pages, sections, projects, typography, theme and layout settings.
- `assets/media/` — add uploaded project images and video here (the editor also manages media).
- `fonts/` — place properly licensed webfont files here if you want to use custom local fonts. System font fallbacks are active in this preview.

## Preview locally
Run a local server from this folder:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` for the portfolio or `http://localhost:8080/editor.html` for the editor.

## GitHub Pages preview
1. Upload the contents of this folder to the root of your GitHub repository (keep `index.html`, `editor.html` and `content.json` together).
2. In GitHub, open **Settings → Pages**.
3. Select **Deploy from a branch**, choose your main branch and `/ (root)`, then save.
4. Open the Pages URL. Add `/editor.html` to open VECTR STUDIO.

The editor retains the original draft, export and GitHub publishing workflows. A GitHub token is never needed for simply previewing the site. If you connect publishing, use a fine-grained token limited to this repository and revoke it when no longer needed. Never share the token.

## Editing
Open the editor and select the live preview elements to edit. The existing editor supports content, typography, layout, per-device visibility, media uploads, pages, project management, undo/redo, draft preview, export and GitHub publishing. Phone and tablet layouts use a focused preview with a bottom editing dock; desktop uses the multi-panel workspace.

## Before public launch
- Replace empty work slots with final case studies and imagery.
- Add a working contact email and social links in Studio → Site.
- Upload only fonts with appropriate commercial web licences.
- Test the final package on the target GitHub Pages URL and on actual phone/tablet devices.
