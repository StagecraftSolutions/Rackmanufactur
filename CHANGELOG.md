# Changelog

## 2026-12-31 – Full-extension drawers

- **Adam Hall drawers look and move like the real ones:** the housing is an upside-down U, open at the bottom and rear, and the tray slides out on ball-bearing runners. Full-extension models come out completely, so an inlay is fully visible; the 1 U Eco model stops at three quarters.
- Small latch with the lock next to it, 1 U with a grip edge, in 3D and in the front view.
- Shape, travel and front come from the Library (`body`, `travel`, `front` in the drawer data). Without them drawers look as before.

## 2026-12-31 – Undo and redo

- **Undo and redo** with the two arrows above the rack or Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z (also Ctrl+Y). Covers adding, moving, deleting and wiring in the front, rear, side and 3D view, devices in shelves and drawers, hand-laid cable routes, custom connector panels, case and project details.
- A short message names what was taken back; the affected module is selected and brought into view.
- Up to 100 steps per project, until the page is reloaded or another project is opened. Typing in one field counts as one step. Data taken over from the Stagecraft Library is not undone.

## 2026-12-30 – Shared source for the look

- Colours and type are taken from StageCraft as a generated block instead of being typed in twice; nothing looks different.
- The legal pages (Impressum, Datenschutz) now use the same colours as the app.
- New check `node scripts/look.mjs` (also in CI) reports new own colours, fonts, font sizes and corner radii.

## 2026-12-30 – Free arrangement of devices

- **Devices in a free rack shelf can be placed anywhere inside it:** drag them in 3D across the shelf floor (also in depth), turn them (R / Shift+R, buttons or an angle) and put them on top of each other. Shift-drag (or dragging in a level view) changes the height.
- **Devices can be taken out of the shelf** and placed freely in the case ("Loose in case"), and put back into a shelf. Cables stay connected.
- Next to the view, position, turn, what a device rests on and the height above it can be typed in. Front, rear and side view show the same arrangement.
- Warnings for overlaps and devices sticking out; the build notes list stacked and loose devices to be fixed with double-sided hook-and-loop tape.
- Grid shelves (Blackmagic) and rack kits keep their fixed positions.

## 2026-12-30 – ProCase cases in 3D

- **The 3D view shows the ProCase cases as real cases:** QSD-Rack 2.0 with aluminium profiles, recessed handles, sliding doors, the rubber-mounted inner cage and blue-wheel castors; Pro rack modules with rounded side walls, lids and (560 mm) the castor board 1355RB2.
- Switches in the 3D view: case solid / see-through / off, castors, front and rear door or lid. A slider moves the rear rail within the case's adjustment range.
- Dimensions come from the Stagecraft Library (`cases.*.body`); other cases are still drawn as a see-through shell.

## 2026-12-30 – Interface in the look of StageCraft

- **Colours, type and controls of the whole app follow StageCraft** (light and dark): white cards with fine lines, IBM Plex Sans for headings and figures, blue primary buttons, selected views and steps in soft blue. The wordmark with the yellow and black stripe stays.
- Drawings of racks, panels and devices, label strips and exports are unchanged. `--f-display` and `--f-mono` are now meant for drawings; interface styles use the colour tokens in `:root`.
- On phones all steps fit next to each other.
- **Device browser:** the list shows rack units, depth and weight instead of price and "in the rack".
- **Editor:** the dots of the ports and the cables only show while "Ports and cables" is ticked; it is off at the start. Highlighting a cable in the list ticks it.

## 2026-12-30 – One editor for fitting and wiring, also in 3D

- **Configurator and wiring are one step now ("Editor")** with the views front, rear, side and 3D. Every view can add, move and connect; ports and cables can be hidden.
- **3D is an editor:** click a free slot to add, click a module and drag it to another rack unit or, seen from the side, to the other rail (with a preview of the target), tap two ports to connect them.
- **Rear view:** front-mounted modules can be selected and moved from behind; new rear modules are added at the rails. **Side view:** free slots at both rails, ports and cables; ports in one line of sight share a dot with a number and open a list.
- The 3D viewer (`v3Events`: navigation, picking, dragging) is separate from the rack logic (`RACK3`), so other planners can use it.
- Saved projects keep working: the format is unchanged, projects saved in the old step 3 open in the editor. The overview is step 3 in the navigation.

## 2026-12-30 – Device browser with folders

- **Adding devices works like choosing from the inventory in StageCraft:** the tab "Devices" shows the folders of the Stagecraft Library (area › category, with counts) on the left, search and device list with front view, size, price and "in the rack" on the right. Pick several devices with a quantity, across folders and searches, and add them together with "Add" or Enter.
- The first device goes to the chosen rack unit, further ones into the next free gaps; devices without rack ears share a matching shelf or rack kit. A free slot in a shelf only lists devices that fit there.
- The popup uses the colours and type of StageCraft (light and dark); the folder tree looks like the one of the Stagecraft Library, with an icon per area and a guide line for subfolders.
- A click on a device row selects it and puts the cursor into the quantity. On phones a button "Folder: …" opens the tree in place of the list.
- The loader also reads `rackmanufaktur/catalog.json` (category tree). Library states without it show the device groups as folders. An older browser cache still starts the app offline and is renewed once online.

## 2026-12-30 – Device views closer to the originals

