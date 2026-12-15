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

**Look: "Instrument".** Old technology with modern minimalism. Light-grey hardware panels, a black inset screen with dot-matrix type and a live waveform, a turning knob, physical-feeling keys, pill navigation and image cards with large, quiet type. Emerald is used only as the small indicator-light colour.

**Light and dark switch automatically.** The site follows each visitor's device setting, live, with no buttons. Both themes are set in Studio → Theme → All colours.

| Page | Address | Blocks |
|---|---|---|
| Home | `#/` | Hero with the instrument, statement, introduction (three key cards), readout screen, moving bands, selected work, **design frames**, manifesto, capabilities grid, call to action |
| Work | `#/work` | Page head, project index, searchable archive, **design archive frames**, statement, call to action |
| Project | `#/work/<slug>` | Cover, story, details, gallery, credits, next project |
| Capabilities | `#/capabilities` | Page head, ten discipline cards that stack as you scroll, process with transport keys, call to action |
| About | `#/about` | Page head, portrait frame and founder text, key/value table, readout screen, the code, statement, call to action |
| Contact | `#/contact` | Page head, email and compose form (shows "pending" until an email is added), steps, statement |

Every page ends with a next-page card, the site index and the Final decree (always the last element).

**Motion on every card**
- Cards and text rise into view as you scroll; headlines reveal word by word.
- On a computer, cards tilt toward the mouse and catch a soft reflection.
- On a phone, cards sway gently as they pass through the screen.
- Images drift slightly inside their frames (parallax).
- Capability cards stack on top of each other while scrolling.
- The hero instrument: the knob turns with scroll and can be dragged (or use arrow keys); the keys switch channels (THINK / DIRECT / EXECUTE) with a dot-matrix decode; the waveform plays live; the VECTR wordmark ripples toward the mouse.
- Buttons and keys press down when tapped. Pages change with a short slide-and-fade.

**Design frames.** Empty frames for your graphic design work, at their real shape (4:5, 1:1, 9:16, 16:9, 3:4, 21:9…), each labelled with the pixel size it needs. Add a design in Studio (Text & words → Design frames) and it replaces the empty frame. Empty project cards and the portrait work the same way.

**Opening.** An old device powering on: power light, start-up lines, VECTR in dot-matrix, the tagline, then the **Enter** key. The site has no sound. 4.8 s by default (3–10 s), with in/out styles, exit speed, frame rate and auto-continue set in Studio → Opening animation. **Skip intro** is always available; it plays once per visit.

**Browsers.** Tested in Chrome, Firefox and Safari's engine (WebKit) on desktop and phone sizes. The code avoids features that break older Safari and Firefox (regex lookbehind, `@property`, `color-mix`), and falls back gracefully on Safari 14.

**Performance.** Measured at phone size while scrolling: Chrome 60 fps; Firefox 57 fps (Home) and 50 fps (Work) on a test machine without a graphics card. Firefox gets lighter shadows automatically, and 3D tilt is only applied while a card is moving. On very low-end devices or with Data Saver on, tilt, parallax and the waveform switch off (Studio → Animation → Effects on slow devices). Visitors with "reduce motion" get a still, complete version.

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

Open `editor.html` (on GitHub Pages: `…/Vectr/editor.html`). Studio works like Canva: **tap anything on your website preview to select it**, then change it.

**Editing anything**
- **Tap** any headline, paragraph, label, card, design frame, image or block. A green box shows what is selected.
- **Tap the selected text again** to type straight on the page. You can also type in the *Text* box in the options.
- **Drag the round handles** on the green box to change width and height.
- **Options for the selected element:**
  - **Text:** typeface (with previews), weight, italic, capitals, font size, line height, letter spacing, alignment, colour.
  - **Width & height:** Auto / Fill / Custom with a slider.
  - **Spacing:** inside, above and below.
  - **Box:** background, corner roundness, border, shadow, opacity.
  - **Show on:** Desktop / Tablet / Phone, each on its own.
  - Block content and settings.
- **Style single words, like Canva:** select a few words in the preview (long-press on a phone, drag across them on a computer) and tap **Style words**. Those words get their own typeface, weight, italic, size, line height, letter spacing, colour, highlight, underline and raise/lower; the rest of the text stays as it is. Tap the styled words later to change them, or *Remove word style*. The style stays on those words even if you edit the text around them.
- **Changes apply to: All screens / Only on [screen].** With *All screens*, big text sizes are scaled down for tablet and phone automatically. Switch the preview screen with the three device buttons, choose *Only on Phone*, and fine-tune that screen alone.
- **Duplicate, Copy, Paste, Move up/down, Delete** work on blocks, cards, design frames, board layers and whole pages.
  - Copy something, select where it should go (even on another page), and press **Paste**. What you copied is kept on this device, so it survives a reload.
  - **Copy style / Paste style** copies the look of one element onto another.
  - **Parent** selects the card or block around the selected element.
  - **Undo** brings back anything, including deletes.
- **Shortcuts on a computer:**
  - Ctrl/⌘ C copies, V pastes, D duplicates, Z undoes.
  - Delete removes the selection; Esc deselects.
  - Arrow keys nudge board layers.

