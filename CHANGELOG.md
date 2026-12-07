# Changelog

All notable changes to the Portuguese Tile Generator are documented here.
Format: [Semantic Versioning](https://semver.org/) — v[major].[minor].[patch].

---

## [1.0.0] – 2026-10-03

**Initial public release** (Phases P0–P5 complete).

### Core Features
- **Design Engine**: Generates Portuguese azulejo-style square tiles with D4 (four-fold rotational) symmetry via seeded, tuned layout algorithm.
- **Multi-format Export**: SVG (vector), PNG (1200×1200 px raster), 3MF (multi-color 3D).
- **3D Modes**: Emboss (raised 0–5 mm) or inlay (recessed 0.6 mm, flush).
- **Customization**: Tile size (15–200 mm), 2–4 colors with % control, coverage (30–90%), border (on/off/random), 3D thickness (1–10 mm).
- **UI**: Live canvas preview, coverage report with warnings, seed display, light/dark toggle, EN+PT language toggle, localStorage persistence.
- **3D Printing**: 3MF includes Bambu Studio / Orca Slicer auto-color metadata; PrusaSlicer / Cura manual assignment.
- **Bundles**: ZIP export with SVG + PNG + 3MF.
- **Offline**: Works offline from `file://` or GitHub Pages; no server required.

### Architecture
- Vanilla JS, no framework, no build step for users.
- Vendored: Clipper (polygon ops), earcut (triangulation), fflate (ZIP).
- Tailwind CSS, prebuilt into `css/app.css`.
- Node.js + Python dev-only (tests, preview).

### Credits
- Design & implementation: Emanuel Moniz
- Pattern source: [132_tile-coasters-set](https://github.com/emanuelmoniz/BEKKAS)
- License: MIT, 2026
- Brand: AZSeashell (https://azseashell.com)

---

## [1.1.0] – 2026-10-03 (Phase P6a – UI Polish & Branding)

**Favicon, header branding, footer, About/Instructions sections.**

- Favicon: 2-color (#1d4e9e + white) tile SVG, linked in `<head>`.
- Header: Tile SVG logo (48px) next to title.
- Footer: Year | Version (v1.1.0) | "by AZSeashell" link | GitHub link. Centered, subtle border-top, dark-aware.
- New sections: "About" (description) + "Instructions" (workflow bullets), EN+PT via i18n.
- CSS: Added `mb-6`, `leading-relaxed`, `underline`, `text-slate-3xx`, hover states for footer links.
- Footer init: app.js sets the current year and version on page load.
- [1f70952](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/1f70952)

---

## [1.2.0] – 2026-10-03 (Phase P6b – Frame Color)

**User-selectable frame color in designs.**

- "Frame color" form field: Auto, Raised 1, Raised 2, Raised 3 (enabled when border on).
- Engine: pins frame group to chosen color in color-assignment search.
- Tests: frame ring entirely in chosen color's group.
- Warning `frameColorConflict` when the pinned frame color misses its share.
- [2026-10-03] P6b: frame color parameter, form selector, engine support. [4cdec77](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/4cdec77)

---

## [1.3.0] – 2026-10-03 (Phase P6c – Generate/Update Flow)

**Preserve designs while changing size/colors.**

- "Generate" button: new seed, full engine run.
- "Update tile" button: style-param-only (size/colors), scales & recolors without regenerating.
- Confirm dialog: "Generate new / Update tile / Cancel" when switching intent.
- Tests: polygon count/coverage preserved under scale+recolor; Update-enable state logic.
- [2026-10-03] P6c: Generate/Update flow, confirm dialog, state tracking. [b1329a6](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/b1329a6)
- [2026-10-03] Frame color change is a style update: only the frame moves to the new color, shapes kept. [017fac9](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/017fac9)

---

## [1.4.0] – 2026-10-03 (Phase P6d – Export/Import)

**Share and restore tile designs via JSON.**

- JSON format: `{format, version, engineVersion, seed, shapeParams, generatedSizeMm, sizeMm, colors}`.
- UI: "Export design" button (JSON file + copy-to-clipboard).
- "Generate from export" section: textarea + file picker → import & regenerate.
- Tests: export→import round-trip gives identical SVG.
- [2026-10-03] P6d: JSON export/import, design sharing, round-trip testing. [28f9445](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/28f9445)

---

## [1.5.0] – 2026-10-03 (Phase P6e – Tests & Finalization)

**P6a–P6e complete. Next: v2.0.0 after stabilization.**

- Test suite: 10 new cases (frame color 1/2/3 within ±5%, update-tile style vs shape params, export/import round trips across sizes, color counts, frameColor).
- Docs: CLAUDE.md user flow updated for P6 features.
- engineVersion and footer bumped to 1.5.0.
- Based on Portuguese tile patterns from the source project (132_tile-coasters-set).
- [2026-10-03] P6e: comprehensive test suite, version 1.5.0, P6 finalization. [3494a92](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/3494a92)

---

## [2.0.0] – 2026-10-03 (P6 complete)

**P6a–P6e complete.** Branding, frame color, Generate/Update flow, JSON export/import, and the full test suite.

- [2026-10-03] Version bump to 2.0.0 (footer, engineVersion). [3b1d3b1](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/3b1d3b1)

---

## [2.1.0] – 2026-10-03 (Phase P7a – Shape-size limits)

- Every printed island of a raised color is kept between a min and a max % of the tile area (defaults 0.05% / 35%); the base, the frame band and the ground fill are exempt. The report shows the shape count and range, with warnings when a shape still breaks a limit.
- Temporary dev panel (min / max shape %) to tune the limits.
- Fix: some designs failed 3MF generation ("mesh not watertight").
- Engine 2.1.0: designs from older exports may differ.
- [2026-10-03] P7a: shape-size limits (min/max island %), dev panel. [1debb3e](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/1debb3e)

---

## [2.1.1] – 2026-10-03

- New **Complexity** option (Auto / 1–4, default 2) sets how many motifs a tile gets; Auto picks it from the tile size, as before. It is saved in the export; older exports import as Auto.
- Filled-background layouts are tried first from 50% coverage (was 45%).
- Thin-shape warnings now say the design is not suited for 3D printing and suggest a bigger tile or a lower complexity.
- Shape-size limits fixed at 0.05% / 35%; the dev panel is removed.
- Fix: two raised colors could overlap in rare designs.
- [2026-10-03] Complexity option, final shape limits, dev panel removed. [7dcfb54](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/7dcfb54)

---

## Maintenance

**After each commit+push to main:**
1. Update `index.html` footer version (semver; the year is automatic).
2. Update `CHANGELOG.md`: add entry under the current version.
   - Format: `- [YYYY-MM-DD] description. [commit](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/[3494a92](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/3494a92))`
   - Example: `- [2026-10-05] P6a: footer, favicon, branding. [1f3cb22](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/1f3cb22)`

Keep footer version and changelog synchronized. See CLAUDE.md "Maintenance" for details.

---

## [2.2.0] – 2026-10-03 (Phase P7b – 3D viewer)

- "3D settings..." button renamed **Generate 3D**; after generating, the preview switches to an interactive 3D view (orbit, zoom, Reset view) with a 2D / 3D toggle.
- three.js r147 + OrbitControls vendored (works offline / from file://).
- [2026-10-03] P7b: Generate 3D button, three.js 3D viewer. [d5959fe](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/d5959fe)

## [2.3.0] – 2026-10-03 (Phase P7c – Redesign)

- Azulejo redesign: tin-glaze white / cobalt ink / ochre / manganese palette as CSS tokens (light + dark), Lisbon street-plaque title, cercadura frieze.
- Fonts Lusitana + Albert Sans (OFL) vendored as woff2 in `fonts/` (works offline).
- Two-column workspace on desktop (parameters | preview, report, "2D files" and "3D" action groups); Clear set apart; Import in a collapsible card.
- Mobile first: no horizontal scroll at 360 px, tap targets ≥ 44 px, 16 px inputs; preview and 3D viewer scale to the column; dialogs fit the screen.
- About + bullet list replaced by a short intro and a collapsible "How to use" (parameters, Generate vs Update, report, files, 3D, printing), EN + PT.
- [2026-10-03] P7c: azulejo redesign, responsive layout, expandable instructions. [67d1b6f](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/67d1b6f)
- [2026-10-03] Intro and How to use span the full page width (3 columns on desktop). [433b75f](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/433b75f)
- [2026-10-03] Header: faint azulejo wall pattern with a cobalt rule instead of the frieze; plaque has a single frame. [24c7d64](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/24c7d64)

## [3.0.0] – 2026-10-03 (Phase P7d – P7 complete)

- P7 summary: shape-size limits (P7a, 0.05%-35% per island), 3D viewer with 2D/3D toggle (P7b), azulejo redesign, responsive layout, expandable instructions (P7c).
- Fix: Save bundle / Save PNG no longer throw when Clear or Update tile runs before the PNG is ready (state captured before the async step).
- Docs: CLAUDE.md versioning, README features and three.js credit; `_changes.md` removed (now in plan_v3.md).
- [2026-10-03] v3.0.0: P7 complete (shape limits, 3D viewer, redesign). [047fecf](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/047fecf)


## [3.1.0] – 2026-10-03 (Phase P8a)

- [2026-10-03] P8a: new defaults (100 mm, 45%, #A3D8E1/#F7D959/#F99963), "figure colors" and "Design parameters" labels, CSS loader over the preview. [477be28](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/477be28)

## [3.2.0] – 2026-10-03 (Phase P8b)

- [2026-10-03] P8b: 3D parameters inline in the left panel, 3D dialog and seed display removed. [3361a6c](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/3361a6c)

## [3.3.0] – 2026-10-03 (Phase P8c – P8 complete)

- [2026-10-03] P8c: collapsible report (warning count in the summary, seed/frame/layout line removed), "Export design" panel (JSON textarea + Export design / Copy code), "Import Design" rename. P8 summary: new defaults (100 mm, 45%), inline 3D parameters, 3D dialog and seed display removed. [3f88e95](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/3f88e95)

## [3.3.1] – 2026-10-03

- [2026-10-03] 3MF-ready info line moved into the report panel. [d2ff723](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/d2ff723)

## [3.4.0] – 2026-12-07

- Corner radius parameter in the 3D parameters section: the 3MF tile outline corner radius, default 1 mm, 0 = sharp corners, max = half the tile size (follows the applied tile). EN + PT.
- [2026-12-07] v3.4.0: user-settable corner radius for the 3MF. [fd2dccc](https://github.com/emanuelmoniz/Portuguese-Tile-Generator/commit/fd2dccc)
