# Changelog

## v1.3.0 — 2026-12-29

### Added

- **Zoom to mouse cursor** (`ZoomToMouse`): wheel zoom keeps the point under the cursor in place, like in vector editors. Toggle in the settings dialog (Zoom section).
- **Zoom sensitivity** (`ZoomSensitivity`, 1-6): number of scale steps applied per wheel event, for faster navigation across the workspace. Configured in the settings dialog (Zoom section).
- **Immediate zoom repaint** (`ZoomForcePaint`, on by default): the view is repainted right away on each wheel step (a burst is coalesced into the newest state), so the picture no longer trails behind the wheel.

### Changed

- Zoom settings cleaned up: options that reduced zoom responsiveness (`ZoomCoalesce`, `ZoomDelayMs`, `ZoomThrottleMs`) are now hidden and disabled by default. New INI keys `TestOpts` / `ShowTestOpts` control which options are treated as test/experimental: with `ShowTestOpts=0` (default) they are hidden in the settings dialog and forced off; with `1` they are shown marked as `[test]`.
- Bezier tessellation cache (`BezierCache`) reworked: cached curve geometry now stays valid across zoom levels and is more stable on large drawings; faster on curve-heavy drawings while zooming. Enabled by default.
- Settings dialog: Zoom section updated with `ZoomForcePaint` and `ZoomSensitivity`; test options are hidden by default.
- INI: new keys `ZoomToMouse`, `ZoomForcePaint`, `ZoomSensitivity`, `TestOpts`, `ShowTestOpts`.

### Fixed

- The view no longer jumps away on the first wheel step after opening a drawing (zoom-to-cursor combined with zoom sensitivity).

### Known issues

- Completion sound: after a marking job has been performed, the end-of-marking sound can also play when the **Light** contour trace (`F1`) finishes. A fix is planned for a later release.
- LightBurn (.lbrn2) import does not transfer hatch/fill settings, arrays or live text yet. Contours, groups and layer parameters (including "Advance mark param") are transferred.

## v1.2.0 — 2026-12-26

### Added

- **LightBurn (.lbrn2) project import**: drop a `.lbrn2` file onto the EzCad2 window or use **EzPerf → Import LightBurn (.lbrn2)...**. An import-mode dialog offers **Contours and colour only** and **Contours + parameters**, with a **Don't ask again** option.
- **Layer parameters on import**: layer name, speed, power, frequency, the "Use default param" state, and the per-layer **Advance mark param** values — Jump Speed, Min/Max jump delay, Wobble (enable, diameter, distance) and Laser On / Laser Off / End / Polygon TC timings.
- **Native groups on import**: LightBurn group nesting is preserved as EzCad2 groups; Group/UnGroup work as usual and keep child colours.
- **Layer colours on import**: explicit `<color>` from the file is kept; standard layers 0–7 use pure RGB primaries; layers 8–31 use the LightBurn palette.
- **Drag-and-drop routing** (`DropFiles`): `.ezd` opens, vector files use Import Vector File, bitmaps use Import Bitmap.
- **Keyboard shortcuts**: `Ctrl+A` selects all shapes on the workspace; `Ctrl+Shift+A` zooms to the selection.

### Changed

- Main menu bar: new **EzPerf** menu with **EzPerf settings** (F10) and **Import LightBurn (.lbrn2)...**; the items are always enabled.
- Settings dialog: updated descriptions for hotkeys and LightBurn import options; cleaned up wording.

### Fixed

- A crash when opening the settings dialog (`F10`) after new options were added.
- Nested groups imported from LightBurn were not displayed; they are now drawn, selectable and expand correctly.
- The LightBurn import-mode dialog no longer clips long captions (including Russian).
- The "Marking parameter" panel refreshes immediately after a LightBurn import.

### Known issues

- Completion sound: after a marking job has been performed, the end-of-marking sound can also play when the **Light** contour trace (`F1`) finishes. A fix is planned for a later release.
- LightBurn (.lbrn2) import does not transfer hatch/fill settings, arrays or live text. Contours, groups and layer parameters (including "Advance mark param") are transferred. Full transfer is planned for a later release.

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
