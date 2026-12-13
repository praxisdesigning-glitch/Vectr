# VECTR® — website + VECTR STUDIO

Three connected files:

| File | What it is |
|---|---|
| `index.html` | The public website. It loads and renders everything from `content.json`. |
| `content.json` | The single source of truth: content, projects, media references, navigation, sections and their responsive styles, typography, both colour themes, contact and social links. |
| `editor.html` | VECTR STUDIO, the private visual editor. It previews the real `index.html` live and reads and writes the same `content.json` model. |

```
vectr-site/
├── index.html          public website (renderer)
├── content.json        content + configuration (source of truth)
├── editor.html         VECTR STUDIO
├── fonts/              14 WOFF2 faces (Latin subset) + licences/
│   └── licences/       OFL notices for Space Mono and Cormorant Garamond
└── assets/media/       published images and video (written by Studio)
```

No build step, no framework and no external scripts.

---

## 1. Run it locally

Browsers block `content.json` when a page is opened straight from disk, so serve the folder:

```bash
cd vectr-site
python3 -m http.server 8080
```

- Website: <http://localhost:8080/>
- VECTR STUDIO: <http://localhost:8080/editor.html>

Any static server works, for example `npx serve`.

## 2. Use VECTR STUDIO

The layout:

- **Left panel:** Structure (sections), Projects, Media and Site (SEO, brand, navigation, contact, social links, categories).
- **Canvas:** the real website. In **Select** mode, click an element to select it and double-click text to edit it in place. Switch to **Interact** mode to click links and filters normally.
- **Right panel:**
  - **Inspect:** content fields, plus responsive style controls for the selected element.
  - **Theme:** the dark and light palettes, edited separately, with a contrast check.
  - **Type:** site-wide type roles, plus font upload.
  - **Layout:** max width, margins, section spacing, grain, mesh and scroll reveals.
- **Toolbar:** undo/redo, device preview (Desktop 1440, Tablet 834, Mobile 390), preview theme (System, Dark, Light, independent of your own device), save status, Save, Preview and Publish.

**Responsive editing.** Desktop is the base. Choose Tablet or Mobile, then change a value. The override applies only at that size and smaller: 1023 px and below for Tablet, 599 px and below for Mobile. Each field shows whether its value is inherited (for example `↳ DESKTOP: 44`) or overridden (`↺ RESET`).

**Projects.** Projects → New project. Fill in the details, add a cover (click the image to set its focal point) and a gallery, then choose **Set published**. Draft projects never appear on the public site.

**Media.** Upload or drag files into the Media tab. Images are resized to 960 px and 2400 px and converted to WebP, and the site uses them through `srcset`. Video (MP4 or WebM, up to 80 MB) is stored as uploaded, with a poster frame captured automatically. **Replace file** swaps a file everywhere it is used.

**Keyboard:** Ctrl/⌘ S saves, Ctrl/⌘ Z undoes, Ctrl/⌘ Shift Z (or Ctrl Y) redoes.

## 3. Saving, backing up and publishing

**Draft**
- Every change autosaves to this browser's storage (IndexedDB), and the toolbar shows the status.
- A draft stays on this device and this browser only, and is never public.

**Preview**
- Opens `index.html?preview=draft` in a new tab, showing the draft with a "not published" banner.

**Publish** (Chrome or Edge on desktop)
1. Choose Publish → Choose folder, and pick this project folder. Studio checks that the folder contains `index.html`.
2. Studio writes `content.json` and any new media into `assets/media/`, then reads `content.json` back to verify it.
3. The status changes to "Published" only after that check succeeds.

**Download package** (any browser)
- Gives you a `.zip` containing `content.json` plus the media.
- Upload it to your host, replacing `content.json`. The status then reads "Exported", not "Published".

**Backup**
- Use File → Download backup / site package (.zip). Keep copies, because browser storage can be cleared.

**Import**
- File → Import content.json loads a backup into the draft. You can undo it.

**Discard**
- File → Discard draft reloads the live `content.json`.

**Going live on a host**
- If your host deploys from this folder (Netlify drop, a Git repo, rsync and so on), publish to the folder, then deploy as usual.
- Studio does not upload to the internet by itself.

## 4. Security and access

This is a static site with no server, so there is no login.

- `index.html` contains no editing controls. Studio-only behaviour activates only inside the Studio frame, and Studio checks the origin of every message between the two.
- Studio can only change files when you connect a folder yourself. Anyone else who opens `editor.html` changes only their own browser's draft.
- Even so, **do not deploy `editor.html` publicly.** Either keep it local and deploy only `index.html`, `content.json`, `fonts/` and `assets/`, or protect it with your host's password feature (Netlify or Vercel password protection, Cloudflare Access, HTTP basic auth).
- No API keys or credentials are stored anywhere in the code.

## 5. Themes

- Visitors get **System** by default, which follows their device and updates live if the device switches.
- **Dark** and **Light** override it and are remembered on their device. **System** removes the override.
- The theme is applied before first paint, so there is no flash of the wrong theme.
- You can change the default for first-time visitors in Site → General & SEO.

## 6. Open items before public launch

- **Font licences:** PP Neue Machina, PP Valve and PP Editorial Old came with a "Personal Use Only" note from Befonts. Buy commercial web licences from Pangram Pangram and replace the files with ones supplied by the foundry. Space Mono and Cormorant Garamond are OFL, and their notices are kept in `fonts/licences/`.
- **Colours are provisional.** They are a design interpretation, not yet sampled from approved references. Edit them in Theme.
- **Content:** no projects, artwork, contact email or social URLs were supplied, so none were invented.
  - Selected work and the Archive show designed empty states until you publish projects.
  - Contact actions appear once you enter an email.
- **Wordmark:** set in type (Neue Machina Inktrap). No logo artwork was supplied.
- **SEO:** content is rendered by JavaScript, and project pages use `#/work/slug` addresses. Search engines that run JavaScript (such as Google) can index it. Pre-rendered pages would need a build step or a server.

## 7. What was tested

Automated browser tests in headless Chrome, at viewports from 360 px to 1600 px. All 114 checks passed.

- **Website (52 checks)**
  - Opening sequence and its skip control.
  - System, Dark and Light themes: following the device, live OS changes, persistence, no flash.
  - Navigation, project pages, deep links, and drafts being hidden from visitors.
  - Archive filter, search, sort and grid/list views.
  - Contact links and form.
  - The Final decree being the last element.
  - Mobile menu, reduced motion, and no horizontal overflow at 360–1280 px.
  - No console errors.
- **Studio (62 checks)**
  - Live preview.
  - Autosave, persistence after refresh, undo/redo.
  - Adding, removing, reordering and hiding sections.
  - Inline editing.
  - Mobile overrides staying separate from desktop.
  - Editing the dark and light themes independently, and type roles.
  - Project creation, image upload with WebP variants, focal point, gallery, media replacement.
  - Contact and navigation edits.
  - Validation.
  - Publishing to a folder: written and verified, then the published folder was served and showed every edit.
  - Zip package.
  - Draft preview, and the public site staying unchanged until publish.
  - Mobile Studio.

**Not tested:**
- Safari, Firefox and Edge.
- Real phones and tablets.
- The interactive folder picker. Folder publishing was tested with the browser's private file system standing in for a real folder.
- Video upload.
