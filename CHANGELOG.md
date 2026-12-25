# Changelog

All notable user-facing changes to **CAD-Lab** are documented in this file.

## [1.0.5] - 2026-12-25

### Improvements & Fixes
- **Cross-window stability**: Improved pointer event checks so popovers and controls behave reliably even when CAD drawings are opened in secondary Obsidian popout windows.
- **Clearer documentation**: Updated the plugin README and store listing with plain, up-to-date descriptions of note-based drawings, automatic BOM tables, and iPad + Apple Pencil workflows.
- **Release notes**: Added this user-friendly changelog so every update clearly summarizes what changed.

*Includes all improvements introduced in **1.0.4** (unified Desktop & iPad layout, fixed Inspector drawer visibility, improved 1-finger tap selection on iPad, reliable multi-page wire duplication, cleaner PDF technical symbols, and memory/stability fixes).*

## [1.0.4] - 2026-12-25

### Unified Desktop & iPad Experience
- **One adaptive workspace**: Removed the manual Desktop/Tablet switcher in favor of a single responsive interface across Desktop and iPadOS.
- **Inspector always accessible**: Fixed a layout issue where the Inspector panel could collapse to zero width on iPad landscape or compact views. On wide screens it docks cleanly on the side (collapsible with one click); on narrow screens it opens as a slide-over drawer.
- **Smoother iPad & Apple Pencil touch controls**: Added a small tap deadzone in `Pen draws · fingers navigate` mode so 1-finger taps reliably select objects even with slight finger movement.

### Reliability & Export Fixes
- **Multi-page duplication**: Duplicating a schematic page now preserves all wire and dynamic port connections to copied symbols.
- **Technical symbols in Vector PDF**: Symbols such as `Ω`, `Φ`, `≤`, `≥`, `→`, and `≠` now export cleanly (`Ohm`, `Phi`, `<=`, `>=`, `->`, `!=`) instead of rendering as `?`.
- **Cleaner Virtual Title Block**: Hidden the internal `cad-lab: true` frontmatter marker from the custom metadata preview.
- **Clear export error notices**: Added user-visible error notifications if saving a file or copying export text fails.
- **Long-session performance & symbol previews**: Fixed a listener buildup on linetype menus during long editing sessions and ensured edited custom symbols immediately refresh their preview icons.
- **Updated store presentation**: Updated README and plugin description to lead with the core workflow ("Your drawing is a note, and the parts list writes itself") and added compressed demo GIFs.

## [1.0.3] - 2026-11-28

- Resolved remaining static analysis and Obsidian plugin review warnings for full community store compliance.

## [1.0.2] - 2026-11-28

- **Automatic view routing**: Navigating from a `.cad.md` drawing to a regular Markdown note now exits the CAD view automatically instead of staying in CAD mode.
- Added declarative Obsidian settings support (`getSettingDefinitions`) and switched file deletion to Obsidian's `FileManager.trashFile()` to respect user trash preferences.

## [1.0.1] - 2026-11-21

- Fixed Obsidian Community Plugin review checks (Platform API usage, CSS-driven styling, and build provenance attestations).

## [1.0.0] - 2026-11-21

- Initial public release of **CAD-Lab** for Obsidian Desktop and iPadOS: millimeter vector CAD engine, 231 built-in P&ID and electrical standards symbols, automatic unidirectional BOM tables, direct AutoCAD R2010 DXF editing & conversion, multi-page sheets, and true-scale Vector PDF export.