**Design board (free canvas).** Add → *Design board* gives you a canvas where text, headings, images, design frames, shapes, circles and lines can go anywhere.
- Drag a layer to move it; it snaps to the centre and the edges. Drag a corner to resize.
- Set its exact position, size and rotation in *Position*. *Forward / Backward* change which layer is on top.
- The board keeps its shape (16:9, 4:5, 1:1, 9:16…) and scales as one piece on every screen, like an image, so your design never falls apart on a phone.
- Empty image layers and frames show the pixel size they need.

**Adding things.** **Add** has headings, paragraphs, statements, design boards, design frames, images/videos, moving words, button panels, space, tables, lists, steps, numbers, and every portfolio block. New blocks go after the selected block. Selecting a block that has cards or frames offers *Add frame / Add card*.

**Layers** lists every block on the page. Open a block to see its texts, cards, frames and board layers. Tap a row to select it; the arrows reorder blocks; **⋯** gives Duplicate, Copy, Paste after, Move to another page, Hide and Delete.

**Pages:** New page, **Duplicate page** (copies every block), **Copy page** / **Paste page**, page settings and Delete.

**Layout by device**
- **Computer:**
  - Tool rail on the left: Add, Layers, Pages, Fonts, Theme, Motion, Opening, Spacing, Portfolio, Site, Home.
  - Options panel in the middle.
  - Live preview on the right, with a page picker, Desktop / Tablet / Phone and Auto / Dark / Light, and a quick action bar for the selection.
- **Tablet and phone:** the preview fills the screen.
  - The bottom bar has **Add · Layers · Pages · Design · Publish**.
  - When something is selected, the bar turns into edit buttons (Type, Font, Size, Colour, Align, Width, Spacing, Box, Duplicate, Copy, Paste, Up, Down, Delete…).
  - Tapping a button opens a sheet with just that option, while the preview shrinks so the selected element stays in view.
  - **Done** deselects.

**Site-wide tools**
| Tool | What you can change |
|---|---|
| **Fonts** | For each text style (giant wordmark, page headlines, body text, labels…): typeface, size per device, weight, capitals, line height, letter spacing. Upload WOFF2/WOFF/TTF/OTF fonts. |
| **Theme** | Light/dark is automatic (follows each visitor's device). Preview either here, pick the indicator colour from the VECTR palette, set corner roundness. All individual colours under *advanced*. |
| **Motion** | Overall speed (0.5×–2×), frame rate for the screen (Auto / 60 / 30 / 24 fps), effects on slow devices, and switches for scroll reveals, card movement, image parallax, live screen, knob, stacking cards, moving bands, next-page cards, page transitions. |
| **Opening** | On/off, once per visit, length before Enter appears (3–10 s), **In** style (Ignite / Fade / Rise), **Out** style (Split / Fade / Wipe / Zoom), exit speed, frame rate, auto-continue time (or never), the start-up lines and the two lines after Enter. *Play* replays it in the preview. |
| **Spacing** | Site-wide content width, page margins and space between sections (per device). |
| **Portfolio** | **Upload new work**: choose images or a video; the first becomes the cover, the rest the gallery, as a draft project. Every image slot says the size it needs and checks your file. Edit title, year, client, categories, story, credits; set to Published. Media library included. |
| **Site** | Name, contact email, social links, navigation, footer, SEO. |
| **Publish** | Save status, Publish to GitHub, backups. |

**Upload sizes (shown in Studio too)**
| Slot | Recommended | Minimum width |
|---|---|---|
| Project cover | 2400 × 1500 px (16:10) | 1600 px |
| Gallery image | 2400 px wide (half width: 1600 px) | 1600 px |
| Portrait | 1600 × 2000 px (4:5) | 1000 px |
| Social share image | 1200 × 630 px | 1200 px |
| Video | MP4 (H.264), 1920 × 1080, up to 45 MB | 1280 px |

JPG, PNG or WebP. Studio converts images to WebP at 2400 and 960 px, so large originals (under ~30 MB) are fine. If an image is too small or a different shape, the slot shows a warning; tap the image to choose which part stays in view when it is cropped.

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

Automated browser tests, run in Chrome, Firefox and WebKit (Safari's engine) at desktop, tablet and phone sizes. **All 399 checks passed:**
- **111 Studio canvas-editing checks:**
  - tap to select, font size / letter spacing / typeface / text, all-screens vs one-screen
  - drag handles, typing on the page
  - duplicate / copy / paste / delete / move for frames, blocks, board layers and pages, with the Final decree always last and unique block IDs
  - dragging board layers, per-screen hiding, undo
  - the phone toolbar and sheets
- **54 word-style checks** (select words, style them, tap to reselect, survive text edits, remove) and **20 checks** that word styles show on the live site and that no sound remains.
- **42 published-site checks:** design boards keep their shape and scale, single-element styles, hiding on phone only.
- **110 website checks:** pages, motion, themes, opening, frames, browser compatibility.
- **49 Studio tool checks:** fonts, theme, motion, opening, spacing, portfolio uploads, phone and tablet layout.
- **13 GitHub publishing checks** against a simulated GitHub API.

Performance (from the previous round, unchanged by Studio): Chrome 60 fps; Firefox 57 fps (Home) and 50 fps (Work) while scrolling at phone size on a test machine without a graphics card.
