# Changelog

## v1.1.0 — 2026-12-24

### Added

- **Equipment profiles**: save the current EzCad2 configuration (`EZCAD.CFG`, `PARAM\MarkParam.lib`, `plug\*markcfg*` F3 optics/axes, `res\param.ini`, ini/par files) as a named profile; apply it with an EzCad2 restart and reopen of the current document. Profiles are stored as folders or as single zip archives (`ProfileZip`), support export/import, a custom profile folder, overwrite confirmation and validation of incomplete sets.
- **LinkGuard**: optional guard that keeps EzCad2 running when the device link fails inside message handling/paint, writing details to `EzPerf.crash.log` so the project can be saved and the board reconnected.
- **Full mode (`SoftFun`)**: optional removal of demo-mode restrictions (import, open/save projects) when no dongle/board is present.
- **EzPerf menu entry** in the main menu bar (opens the settings dialog), and optional full exe path in the window title (`TitlePath`) to distinguish multiple EzCad2 installations.
- **Interface font size** setting (`UiFontPt`, 6–12 pt) and a rebuilt, compact grouped settings dialog.

### Changed

- Set of profile files is version-independent within EzCad2 config layouts and covers the file names used by 2.9.4, 2.14.10 and 2.14.11.
- Numeric input fields accept both comma and dot as the decimal separator.
- Profile operations handle invalid names, path length limits, missing core files and name conflicts.

## v1.0.0-pre — 2026-12-23

First public pre-release.

### Added

- Additional icon command bar with tooltips (Russian/English), hover highlighting, and commands for alignment, trim/offset, hatch/combine, arrays, transforms, groups, zoom, panels, and settings.
- Keyboard shortcuts: `L/R/T/B` alignment, `C/E/P` centering relative to the working-field center, `H/V` mirroring, `Ctrl+Shift+Z` redo, `F11` contours-only mode, `F6`/`Ctrl+0` zoom to all objects, `F10` settings dialog.
- Layout persistence: panel and toolbar visibility, dock geometry, tabs, and floating windows are restored on the next start.
- Redesigned `F10` settings dialog with Optimization and Interface tabs, scrolling on small screens, and Russian/English interface language.
- UTF-16 SVG import support: UTF-16LE/UTF-16BE files with or without BOM are converted to a temporary UTF-8 copy on import; original files are not modified.
- Completion sounds: selectable Windows WAV sounds for a single operation and for the final pass of all repeats; optional per-cycle sound.
- Additional display settings: contour width, contours-only mode, mouse-wheel zoom inversion, and arc/curve tessellation tolerance.

### Performance

- Fast contour drawing path — 3.6–6× faster contour redraw.
- Fast point transform with point deduplication — 60–69 % fewer points and an additional 1.4–1.6× speed-up.
- Pen cache — 15–19 % lower frame time.
- Contours-only mode — curve draw count reduced by an order of magnitude; about 1.5× or more on hatch-heavy drawings.
- Optional Bezier tessellation cache — up to 2.5× on curves.
- Optional experimental DIB rasterizer — about 2× faster line rasterization and 1–2 ms per frame saved on grid/background.
- Overall estimate for medium drawings in contours-only mode: redraw time 35–45× shorter; dense drawings: 1.5–2.5× depending on enabled options.

### Fixed

- Import of UTF-16 SVG files.
- Command bar layout stability and flicker when switching tools or resizing the window.
- Window layout persistence and restoration, including floating panels and toolbars.
- Incorrect alignment command labels and tooltips.
- Removed an unstable experimental panel-docking mode from the build.

### Compatibility and notes

- Primary target: EzCad2 2.14.10; EzCad2 2.14.11 is also supported.
- Original EzCad2 files are not modified; incompatible patches are skipped and logged when an unsupported build is detected.
- Experimental and diagnostic options are disabled by default.
- This repository contains release binaries and documentation only; source code is not included.