- **Connectors on devices are rear-mounted:** no flange on top of the panel, only cut-out and screws; in 3D almost flush. Views of patch panels keep the front flange (`fm` on the element).
- Chassis finishes (anthracite, slate, silver) for front plate and 3D body; oblong rack slots; chrome handles; hex-mesh sheets; screw terminals.
- Realistic drawing for combo, speakON, powerCON, DIN, USB, optical, D-Sub, push buttons and displays.

## 2026-12-01 – 3D connectors from the library

- **Panel connectors as 3D bodies:** the 3D view (step 3) now draws every panel connector from the library's body dimensions (`b3d`, from manufacturer drawings): flange and front protrusion, body behind the panel and, for plugged connectors, the rear socket – round or rectangular, also for rear-mounted panels. Connectors without dimensions get a light placeholder body.
- **Cables start at the real end of the connector** (end of solder cups, terminals or rear socket) instead of a fixed 22 mm behind the panel; the bodies are obstacles for cable routing.
- Existing projects show the bodies after updating the library version in the project.

## 2026-12-01 – Requests to Rack Manufaktur

- **"Send request …"** in the overview: panels as kit or assembled, requested devices and the new rack services **"Assemble rack"** and **"Wire rack"** go to the order page of TD Solutions (`order.stagecraft.solutions`). A dialog shows what is transferred (project file without "client" and "note", requests, BOM, cable list, DXF of requested custom panels) and asks for consent; contact details are entered only on the order page. If the endpoint cannot be reached, the dialog says so and suggests saving the project file.
- Open request format **`rackmanufaktur-request` v1** in [docs/request-v1.md](docs/request-v1.md); the endpoint is a separate private program. `?order=<url>` points the configurator to another endpoint (`?order=default` resets).
- Privacy policy: new section on the request; the open-source site is run privately by Marcel Seerig (imprint and privacy policy adjusted). CSP in `.htaccess` allows `order.stagecraft.solutions`.

## 2026-11-30 – Step 4 becomes "Overview"

- **"Order & build" is now "Overview"** – the page for building the rack yourself:
  - Finished **front, rear and side view** without selection frames, plus sign or SYSBOXX pencil (also fixes the blue frame of the selected module in the old overview).
  - **Modules by panel**, top to bottom: cropped view, parts with shop links, connectors with their rear connection from the library (soldered, screwed, plugged …, mains connectors marked 230/400 V), number of cables, DXF and 1:1 drill template for custom panels, label PDF for label panels.
  - Per connector panel (D panel, custom panel, SYSBOXX): **build yourself / request kit / request assembled** (price on request). Requested panels leave the sourcing list.
  - **Case**, **devices by mounting location** (in the rack, in a shelf or kit, own items) with **procure yourself / request / owned**, **cables and small parts**, **request** summary.
  - **Sourcing** per supplier with links (product page or search at Thomann, Music Store, Sommer Cable, ProCase).
  - **Build notes in chronological phases:** order → build panels → prepare case → shelves and drawers → mount devices → wire → label → test. New: SYSBOXX assembly, connector rear connections per panel, case preparation, device mounting, electrical test by a qualified electrician (DIN VDE 0701-0702 / DGUV regulation 3) for mains panels, function test. The project PDF uses the same phases.
  - Full bill of materials, cable list and device connectors as collapsible sections.
- Fix: a new project had no wire list, which broke the build notes.

## 2026-11-30 – License: AGPL-3.0

- **The configurator is now licensed under the GNU Affero General Public License v3.0** (was MIT). Free to use and change, also for building racks for your own company; whoever runs a modified version as a website must publish its source code. Services that only talk to the app through an interface (e.g. an order endpoint) are not covered.
- Versions up to and including commit `e7540b8` stay available under the MIT License.
- New file `NOTICE` (copyright, third-party licenses); footer links the license next to the source code and the exact commit.

## 2026-11-27 – Wiring: 3D view with routed cables (experimental)

- **3D view** in step 3 next to front, side and rear view (three.js r149, local in `public/assets/vendor/`). Every rack item becomes a body: front plate with the front view as texture, housing up to the mounting depth with the rear view as texture on its back; shelves show their devices as separate bodies. The case is drawn semi-transparent and can be hidden.
- **Navigation like Fusion 360:** left drag orbits, right or middle drag pans (Shift + middle orbits), the wheel zooms towards the pointer, double-click fits everything, a view cube (front, back, left, right, top, bottom) and "Home" / "All" buttons.
- **Ports** sit on the front or rear plane of their item (panel connectors on the solder side behind the panel); tapping two ports connects them, as in 2D. Hover names ports and cables.
- **Cable routing:** A* on a 10 mm grid through the free space of the case – devices, panels, rails and case walls are obstacles, brush panels let cables through. Bends cost extra, routes along surfaces and next to existing cables are cheaper (bundles). Routed cables are drawn as tubes with rounded bends in the check colour; without a route a dashed red line and a hint appear. The route length is shown in the cable list ("3D cable route").
- Collisions from the side view and items that stick out of the case are tinted red.

## 2026-11-27 – Panel editor: grid, text, smart guides, DXF

