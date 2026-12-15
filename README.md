# R2I2 — Replication Research Issue Images

A browser-based tool for generating annual cover images for *Replication Research* (R2). Open `index.html` in any modern browser — no installation, no account, no internet connection required after the page loads.

---

## Quick start

1. Open `index.html` in your browser (Chrome or Firefox recommended).
2. The journal logo loads automatically in the center.
3. Under **Issue**, press **+** to move to the next issue: volume and year step together (Volume 1 | 2025 → Volume 2 | 2026 → Volume 3 | 2027). Both numbers stay editable.
4. Under **Colors**, pick the **REPLICATION**, **RESEARCH** and **Background** colors. The pattern always uses the RESEARCH color.
5. Under **Pattern**, pick a pattern (‹ and › step through all of them).
6. Click **↺ Regenerate** until you like the arrangement.
7. Choose an export resolution and click **⬇ Export PNG**.

To explore designs, open **Surprise me** above the preview. The 4×4 grid shows 16 different patterns with random colours and settings, keeping your image, issue label and dimensions. An accent-coloured background switches to white so the pattern stays visible. One random row is always colourful: a black, deep, pastel, bold or inverted background, with REPLICATION in whatever colour reads best on it, and contrast checked automatically. Editing one of these covers takes over its background and REPLICATION colours too. Choose **Shuffle all** for another set. Double-click a cover, tap it or focus it and press Enter to edit it. **Close** or Escape leaves your design unchanged.

---

## Sidebar reference

The sidebar is split into collapsible sections, in this order: **Issue**, **Colors**, **Pattern**, **Issue label style**, **Size & resolution** and **Center image**. The first three are open by default; the browser remembers which sections you open or close, and **Expand all** / **Collapse all** sit at the top. Fractal lab patterns open their own **Fractal lab** panel on the right of the preview (hide it with ×, reopen it from the Pattern section).

### Center image

The journal logo (`pageHeaderLogoImage_en_US.png`) is loaded automatically when the page opens. You can replace it with any image by clicking the upload zone or dragging a file onto it.

| Control | What it does |
|---|---|
| **Position** | 3×3 grid — click a cell to move the image to that corner, edge, or center of the cover |
| **Image size** | How wide the image is as a percentage of the cover width |
| **Padding from edge** | Gap between the image and the nearest edge (only matters when not centered) |
| **Image background** | Fills the area behind the image: transparent, white, black, or the current accent color |
| **Remove image** | Replaces the uploaded image with the drawn R2 logo fallback |

### Issue label

Sets the label that appears on every cover — either **Volume X | YYYY** (default) or any **Custom name** (e.g. `Special Issue | AI & Robustness`).

| Control | What it does |
|---|---|
| **Mode** | Switch between **Volume & Year** and **Custom name** |
| **Volume number / Year** | The issue number and publication year (in Volume & Year mode) |
| **Custom issue name** | Freeform label for special issues or custom covers (use `|` for a divider, or leave blank to hide the label) |
| **Label position** | Where the label sits on the cover — **Below logo** is the default |
| **Label size** | Scales the label font size (auto-shrinks if needed to stay within margins) |
| **Label color** | Auto adjusts for contrast; or choose white, black, accent color, or a custom hex |

The label sits inside a semi-transparent pill so it stays legible over any pattern or background color.

### Pattern

97 patterns across eight groups: Geometric, Shapes & motifs, Tilings & ornaments, Op art & optics, Data & tech, Organic & generative, Recursive / fractal, and the endless Fractal lab. Every pattern is procedural and seeded, so a share code or saved version always reproduces the same cover. A selection is listed below.

**Geometric patterns** tile the canvas with a repeated shape:

