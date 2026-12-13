# VECTR® — website + VECTR STUDIO

Three connected files:

| File | What it is |
|---|---|
| `index.html` | The public website. It loads and renders everything from `content.json`. |
| `content.json` | The single source of truth: pages, sections and their responsive styles, projects, media references, navigation, typography, both colour themes, contact, social links and footer. |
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

## The website

Five pages, each ending with the site index and the Final decree:

| Page | Address | Sections |
|---|---|---|
| Home | `#/` | Hero with an animated 3D nanostructure core, awakening statement, introduction, kinetic disciplines band, selected work, scroll-lit manifesto, capabilities tiles, call to action |
| Work | `#/work` | Page head, searchable and filterable archive (grid/list), statement, call to action |
| Project | `#/work/<slug>` | Its own page: cover, story, details, gallery, credits, next project |
| Capabilities | `#/capabilities` | Page head, ten detailed discipline rows, operating sequence (sticky steps), call to action |
| About | `#/about` | Page head, founder, system readout, the code, statement, call to action |
| Contact | `#/contact` | Page head, email + compose form + social links, engagement steps, statement |

Pages change with a blur-and-morph transition, and the boot gate plays once per visit.

### Layers

From back to front:

1. **Particle field:** a persistent particle "nanostructure" behind every page. It reshapes per page (orbit, core, ring, lattice, helix, portal) and reacts to the cursor and scroll.
2. **Emerald core:** a sphere of light ribbons drawn on canvas, in the hero, the opening sequence and every call-to-action panel. It turns slowly and leans towards the cursor.
3. **Content:** headlines glow and tilt back in 3D as they scroll away, and labels decode from glyphs.
4. **Fragments:** mono text fragments drift with the cursor.
5. **HUD frame:** current section, scroll counter (000/100), live local time, credit, the **Motion live / paused** switch (remembered per visitor) and the sound switch.
6. **Cursor ring:** mouse only.

**Visual system.** Panels are machined metal plates: chamfered corners, a brushed surface and a slow pool of emerald light that follows the mouse. Numbers are set as dot-matrix figures that decode when they scroll into view. Trajectory lines are decorative signals, never data. Capability plates carry line-art glyphs. The guideline's "avoid" list rules out glassmorphism, rounded SaaS cards, purple/blue gradients and excessive glow, so the shapes in your reference images were translated into this armour-plate language in the VECTR palette.

**Opening sequence.** About 5 seconds by default (adjustable, 3 s minimum): the emerald core ignites while a dot-matrix counter runs to 100, the boot lines appear one by one, the VECTR® letters rise, then THINK. DIRECT. EXECUTE. and the statement. Only then do Enter and Enter-with-sound appear. Pressing Enter early shows everything at once instead of skipping, and **Skip intro** is always available. After Enter, the two interruption lines play and the screen splits open onto the hero. If nobody presses anything it continues after 12 more seconds. It plays once per browser session.

**End-of-chapter markers.** Each page ends with "END OF CHAPTER · 02 / 05" and a large link to the next page, so the five pages read as one sequence.

**Sound.** An ambient drone generated in the browser. There's no audio file, it only starts after a click, and it can always be switched off.

**Work page.** Opens with a curved 3D index of project titles, with depth blur and a hover preview of each cover.

**Performance.** The site runs in one of two modes:

- **Full:** everything above, including live blur effects.
- **Lite:** the same layers and 3D motion, but with no live blur or backdrop blur, fewer particles drawn at 30 fps, and no grain, glow or millisecond clock.

**Auto** (the default) picks lite in four cases:
- Firefox on Android.
- Devices with 4 or fewer CPU cores or 3 GB or less memory.
- Data Saver turned on.
- Frames start dropping during a visit. Lite then stays on for the rest of that visit.

You can override this in Studio → Global → Experience layers → Performance.

**Settings.** Everything above is switchable in Studio → Global → Experience layers, and each page's scene is set in Structure → page Settings. Visitors with "reduce motion" get a still, readable version. Until projects are published, Selected work and the Archive show sealed "awaiting release" plates. Until an email is added, Contact shows a "channel opening" panel. Nothing is invented to fill either gap.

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

- **Left panel:**
  - **Structure:** choose a page, add or delete pages, edit page settings (title, address, navigation), and add or reorder sections. There are 18 section types, including manifesto, process, readout, kinetic band and call to action.
  - **Projects** and **Media.**
  - **Site:** SEO, brand, navigation, contact, social links, site index and footer, categories.
- **Canvas:** the real website. In **Select** mode, click an element to select it and double-click text to edit it in place. Switch to **Interact** mode to click links and filters normally.
- **Right panel:**
  - **Inspect:** three tabs for the selected section: **Content** (text, links, lists), **Layout** (auto layout, below) and **Style** (fonts, colours, borders per element).
  - **Theme:** the dark and light palettes, edited separately, with a contrast check.
  - **Type:** site-wide type roles, plus font upload.
  - **Global:** max width, default margins and section spacing, opening-sequence length, chapter markers, particles, motion and sound settings.
- **Toolbar:** undo/redo, device preview (Desktop 1440, Tablet 834, Mobile 390), preview theme (System, Dark, Light, independent of your own device), save status, Save, Preview and Publish.

**Auto layout.** Select a section, open **Layout**, and pick Desktop, Tablet or Phone at the top (the preview switches to that size). Then set, with buttons rather than numbers:
- visibility on that device
- arrangement (side by side or stacked) and block order, for two-part sections
- columns (1–4), for grids of plates or cards
- block alignment, text alignment, content width (contained, wide, edge to edge) and height (fit content or full screen)
- space above, space below, side margins and the gap between blocks (sliders)

