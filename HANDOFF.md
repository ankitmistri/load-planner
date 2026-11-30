# HANDOFF – Vinod Mistri's Load Planner (Gokul Agri International, logistics)

## Goal
A single-file browser tool for a logistics executive at Gokul Agri International (edible oil). The tool:
- takes the sales team's **Dispatch Order (DO)** as Excel, or as a photo / screenshot,
- verifies the DO gross weight against the **QC standard gross weight** list,
- picks the best **truck combination** (open-body 22/25/27/30 ft trucks, overload allowance, height limit, tins at the bottom),
- shows a **3D stacking view**,
- exports a **per-truck delivery order** in the commercial team's own Excel format.

User = the logistics executive (named Vinod Mistri in the tool). Keep it a static page, free to host (GitHub Pages chosen).

## Files (this folder)
- `Vinod Mistri Load Planner.html` – THE app (single file, ~2100 lines, HTML + CSS + JS, no build step). Edit this one.
- `github-pages-site/index.html` – identical copy for GitHub Pages. **Re-copy after every change**: `cp "Vinod Mistri Load Planner.html" github-pages-site/index.html`.
- User's reference files are in `C:\Users\Petpooja-199\Downloads\`:
  - `DO 495 AND 496 DELHI AND JAMMU DEPOT.xlsx` – DO layout A: SR. #, Date, Bill To Party, Shift to Party, Delivery At, Depot/Party, Material, Commodity, STO, Rate ("mic"), QTY, Gross WT (MT).
  - `QC NEW Std  GROSS Weight 2025 OK.xlsx` – 131 items; name, NETT QTY, STANDARD GROSS WEIGHT (grams), packing weights. **No material codes, no sizes.**
  - `NEW CARTON SOECIFICTION 2026.xlsx` – carton sizes "LxWxH(±2)" mm, sections General / 5PLY / Army / Tender / 22 BF, status OK / N/A. Tin = 242×242×330.
  - `SID DO 44 ( GAIL - RAJKOT ).xlsx` – the commercial team's delivery order format (template). B8 label is now "MARKETNG D0 :".
  - A second DO layout B (DO 479 ANAND .xls; deleted since): BILLING, DELY. AT, DEPOT/PARTY, COMMODITY, STO, QTY, GROSS WEIGHT, RATE (numeric). **No material code.**