| Pattern | Character |
|---|---|
| Grid of R letterforms | The journal's R lettermark, scattered across the page |
| Halftone dots | Classic print halftone grid |
| Diagonal lines | Parallel stripes at an angle |
| Crosshatch | Two overlapping sets of diagonal lines |
| Triangles | Randomly rotated triangles, filled or outlined |
| Wave bands | Flowing horizontal sine waves |
| Hexagons | Honeycomb grid, filled or outlined |
| Concentric rings | Rings radiating from a shifting center |
| Diamonds | Rotated squares, filled or outlined |
| Zigzag stripes | Jagged horizontal bands |
| Grid squares | Rotated rectangles on a grid |
| Polka dots | Uniform dot field with size variation |
| Chevrons | Repeating V-shapes in horizontal bands |

**Recursive / fractal patterns** subdivide and repeat at multiple scales:

| Pattern | Character |
|---|---|
| Sierpiński triangles | Classic triangle fractal, tiled across the page |
| Cantor dust | Recursive bars that split and shrink |
| H-tree branches | Symmetric branching tree grown from the center |
| Nested boxes | Rectangles inside rectangles, slightly rotated |
| Recursive spirals | Paired spirals that spawn smaller spirals |
| Fractal tree | Organic-looking branching trees |
| Greek cross fractal | Cross shapes that sprout smaller crosses |
| Barnsley fern cells | Points scattered into a fern leaf silhouette |
| Penrose-like tiles | Quasi-symmetric five-fold tiling |
| Mondrian subdivisions | Recursive rectangular grid à la Mondrian |

**Tilings, op art, data and generative patterns** (added December 2026):

| Pattern | Character |
|---|---|
| Herringbone parquet | 2:1 bricks laid in a 45° staircase |
| Isometric cubes | Tumbling blocks shaded in three tones |
| Hemp-leaf stars (asanoha) | Triangle lattice with six-point star spokes |
| Greek key / meander | Repeating fret bands |
| Eight-point stars | Star-and-cross lattice |
| Flower of life | Overlapping circles on a triangular lattice |
| Bauhaus tiles | Quarter circles, half discs and triangles on a grid |
| Memphis confetti | Scattered squiggles, triangles, rings and zigzags |
| Hex Truchet curves | Randomly rotated hex tiles forming continuous curves |
| Moiré rings | Interference of two or three ring systems |
| Op-art bulge | Stripes that swell through invisible lenses |
| Wavy lines | Vertical lines with travelling sine amplitude |
| Lissajous table | A grid of Lissajous figures |
| Spirograph rosettes | Hypotrochoid curves |
| Sunflower spiral | Golden-angle phyllotaxis dots |
| Plasma halftone | Dot matrix modulated by a sine interference field |
| Circuit board | Traces with 45° bends and solder pads |
| Cellular automaton | Elementary Wolfram rules (30, 90, 110, …) |
| Binary stream | Fading columns of 0s and 1s |
| Bar chart skyline | Rows of noise-driven bar charts |
| Low-poly facets | Jittered triangle mesh shaded by noise |
| Ridgelines | Stacked, occluding ridgeline plot |
| Noise stipple | Dot density following a noise field |
| Hilbert curve | Space-filling curve with a tonal gradient |
| Sierpiński carpet | Recursive square holes |
| Quadtree circles | Noise-driven quadtree with circles in the leaves |

**More fractals:** Lévy C curve, Gosper flowsnake, Sierpiński arrowhead, Quadratic Koch island, Peano curve, Vicsek fractal, T-square, Apollonian gasket, N-flake (chaos game), Mandelbrot set and Julia set.

### Fractal lab (endless fractals)

The **Fractal lab** patterns generate a new fractal for every seed, so **↺ Regenerate** gives a practically unlimited supply:

| Pattern | What it generates |
|---|---|
| Random IFS fractal | Chaos-game attractors from random affine maps: n-flakes, spirals and free-form shapes |
| Fractal flame | Random affine maps combined with non-linear variations (swirl, spherical, horseshoe, …), tone-mapped by density |
| Random L-system | Random rewriting rules: edge-replacement curves, branching plants and dragon-like curves |
| Julia explorer | Julia sets with adjustable *c*; Regenerate picks a new *c* near the Mandelbrot set's main cardioid |
| Mandelbrot explorer | Zooms into interesting regions of the Mandelbrot set |
| Custom L-system | Your own axiom, rules, angle and iterations, plus twelve classic presets (Koch, dragon, Hilbert, Gosper, plant, …) |