- **Grid:** in the custom connector panel editor the grid can be switched on (1 / 2 / 2.5 / 5 / 10 mm, origin at the panel centre or top left). With the grid on, item centres snap to it. The settings are kept in the browser.
- **Text:** labels with six open fonts (Barlow, Barlow Condensed, IBM Plex Sans, IBM Plex Mono, Roboto Slab, Allerta Stencil), bold, height as cap height in mm, multi-line with left/centre/right alignment. "Text above" puts a label over the selected connector. Texts are drawn as outlines (opentype.js, fonts in `public/assets/engrave/`, WOFF, OFL) – the same outlines appear in the editor, the rack view, the drill template PDF and the DXF. Warnings when a text extends beyond the usable area or lies under a connector flange.
- **Smart guides:** while dragging, items snap to edges and centres of other items, to the panel centre, to the mirrored position of another item and to equal spacing in the row. Pink lines show what the item aligns to; equal gaps show their dimension. Shift = fine move without snapping.
- **DXF export (R12, mm):** "DXF cutouts + text" with layers PANEL (outline and ear slots, reference), CUT (cutouts and holes) and ENGRAVE (text outlines); "DXF text only (engraving)" as a separate file for the laser, with the panel outline as reference.

## 2026-11-21 – SFTP upload removed

- The public instance now runs as a Docker container on TD Media's own server; the SFTP upload to the old web space is gone.
- Removed: `scripts/deploy.sh`, `scripts/deploy-setup.sh`, `.env.example`, `redirect/td-media-rackwerk/`. The redirect from td-media.eu/rackwerk and the upload script moved to the td-media.eu website repository.

## 2026-11-21 – Library from a local folder

- **Fully local use again:** in the Library window (or on the start screen without data) **Choose library folder …** takes a Git checkout of the Stagecraft Library. The app reads `data/` and converts it with the Library's own export code from that folder (`scripts/lib/rackmanufaktur.mjs`, `io.mjs`) – no build, no server, no internet. A folder with the built API (`rackmanufaktur/*.json`) works too. Same result as the online API (checked for all six files).
- Chrome/Edge keep the folder (read only; "Allow folder" after a reload when the browser asks), "Read folder again" picks up `git pull` and own edits (content signature, commit read from `.git`); Firefox/Safari read the folder once per choice. **Use the online library** switches back.
- `.htaccess`: `script-src … blob:` so the export code from the folder can run as a module on the hosted instance. Privacy policy: the local folder is only read in the browser.
- Needs a Library state with `scripts/lib/io.mjs` (export code without Node imports).

## 2026-11-21 – Product data only from the Stagecraft Library

- **`public/index.html` has no built-in product database any more.** Devices, scale views, connectors, SYSBOXX, rack parts and weights are loaded from the official open API `https://library.stagecraft.solutions/api/v1/rackmanufaktur/*.json` (what was `local.html` is now the app). The catalog is cached in IndexedDB, every project keeps a snapshot of the data it uses (`lib`), newer library states are taken over on click.
- Removed from the repository: `data/devices.json`, `devices.csv`, `views.json`, `connectors.json`, `parts.json`, `sysboxx.json`, `weights.json`, `weight-catalog.csv`, the scale views defined in the code (Teranex Mini, MA nodes, ATEM, HyperDeck, Shure …; all identical in the library), `scripts/data.mjs`, `build-local.mjs`, `weight-catalog.mjs`, `manufacturers.mjs`, `scripts/local/`, `public/local.html`, `docs/manufacturers.md`, `docs/adding-items.md`, `docs/ai-workflow.md`. `docs/data-sources.md` and `docs/manufacturers-excluded.md` moved to the Library.
- Before the removal the library export was compared with the local data: devices, views, connectors, SYSBOXX, weights and parts were identical (only the key order differed).
- **Translations:** new `scripts/i18n.mjs import|check` writes the dictionary block; `scripts/i18n-extract.mjs` reads catalog texts from the library API.
- Fix: the device field `id` (added by the app) no longer shows every device of an older snapshot as "newer in the library".
- `.htaccess`: the Content-Security-Policy allows `connect-src https://library.stagecraft.solutions`. Privacy policy mentions the library requests and the catalog cache.

## 2026-11-21 – Rack parts as data