## Current progress (all done, tested in the in-app browser)
- **Tabs:** Plan dispatch · Quick calculator · Products & weights · Trucks & freight · Settings & backup.
- **Storage:** everything persists in `localStorage` key `gal-load-planner-v1` (object `M`, `ver: 4`, with a `migrate()` function). Theme key: `gal-theme`. Backup / restore JSON is in Settings.
- **Loading files**
  - Any upload box takes many files at once. `readFiles()` → `classifyWorkbook()` decides what each file is: QC list (`parseStd`), carton spec (`parseSpec`), delivery order template (has MARKETNG/MRKTNG + COMMODITY + TRUCK #), DO (`parseAOA`, both layouts), or image (OCR).
  - Standing files are loaded in Settings → "Standing files". The Plan page takes DOs only.
- **Weight check**
  - DO items are matched to QC names with `feat()` / `bestStd()` (oil type + pack + container + brand words); the matches are editable.
  - Std kg/unit and Std MT are editable. An item that isn't in the QC list can be given a manual kg, which adds it to the list (`custom:true`).
  - Each line has a Verified tick (`lineVer`, kept only until the page reloads). "Ask sales" message is copied to the clipboard.
  - Std MT is shown first in the KPI tiles.
- **Sizes:** `bestSpec()` matches each product to a carton spec row; `sizeSource()` explains where a size came from. Size source is `dimSrc`: spec / manual / est.
- **Truck planning**
  - `combos()` enumerates truck sets; `allocate()` splits the load (tins first); `balanceHeight()` evens out stack height using the ratio to each truck's own height `tH(t)`.
  - Suggestions: "All in one truck" / "Lowest trucks" (`suggestHTML`).
  - "Build my own truck combination" (`myCombo`, `comboTrucks`): per row count / length / width / payload / height.
  - A max load height can be set per truck type, per truck card, per combination row, or for a given vehicle.
  - Truck capacity "Verified" flag per truck type.
  - "Vehicle given by transporter" per truck card (`givenTruck`, `compareHTML`): planned vs given table, spread / compact loading, move or cancel another truck.
- **3D (three.js r128 from jsdelivr)**
  - `packTruck()` uses a 10 mm heightmap with exact mm box positions; `packCached`.
  - Viewer controls: vehicle / style picker plus "Use this vehicle" (`VS`, `drawViewer`, `finalizeViewer`); hover tooltip and click-to-select with size, weight, position and size source.
- **Quick calculator**
  - One-click carton buttons from the spec, with kg = the most common QC weight for that pack (Army / Tender / old packs excluded) – `specKg`.
  - A Location column per row; each location is planned separately (`calcPlans`, `calcCtx`, `calcAlt`).
  - "Copy items from loaded DO(s)" keeps the location and source DO.
- **Delivery order export (ExcelJS 4.4.0 from cdnjs)**
  - One sheet per truck. With the template uploaded: `buildDOFromTemplate` / `fillTemplateSheet` find cells by label text, grow or shrink the item rows, re-merge BILL TO / DELIVERY AT / DEPOT, and fix the totals formulas and print area. Without it, the built-in copy of the format is used.
  - Marketing DO no.: `495`, or `495/1, 495/2…` when split across trucks (`doNumberFor`).
  - Person and mobile come from the DO's Bill To (`contactOf`); blank if missing. Rate only when the DO has a number.
- **DO from image:** Tesseract.js 5.1.1 (jsdelivr), runs in the browser. `prepImage` (upscale, grey, contrast) → `parseDoText` → editable review card (`imgReview`, `imgReviewHTML`) → "Add these DOs" merges them into the loaded orders. Ctrl+V paste is supported.
- **UI:** redesigned (navy header, icon tabs, light/dark toggle, KPI tiles); mobile-checked at 375 px with no horizontal scroll; the 3D camera steps back on narrow screens.
- **Hosting:** user chose GitHub Pages. The `gh` CLI is NOT installed, so the user uploads `index.html` by hand (public repo `load-planner`, Settings → Pages → main / root). **Live link not received or checked yet.**

## What worked
- Testing: serve the session folder with `.claude/launch.json` (`python -m http.server 8765`), copy the user's Excel files into `_test/`, and drive the page through `window.GAL` hooks plus DataTransfer drop events. Delete `.claude` and `_test` afterwards and clear localStorage.
- Serving a folder outside the session folder (the temp dir) via `preview_start` was **blocked** by the permission classifier – use the session folder.
- Read `.xls` in Python with `pip install --target ./pylib xlrd` in the scratchpad.
- ExcelJS sheet copy across workbooks: `nws.model = model` only keeps merges if you also set `model.mergeCells = model.merges`.
- Fuzzy name matching on features (oil / pack / container / brand) rather than plain string similarity.

## What didn't work / pitfalls
- 20 mm packing grid with ceil() made 242 mm tins take 260 mm of floor → fixed with exact-mm steps and `round()` on a 10 mm grid. Mixed carton sizes can still overlap up to ~10 mm visually.
- `defaultDims` estimates (old tin 240×240×340) were wrong – always prefer the carton spec. 4×4 kg jar and 6×2 L jar are NOT in the spec (still estimates). The spec's "2x8ltr jar" is assumed to equal the 8×2 L jar.
- Bottles without a shape in the name are matched to Square (marked auto-matched).
- OCR tested only on a computer-drawn DO image; real phone photos are untested. Glued numbers and misread digits (6→8) happen – that's why the review table exists.
- Don't re-render on every keystroke; use the setTimeout + refocus pattern already in the change handlers.
- localStorage is per site: the live site needs the standing files loaded again (or a backup restored).

## Next steps
1. Get the user's github.io link and check it live: Excel load, 3D (three.js CDN), export download, OCR (Tesseract downloads worker and lang data from jsdelivr).
2. After any change: re-copy to `github-pages-site/index.html` and tell the user to upload it again (Add file → Upload files, same name).
3. Optional follow-ups offered but not done:
   - auto-numbering of the LOGISTICS DO no. per truck,
   - "mic" rate shown as text (currently left blank),
   - tune OCR on a real DO photo,
   - real sizes for the 4×4 kg and 6×2 L jars.
4. Session folder warning: this work lives in a temporary folder the app made for this session. Move it to a permanent folder (e.g. Documents) so it isn't lost.