When a lab pattern is selected, the **Fractal lab** panel adds symmetry (1–12-fold), a mirror/kaleidoscope switch, zoom, rotation, shift, weight/contrast and solid fill. You can also move the background directly on the preview: **drag** to move it, **scroll or pinch** to zoom in on the point under the cursor (10 % to 100 000 %), and **double-click** to reset the view. Dragging and zooming update the Zoom / Shift sliders. **✎ Edit this L-system** copies a random L-system's rules into the custom editor. All lab settings are part of share codes, share links and saved versions, so any fractal can be shared exactly. **Export PNG** renders pixel-based fractals at full resolution.

**Density** controls how many elements fill the page (sparse → dense).  
**Randomness** controls how much variation there is in size, position, and rotation (uniform → wild).  
**↺ Regenerate** picks a new random arrangement while keeping all other settings the same.

### Color

| Control | What it does |
|---|---|
| **REPLICATION color** | First R and the word REPLICATION. Auto switches between black and white for contrast. |
| **RESEARCH color** | Second R, the word RESEARCH and the pattern. Pick from swatches or enter any hex value. |
| **Background color** | White, black, the RESEARCH color, or a fully custom color |
| **More color options** | Give RESEARCH in the logo a different color from the pattern, and set the issue label color |

**Pattern opacity** now sits in the Pattern section.

**Tip:** Each year's cover should use a different accent color. The pattern and color together are what make issues visually distinct on a shelf or in a TOC.

### Export / Resolution

Choose an export size before downloading. The canvas redraws at the new resolution immediately so you can check how the cover looks.

| Preset | Size | Use for |
|---|---|---|
| A4 print — 250 dpi | 2100 × 2970 px | Print-quality archival copy |
| A4 72 dpi | 1748 × 2480 px | Screen use, lighter file size |
| **OJS default** | **800 × 1200 px** | **Recommended for OJS upload** |
| OJS thumbnail | 500 × 700 px | OJS issue thumbnail |
| A4 150 dpi | 1240 × 1754 px | Mid-quality print |
| A4 300 dpi | 3508 × 4961 px | High-resolution print |

You can also enter a custom width and height and click **Apply custom size**.

Click **⬇ Export PNG** to download. The filename includes the resolution (e.g. `replication-research-cover-800x1200.png`).

---

## Uploading to OJS

1. Log in to the OJS editorial backend.
2. Go to **Issues** → edit the relevant issue → **Cover Image**.
3. Upload the exported PNG (800 × 1200 px recommended).
4. Save the issue.

OJS displays the cover on the issue archive page and in the table of contents.

---

## Year-to-year workflow

Click **☆ Add to gallery** above the preview or the star on any gallery cover to save a snapshot in this browser, including any uploaded image. Open **My gallery** to edit a snapshot. Star the edited design to keep both versions. Click a filled star to remove that cover from My gallery. Clearing site data removes saved covers, so export covers you want to archive.

To keep covers consistent across years, follow these steps.

1. Note down the accent color hex value and pattern name for each year's cover (a simple spreadsheet works well).
2. For the new issue, pick a color and pattern that haven't been used before.
3. Click Regenerate a few times and screenshot or export candidates before settling on one.
4. Export at OJS default resolution and archive a copy at A4 300 dpi for print.

---

## Technical notes

- **Single file.** `r2i2.html` has no external dependencies beyond Google Fonts (loaded on first open). It can be hosted as a GitHub Pages site by placing the file in any repository with Pages enabled, or opened directly from your computer.
- **No data is sent anywhere.** Everything runs locally in the browser. Uploaded images never leave your machine.
- **CORS note.** The journal logo is fetched automatically from the OJS server. If your browser blocks this (e.g. when opening the file from a local path rather than a web server), the logo will fall back to a drawn version. Simply drag and drop the logo PNG onto the upload zone to restore it.
- **Browser support.** Chrome 90+, Firefox 88+, Edge 90+, Safari 15+. Internet Explorer is not supported.