Spacing, alignment and width flow from Desktop down to Tablet and Phone unless you change them there, and each control shows where its value comes from. Columns and arrangement stay **Auto** on smaller screens (the site stacks things sensibly by itself), so a desktop choice never squeezes the phone layout.

**On a phone or small tablet,** Studio keeps the live preview on screen at the top and puts the editing panel in a sheet underneath. Drag the bar between them to resize, use ‹ › to step through sections, or ⤢ for a full-screen preview. The bottom bar has **Pages · Edit · Layout · Style · Design**. Tapping something in the preview selects it and opens Edit.

**Responsive styles.** Desktop is the base. Choose Tablet or Mobile, then change a value. The override applies only at that size and smaller: 1023 px and below for Tablet, 599 px and below for Mobile. Each field shows whether its value is inherited (for example `↳ DESKTOP: 44`) or overridden (`↺ RESET`).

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

### Publishing to GitHub Pages (one tap)

Your site is at `https://praxisdesigning-glitch.github.io/Vectr/` and the editor at `…/Vectr/editor.html`. A `github.com/…/blob/…` link only shows the code, so always open the `github.io` address.

**Connect once, on each device you edit from:**
1. Open Studio → **Publish** → **Connect GitHub & publish**.
2. Create a token at github.com → Settings → Developer settings → **Fine-grained tokens** → Generate new token:
   - Repository access: **Only select repositories** → `Vectr`.
   - Permissions → Repository permissions → **Contents: Read and write**.
   - Choose an expiry date.
3. Paste the token. Owner, repository and branch are filled in for you on github.io.

**Then:** edit, tap **Publish → Publish to GitHub**. Studio saves `content.json` (and any new images) to the repository. GitHub Pages updates the live site within 1–2 minutes.

**Any device sees your latest version.** When Studio opens with GitHub connected, it loads what is published on GitHub. If this device has an older unpublished draft, it asks which one to keep.

**One-time manual upload still needed:** the `fonts` folder (from `vectr-site.zip`, on a computer). Studio publishes content and media, not the site's code or fonts.

**Simple and advanced editor.** Phones open the simple editor: Pages · Edit · Layout · Design · Publish, with big controls. Anchor IDs, per-element styles and extra layout controls are hidden until you turn on **Publish → Show advanced options** (computers start in advanced mode).

## 4. Security and access

This is a static site with no server, so there is no login.

- `index.html` contains no editing controls. Studio-only behaviour activates only inside the Studio frame, and Studio checks the origin of every message between the two.
- Studio can only change your live site with a GitHub token you paste in yourself, or a project folder you connect on your own computer. Anyone else who opens `editor.html` changes only their own browser's draft.
- Hosting `editor.html` on GitHub Pages is therefore safe for your site's content. It does show visitors who find it how the editor works. If you'd rather hide it, rename the file to something hard to guess, or move to a host with password protection (Netlify, Vercel, Cloudflare Access).
- No API keys or credentials are stored anywhere in the code or in content.json.

**GitHub token.** The token is stored only in the browser of the device where you paste it (localStorage). It is never written into content.json or any site file. Limit it to the Vectr repository with Contents permission and an expiry date. Disconnect on shared devices, and revoke it on GitHub if a device is lost. Because the editor can only publish with a token, someone who finds `editor.html` on your site can't change it.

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

Automated browser tests in headless Chrome, at viewports from 360 px to 1600 px. All 163 checks passed (77 website, 73 Studio, 13 GitHub publishing against a simulated GitHub API).

- **Website (77 checks)**
  - Lite mode: entered automatically for Firefox Android, fewer particles, no live blur, no backdrop blur.
  - Boot gate, interruption, particle field and scene morphing, live clock, opt-in sound, fragments, the 3D work index (curve, focus, hover preview, click-through), depth scroll, and the specification table.
  - All five pages, page transitions, the hero core drawing, manifesto lighting, process step navigation, and legacy anchor links.
  - Opening sequence: counter, boot log, Enter held back until the sequence has played, skip available from the start, reduced-motion version shown complete at once.
  - System, Dark and Light themes: following the device, live OS changes, persistence, no flash.
  - Navigation, project pages, deep links, and drafts being hidden from visitors.
  - Archive filter, search, sort and grid/list views.
  - Contact links and form.
  - The Final decree being the last element.
  - Mobile menu, reduced motion, and no horizontal overflow at 360–1280 px.
  - No console errors.
- **Studio (73 checks)**
  - Experience toggles and page scenes.
  - Adding a page, routing between pages, and deleting a page.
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
  - Auto layout: desktop arrangement and columns change live, desktop columns don't leak to phone, phone spacing stored separately.
  - Phone Studio: preview and sheet visible together, tap-to-edit, Layout tab on the phone, live change in the preview, full-screen preview.

**Performance measured** at a phone viewport in headless Chrome and Firefox. Full mode: 55–60 fps on the home page (emerald core plus particles) and 59–60 fps on Work. Lite mode (used for Firefox on Android): 60 fps everywhere. Not yet tested on real phones.

**Not tested:**
- Safari and Edge. Firefox was tested only as a desktop build pretending to be Android.
- Real phones and tablets, including Firefox on an actual Android device.
- The interactive folder picker. Folder publishing was tested with the browser's private file system standing in for a real folder.
- Video upload.