- **Cases, connector panels, blank/vent panels and other parts, shelves and kits, drawers, accessories and the rear rail** moved from the code into `data/parts.json` (same format as the Stagecraft Library's `api/v1/rackmanufaktur/parts.json`). `node scripts/data.mjs import` validates it (required fields, height lists match the tables per height, drawers point to existing parts, shelf modes, rail types) and writes the block `DATA:PARTS`; the app builds `PANELS`, `ART`, `SHELVES`, `DRAWERS`, `CASES`, `ACC_DEFAULT` and `RAIL_REAR` from it. Values per height (case part numbers, prices, outer dimensions, usable depth, drawer parts) are tables per U. The input form for an own case stays in the code.
- No change in behaviour: every case and height, the example projects, BOM, orders and build notes give the same output as before. Only ProCase part numbers for heights that are not sold (never selectable) are no longer made up.
- **Local variant:** `local.html` also loads `parts.json` from the library, caches it and stores it in the project snapshot. A changed case price or part number in the library no longer changes a project by itself; it appears in the Library window (Cases, Panels and parts, Shelves and kits, Drawers, Accessories, Rear rail) and is taken over on click.
- `scripts/i18n-extract.mjs` no longer lists texts that a translated pattern with `{0}` already covers (e.g. case dimensions per height).

## 2026-11-21 – Local variant with the Stagecraft Library

- **New `public/local.html`:** the app without a built-in product database. Devices, views, connectors, SYSBOXX and weights are loaded from library.stagecraft.solutions (`api/v1/rackmanufaktur/*.json`) and cached in the browser; without a cache and without a connection the open project starts from its own data.
- **Project snapshot:** each project stores the data it uses (`lib` in the project file: devices, views, connectors, SYSBOXX, weights) and always draws it – offline work keeps going and projects do not change on their own.
- **Updates on click:** a newer device state or a new/changed view shows a ↻ icon on the rack ear (like the SYSBOXX pencil) and a note in the inspector. The "Library" chip in the header shows online/offline and the number of updates; its window lists them and takes over one or all.
- Generated by `scripts/build-local.mjs` (sources in `scripts/local/`), also run by `node scripts/data.mjs import`. `public/index.html` is unchanged.

## 2026-11-21 – Move to Stagecraft Solutions

- Repository moved to **github.com/StagecraftSolutions/Rackmanufactur**, live instance now at **rack.stagecraft.solutions**. Footer source and commit links, README and the AI workflow doc point to the new addresses.
- The old address td-media.eu/rackwerk gets a permanent redirect (301, path and #hash kept) from `redirect/td-media-rackwerk/` (`.htaccess` plus `index.html` fallback).
- `scripts/deploy.sh --dir DIR` uploads another folder instead of `public/` (no site checks), used for the redirect.

## 2026-11-20 – Version 31 · Sommer Cable SYSBOXX

- **New module SYSBOXX (Sommer Cable housing system):** 19″ housing kit in 2, 4, 6 or 8 U and 80 or 140 mm depth (SYG12-0x-xx). Every 2 U hold one row of 12 width units (1 WU = 35.6 mm, 12 WU = 19″). Rows are filled with front plates from the Sommer catalogue: blank plates, D-hole plates (1×, 2×, 2× rotated, 8×, 10× D, connectors chosen from the connector database like in a D panel), fitted connector modules (XLR 8×/4+4, HDMI, DisplayPort, USB, powerCON TRUE1, RCA, speakON, Schuko) and plates with cutouts (TRUE1, Keystone, CEE, LK37, speakON …, connector not included).
- Plates are added in the inspector or with + in a free area of the view, moved left/right or to another row, duplicated and removed; clicking a plate or a D hole in the view selects it. Free WU at the end of a row are filled with the fewest blank plates, drawn as such and listed in the parts list.
- Parts list: housing kit, a connecting profile SYPV-12 with 2 thread strips per additional row (marked "check"), all plates, D connectors, M2.5 plate screws (S-M2510, count from the catalogue). Prices incl. VAT from sommercable.com (11/2026), supplier "Sommer Cable".
- **Edit mode with the pencil** at the top right of the SYSBOXX: while it is on, rack items cannot be dragged (or moved with Alt+↑/↓) and other items are locked. Inside the box, plates are dragged to reorder them (also into another row, refused when the row is full), a fitted hole is dragged onto another hole to swap connectors, and connectors are dragged from the palette onto a hole or cutout. Finish with the pencil, the inspector button or Esc.
- **Cutout plates can be fitted like D plates:** CEE (16/32 A), Harting (new plate SYFB25-MP16-24 for Han 16B), LK37/LKA25, Schuko, speakON and powerCON TRUE1 cutouts take a connector from the connector database (only types that fit the cutout); the connector is drawn in the view and listed in the parts list. Empty cutouts stay "connector not included".
- **Harting Han 6B and Han 10B** as new connector types (female/male, Han E 6 / Han E 10 inserts in bulkhead housings 09 30 006 0301 / 09 30 010 0301) with footprints from the Harting Han B catalogue (6B: flange 80 × 43, cutout 48 × 35, holes 70 × 32; 10B: flange 93 × 43, cutout 60 × 35, holes 83 × 32; Ø 4.4). They can be used in custom connector panels and in the new SYSBOXX plates SYFB23-MP06 (3 WU, Han 6B) and SYFB24-MP06-10 (4 WU, Han 6B or 10B). The Han glyph is drawn per size (contact count, hole pattern, cutout).
- **SYSBOXX colours:** fitted front plates are black, only free spaces (automatic blank plates) stay grey; the profiles at the top, bottom and between rows and the joints between plates are dark too (no light lines).
- Front, rear (mirrored, connector bodies) and side view with housing depth. Data in `data/sysboxx.json`, written into the app by `node scripts/data.mjs import` (validated). Hole and connector positions are estimated from the catalogue drawings.

## 2026-11-20 – Version 30 · d&b complete, new connector types

- **Scale views for all d&b devices** (status "not checked yet"): 10D, 30D, 40D, D20, 5D, DS10, DS20, DS100, DS100M from the vector dimension drawings in the d&b datasheets (front) and the d&b product photos (rear); D90, D25, 25D, 5DM, DS110, DS22, DN1, DN2 and the touring-rack panels Z5338, Z5566, Z5577, Z5578, Z5604, Z5610 from d&b drawings/photos. Every view checked by overlay against its source.
- **New d&b devices:** D90, D25, 25D, 5DM (Milan), DS110, DS22, switches DN1 and DN2, touring-rack panels (mains distributor/LS panels with LKA25, I/O panels). New **d&b rack kit** for two half-width devices (5D, 5DM, DN1); the 5D is now a half-width device.
- **Device data corrected:** DS10/DS20 connectors are on the front; 40D has 2× RJ45 (Milan), not etherCON; D20 has 6× NL4 + NL8; DS100M/DS110 with MADI/word clock BNC and USB; network ports labelled Dante, Milan or Ethernet (control); NLT8 on D40/D80.
- **New connector types** with their own symbols in mm, centred on the drill pattern (for later drill/mill output): Harting Han 16B/Han E 16 (female/male), multipin LKA25 and LK37, CEE 32/63/125 A 5-pin, CEE 16/32 A 4-pin (motor), Powerlock (L1–L3, N, PE in conductor colours), cPot (equipotential bonding), speakON NL8/NLT8. CEE pins and socket holes follow the IEC 60309-2 plug face (PE at 6 h). New parts in the connector database with flange, cutout and holes from manufacturer drawings: Mennekes 1252A/1688/1461/1983/1387ZA, PCE 325-6/625-6, Mennekes 1797, Harting 09 30 016 0302 + Han E 16 inserts, HICON LK25/LK37, Veam Powerlock NPS, Neutrik NLT8MPXX and CP-PMA.
- **Dimmers with Harting:** Botex DPX-620 III (now Harting output, DMX 3-pin, 0–10 V), Botex CHC-8 (Harting and CEE 16 A 4-pin motor outputs), new Botex DPX-1210H NET and LSC GenVI (2× Han 16E).
- Review editor: centre marker of CEE sockets fixed; NL4, NL8 and the new connector types can be placed.

## 2026-11-19 – Version 29 · Label strip in original size

- **Label strip Adam Hall 872205 LBL** now 430 × 20 mm (was 440 × 15 mm). Projects with the old default sizes (440 × 15 or 430 × 17 mm) are updated on load; manually entered sizes stay.
- **Label PDF 1:1 on A4:** print scaling set to "None" (actual size) in the PDF, 100 mm control dimension on page 1. The strip is split in two parts of 215 mm at the cell boundary nearest the middle.
- Edge cells cut by the strip end (12 × 36.38 mm D pitch is wider than 430 mm): text is fitted to the visible width; the "wider than the strip" warning only appears when an edge cell loses more than a quarter.
- Rack view draws the strip at its full height (no longer capped at 19.2 mm).

## 2026-11-18 – Version 28 · d&b D80 and D40 views

- Scale views for d&b D80 and D40 drawn from the manufacturer product images (front and rear, status "not checked yet"); connector lists corrected from the images (D40: six speakON incl. A/B and C/D mix outputs, two etherCON, inputs/links/AES3 on XLR).

## 2026-11-18 – Version 27 · Stepless placement

- **Stepless placement:** new case option next to height and depth, offered for cases with rails without hole pattern (ProCase Pro rack modules with RSS rail, Thon racks with aluminium rails, custom cases). When on, modules no longer snap to the 0.5 U grid: drag, Alt+↑/↓ and the ↑/↓ buttons move in 1 mm steps (Alt+Shift: 10 mm), the inspector shows "from top edge (mm)". Positions on the grid stay exact. Turning it off snaps all modules back to the 0.5 U grid. Saved in the project file (`case.free`).

## 2026-11-17 – Version 26 · Views from product photos, safer project files

- **14 scale views drawn from product photos** (status "not checked yet", like the WING RACK): Behringer X32 RACK, Eurolite SB-1100B, dBTechnologies RDNet Control 8, Botex DPX-620 III (front), Botex CHC-8, Botex PSA 16PT2-TR1, Stairville DMX Splitter 4 MKIII, the t.amp Quadro 500 DSP, Showtec PSA-32A12S, RF Venue DISTRO4, Blackmagic SmartView Duo, ATEM 2 M/E Production Studio 4K, APC Smart-UPS C 1000 (front from an angled photo), Web Presenter HD (taken over from its successor Streaming Encoder HD). These devices are no longer placeholders.
- Connector lists corrected from the photos (e.g. DMX splitter with 3- and 5-pin per port, CHC-8 with four CEE motor outputs, RDNet Control 8 with powerCON and XLR, DISTRO4 with four DC outputs).
- **Rotated elements:** view elements accept `rot` (degrees, around x/y) – used for circuit breakers mounted sideways (Botex DPX-620 III, PSA 16PT2-TR1); editable in the review editor.
- **Project files keep unknown devices:** a project opened in an app version that does not know a device no longer loses the device key – it is kept (`devKey` / `devsUnknown`), shown as a placeholder with a warning and restored automatically once the device exists.

## 2026-11-16 – Version 25 · Connector database, custom connector panels

- **Connector database** `data/connectors.json` (23 types, 37 parts): each connector has a type, supplier/part, price and a fit – D-size, in a drilled blank plate, or its own footprint (cutouts, screw holes). New parts: Amphenol XLR/DMX, Neutrik powerCON blue/white, TRUE1 Out D-size, etherCON Cat 6A, USB 3.0; for custom panels CEE 16 A socket/inlet (PCE), Schuko panel socket (Mennekes 11081), IEC C14 snap-in (Schurter 1061) – footprints from manufacturer data, cutout diameters marked "check dimensions".
- **Connector panel inspector:** holes as a compact grid; only the selected hole shows its properties – type, supplier/part, name/note, mounting from rear/front. The palette picks a type and keeps the supplier. Names appear in tooltips and the build notes.
- **Custom connector panels** (Add → Custom elements): steel blank panel 1–4 U, connectors placed freely in an editor (drag, 0.5 mm grid, arrow keys, x/y), cutouts shown, warnings for overlaps and the rack-ear zone. BOM with blank panel, connectors and M3 screws; build notes with a drill plan (coordinates and cutouts); drill template 1:1 as PDF. Saved in the project file.
- `scripts/data.mjs` validates and imports the connector database (data blocks `CTYPES`, `CON`).

## 2026-11-16 – Version 24 · Inventory devices

- **13 new rack devices** from TD Media's rack modules: Netgear GS724T, APC Smart-UPS C 1000 (2 U), Stairville DMX Splitter 4 MKIII, GLP PDP-2/S, Showtec PSA-32A12S, RF Venue DISTRO4, Blackmagic SmartView Duo, ATEM 2 M/E Production Studio 4K, Web Presenter HD, Botex CHC-8, the t.amp Quadro 500 DSP, Botex DPX-620 III (Harting), Botex PSA 16PT2-TR1 – with English connector descriptions, depth, weight and price where known. 8 new manufacturers (213 devices, 21 manufacturers).
- **8 generated scale views** (from data sheet values, not yet checked against photos); the rest are placeholders. Missing prices and weights of Midas DL16/DL32, X32 RACK, ULXD4D/ULXD4 and MX20 filled from the inventory list.
- speakON connectors (NL4/NL8) have their own symbol in the scale views.
- Fix: DIN rails in scale views (e.g. Eurolite SB-1100) were drawn as a broken DIN socket.
- Project names are no longer run through the translation in English mode (window title, project list, overview, PDF).
- Translation: sentences whose full stop was split off now find their dictionary entry.

## 2026-11-16 – Version 23 · Examples

- First visit: four more example projects in the project list besides the connector rack – Shure wireless rack (antenna distribution, Shure rack kit with front antennas, in-ear, BNC rear panel), lighting network (Swisson to scale, MA rack kit with front panel, DMX panel), Blackmagic video control (switcher, router, BMD shelf, short drawer, 2 U SDI rear panel) and FOH audio (WING RACK, DL16, d&b D20 as placeholder, label panel, speakON rear).
- Examples are marked in the project list and are only written to a project folder once edited.

## 2026-11-16 – Version 22 · Source and version reference

- Footer links the source code on GitHub and the deployed commit ("Version <sha> · <date>"); `scripts/deploy.sh` writes the revision into the uploaded page (`+` = uncommitted changes in `public/`).
- README points to the live instance at td-media.eu/rackwerk.

## 2026-11-16 – Version 21 · English and German, connector labels

- **Bilingual UI:** language switch DE/EN in the header (default from the browser language, saved per browser). In English mode a dictionary translates every rendered text, attributes, PDF and PNG exports; numbers and prices use the English format.
- **Connector function labels:** every connector in the scale views has an English label (field `l`, e.g. "SDI In 1", "Headphones", "Power In"), shown as a tooltip and editable in the review editor. 1,178 labels assigned automatically from the printed labels and the device data – to be reviewed.
- **Connector descriptions (`io`) in English** for all 200 devices.
- All scale views now live in `data/views.json` (authoritative over the views in the code).
- **Project language English:** documentation, file names, script names and messages. Renamed: `scripts/data.mjs` (was `daten.mjs`, options `--weights`, `--review`), `scripts/manufacturers.mjs`, `scripts/weight-catalog.mjs`, `data/devices.json`, `weights.json`, `views.json`, `devices.csv`, `weight-catalog.csv`, `docs/TASKS.md`, `adding-items.md`, `data-sources.md`, `manufacturers.md`, `ai-workflow.md`; data block markers `DATA:…`.
- New: `scripts/i18n-extract.mjs`, dictionary in `data/i18n/`.

## 2026-11-16 – Version 20 · Review views

- **Review editor:** choose a device, overlay a manufacturer image (local, not uploaded) semi-transparently and align it, correct elements by dragging, arrow keys or input, add new elements. Approval per front, rear and device data. Drafts stay in the browser; "Save all drafts" produces a review file for `node scripts/data.mjs import --review`.
- Entry via Projects → "Review device views", the device info box or `#pruefen=<device>`; device list with ✓ approved / ◐ view / ○ placeholder.
- Views from the JSON file take precedence over the views in the code.
- Weight catalog CSV in the repository (all 360 items with weight key).
- AI rules: capturing (AI) and approving (human) separated; first AI view ATEM 4 M/E Constellation 4K Plus (unchecked).

## 2026-11-16 – Version 19 · Placeholders, weights, new manufacturers

- **Placeholder view:** devices without a scale view look like "custom elements" – name, manufacturer, height or size and depth from the database, dashed outline, "PLACEHOLDER" mark. The schematic connector rendering was removed.
- **Swisson to scale** from datasheet drawings and manufacturer photos: XND-8R5, XND-4R5, XPD-28-5R, XES-8G, XES-2T6, XSP-5R, XSR-5R, XSP-5R-5R (front and rear), depths and weights confirmed.
- **MA rack kit:** per node "connectors to the front" with front panel MA 130285 (2Port) or 130282 (4Port) and adapter cable set; free half with blank panel 130281 in the BOM.
- **New manufacturers:** d&b audiotechnik (D80, D40, D20, 40D, 30D, 10D, 5D, DS10, DS20, DS100, DS100M with dimensions and weight), L-Acoustics (LA12X, LA7.16, LA7.16i, LA4X, LA2Xi, P1), Powersoft (X8, X4, X4L, T series, Quattrocanali, Duecanali), dBTechnologies (Control 8, AC26N, IA3204). Database now 200 devices.
- **Weight:** field `kg` for devices, weight table for all other items. Total weight in BOM, build notes, overview and PDF, with the number of items without weight. "Weight list (CSV)" in the build notes; weight can be entered for custom elements.
- **Product data as JSON** (`data/`) with a data script (export, validated import, CSV, weight list). Guide for ChatGPT/Codex: `AGENTS.md`.

## 2026-11-16 – Version 18 · Multiple projects

- **"Projects" window** (header button and "All projects" in step 1): all cases with name, client, case, U, number of elements and date changed; new, open, duplicate, delete (with confirmation), search.
- Projects are stored in the browser database (IndexedDB) and saved automatically. "New project" and "Load example" create a new project instead of overwriting the open one.
- **Project folder** (Chrome/Edge): choose a folder, e.g. in Nextcloud – each project as its own .json file, written automatically; newer versions from the folder (other computer) are imported. After reloading, "Reconnect" once.
- **Back up all projects** as a package file; project files and packages can be imported. Old project files without an ID become new projects.
- Privacy policy extended with IndexedDB and project folder.
- **Header = project management:** the summary bar was removed (U usage/collisions are in step 2, the total in step 3). Instead: switch project, new project, all projects, folder status.

## 2026-11-16 – Version 17 · Usability, short drawers

- "In the rack" list: × to remove; front/rear only for screen readers (aria-label).
- More compact device popup, search stays on top; placeholders and "custom device" under "Custom elements".
- Swap connectors in a connector panel by dragging (view and hole list).
- Seetronic SAC3FPX20 front mounting only.
- Rack shelf can be shortened (checkbox + new depth), build note with angle grinder.
- Devices go into the order with price; "owned" switchable per device, own prices are saved in the project file.
- **Manufacturer lists:** 19″ range of Blackmagic, Ubiquiti, Shure, Behringer, Midas, MA Lighting, Swisson, NovaStar and Eurolite; 97 missing devices as placeholders. Device database 163 devices.
- Fix: devices from the database keep their name when inserted.
- Swisson XND-8 and XSP-5R: depth per datasheet (136 / 112 mm).
- **Short drawers:** Adam Hall 87402 S (210 mm), Thon Rack Drawer 2U Short (210 mm), Flyht Pro 2U/3U 28 cm; model switchable in the inspector.

## 2026-11-16 – Version 16 · 54 of 66 devices to scale

- To scale from dimensional drawings/manufacturer photos: Teranex Mini rears, Streaming Encoder HD/4K and Decoder 4K, Videohub 20x20 12G, CleanSwitch 12x12, Audio Monitor 12G G3, ATEM Constellation 1/2/4 M/E (HD and 4K), HyperDeck Studio (4 models), UniFi Pro Max 24 PoE and Cloud Gateway Max, Shure ULXD4/4D/4Q, QLXD4, AD4D/AD4Q, P9T, P10T (rear), UA845UWB, PA821B, Behringer WING RACK, Midas DL32/DL16/DN4816, NovaStar MX20.
- Data corrections: WING RACK 4 U, DL16 2 U, ATEM Television Studio HD8/ISO/4K8 are desk consoles, ATEM Microphone Converter is a box (200 × 125 × 41 mm), UCG Max 142 × 30 × 128 mm.
- Task list.

## 2026-11-16 – Version 15

- **Panel in front of a rack shelf:** vent and blank panels may share the U with a rack shelf (the only allowed overlap). The panel sits in front, devices in the shelf stay visible, selectable and movable; the panel is grabbed by its rack ears. The former option "rack shelf screwed behind" was removed; saved projects are converted automatically.
- Export: no more yellow highlight on vent panels.
- To scale: Shure ULXD4D (front/rear), Behringer WING RACK (front/rear, 4 U, 326 mm).
- Guide for adding items.

## 2026-11-15 – Version 14 · Devices to scale

- Scale views from manufacturer drawings/photos: **Teranex Mini** (front of all models, rear of SDI to HDMI), **UniFi USW-24-PoE** (front/rear), **ATEM 2 M/E Constellation HD** (front/rear), **grandMA3 2Port/4Port/8Port Node** (front).
- New in the catalog: **grandMA3 nodes** (2Port, 4Port, 4Port PoE, 8Port, 8Port PoE, onPC 8Port Node 4k) and **ATEM Constellation** (1/2/4 M/E HD, 1/2/4 M/E 4K, 4 M/E 4K Plus).
- **MA rack kit** (130283) for two half-width nodes; Shure and MA devices are not mixed.
- The BMD grid knows 2/3 rack width (ATEM 1 M/E Constellation).
- The inspector shows which side is to scale.

## 2026-11-15 – Version 13 · Device rendering

- Rack shelves without perspective lines; empty areas black.
- New device rendering: manufacturer and model, displays, buttons, knobs, connectors in labelled groups, power at the rear right, status LED.
- **Scale fronts** (positions in mm from manufacturer photo/datasheet), first the **Eurolite SB-1100**: front phase lamps, RCD 40 A, 2 × MCB C16 3-pole, 3 × MCB C16 1-pole, 2 × CEE 16 coupler; rear 6 × Schuko with hinged lid, CEE 32 coupler, supply cable. Data corrected (295 mm deep, discontinued, successor SB-1100B).
- CEE plugs and couplers 16/32 A, MCB and RCD as symbols.
- The inspector shows whether a device is drawn to scale or schematically.

## 2026-11-15 – Version 12

- "Modules" popup structured: connector panels, panels, rack shelves, drawers, other (brush panel). The "Accessories" tab was removed; loose parts are in step 3.
- "Devices" popup structured: 19″ rack devices, half rack width (Shure rack kit), Blackmagic 1/3 and 1/2, not 19″ (rack shelf).
- Every rack shelf takes devices (Adam Hall 87551/87552, Thon, BMD); the BMD shelf has fixed mounting points.
- Shure rack kit: two half-width devices (ULXD4, QLXD4, SLXD4, PSM900 P9T) side by side, optional antennas to the front with BNC on the side brackets.
- **+** also horizontally in rack shelves: free spots show a plus on hover, the popup lists only devices that fit exactly there.
- Old rack shelves in saved projects become shelves with devices.

## 2026-11-15 – Version 11

- New connectors: powerCON In blue / Out white (D size), opticalCON DUO, SDI (BNC 75 Ω insulated), RCA (D size), 6.3 mm jack TRS/TS (D size).
- Inserts in a **drilled blank plate**: RCA (Ø 8 mm), jack (Ø 9.5 mm), SMA antenna (Ø 6.5 mm); the plate goes into the BOM, the hole size into the build notes.
- Move devices in BMD and Thomann shelves by **dragging left/right** (BMD in the sixth grid, Thomann by millimetres up to the neighbouring device).

## 2026-11-15 – Version 10 · Rack Manufaktur

- The project is now called **Rack Manufaktur** (title, header, PDF, file names, legal pages).
- **Device database** with 50 devices: form factor, depth, connectors front/rear, links to manufacturer and Thomann; device fronts and rears drawn with connectors.
- New module **rack shelf with devices**: Blackmagic Universal Rack Shelf (grid 1/3 + 1/2, e.g. 3 × Teranex Mini) and Thon rack shelf 1 U (free, flush with the front edge).
- "Devices" popup with search; step 3 with **Devices & connectors** list; BOM, build notes and warnings know the shelves.
- MIT license.

## 2026-11-15 – Version 9

- The example fits the case (front 7 U, rear 1 U), named without a location.
- Modules of the other side are no longer selectable in front and rear view; in the rear view the front side is dimmed.
- Opaque area behind every module: nothing from the other side shows through the gaps (also in the PNG).
- The setup script checks the server right after entering the host.

## 2026-11-15 – Version 8 · Going online

- The site now lives in `public/`; only this folder is uploaded.
- Fonts (Barlow Condensed, IBM Plex) and jsPDF hosted locally – no connection to Google Fonts or cdnjs.
- **Legal notice** and **privacy policy** (host STRATO), footer with notes and links. Open placeholders `⟦…⟧` block the upload.
- `.htaccess` with security headers and content security policy.
- `scripts/deploy-setup.sh`: asks for SFTP access in the terminal, writes `.env`, checks the host key, optional upload on `git push`.
- `scripts/deploy.sh`: checks placeholders and external sources, uploads `public/` via SFTP (password or SSH key).

## 2026-11-15 – Version 7

- "Load project file" in step 1.
- All holes of a connector panel can be assigned freely; powerCON TRUE1 In/Out/D size in the palette. Default: rear-mounted panels get hole 1/2 = TRUE1 In/Out, front-mounted ones start with blank plates.
- Hole labels switched off (would need laser engraving); switch `HOLE_LABELS` in the code.
- D inserts mounted **from the rear** (default) or **from the front** per hole; the build notes name the mounting direction.
- Connector types by **drag & drop** from the palette onto a hole in the view or a row of the hole list.
- **Project as PDF** (jsPDF): cover with front and rear view, notes, BOM, orders by supplier, build notes, page numbers.
- **PNG export** of the front and rear view.

## 2026-11-15 – Version 6

- Configurator in three steps: **1 Project & case**, **2 Configurator**, **3 Order & build**.
- Project name, client and note.
- Case selection as cards with filter. New: **ProCase QSD-Rack 2.0** (600 and 800 mm) and **Thon** series from Thomann with part number and web price per height.
- Add elements via a **popup**; hovering over free spots shows a **+** that opens the popup exactly there.
- Device templates with typical dimensions; **custom elements** with part no., price and supplier, can be kept as "My elements".
- Step 3: overview, BOM with **supplier** column, **order lists per supplier**, build notes, loose parts.
- Screw suggestion matching the rail; QSD includes 24 device screws.
- Save the project file as JSON. Saved states v1–v4 are migrated.

## 2026-11-15 – Version 5

- Live view with front / side / rear view switch.
- Modules are moved directly in the view by click and drag (0.5 U grid, pushing down on overlap).
- Modules can be assigned to the front or rear side.
- The side view detects collisions between front and rear mounted modules.
- Rack shelf as its own module; label panel with divisions, lines and PDF export.
- New connector panels: 872213 (12 D), 872225 (16 D + strain relief), 872214 (2 U, 24 D).
- TRUE1 Out optionally without drilling (Seetronic SAC3FPX20, D size).

## 2026-11-15 – Version 4

- Cases switched to ProCase Pro rack modules (560 mm and 715 mm); "other case" for custom forms.
- Rear rack rails (ProCase 11910) with adjustable position; devices can be fixed at the rear.
- Front and rear lids as options for the 560 mm module.
- Vent panel 0.5 U (Adam Hall 872205 VR).
- New mirrored rear view with connector rears and distances to the rear wall.

## Version 3

- Part numbers and dealer prices researched; Thon M3 pack corrected to 48 pcs; rack shelves 375 mm.

## Versions 1–2

- First configurator: connector panels with fixed powerCON TRUE1 In/Out, drill mark on hole 2, vent/blank panels with rack shelf, drawers, device placeholders, BOM, build notes, JSON export.
