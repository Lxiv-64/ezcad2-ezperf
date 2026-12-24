# EzPerf for EzCad2

EzPerf is a free plugin for EzCad2 that speeds up viewport rendering and adds a set of everyday productivity features: an additional command bar, keyboard shortcuts, layout persistence, configurable completion sounds, improved SVG import, equipment profiles, and optional reliability options (LinkGuard, full mode).

EzCad2 2.14.10 is the primary target version; EzCad2 2.14.11 is also supported. EzPerf does not modify the original EzCad2 files — all changes are applied in memory when the plugin is loaded.

## Downloads

Ready-to-use builds are attached to the [Releases](../../releases) page:

- `EzPerf.plg` — the plugin;
- `EzPerf.ini` — default configuration file (optional, can be created from the settings dialog).

This repository contains release files and documentation only. Source code is not included.

## Installation

1. Close EzCad2.
2. Copy `EzPerf.plg` into the `plug` folder of your EzCad2 installation.
3. Optional: copy `EzPerf.ini` into the EzCad2 folder next to `EzCad2.exe`.
4. Start EzCad2. EzCad2 scans the `plug` folder on startup and registers the plugin automatically. If your build does not register it automatically, enable EzPerf in the plugin list manually.
5. Press `F10` or click **EzPerf** in the main menu bar to configure the plugin.

The plugin writes its log to `EzPerf.log` next to `EzCad2.exe`.

## Performance

EzPerf speeds up redraw of the working field: contours, curves, hatching, grid, and display buffers. Results depend on drawing complexity, zoom level, and enabled options; the values below are measured improvements on typical drawings.

| Feature | What it does | Expected effect |
|---|---|---|
| **Fast contour rendering** | Draws a contour through a fast single-polyline path instead of clipping and issuing a separate call for every segment | **3.6–6×** faster contour drawing |
| **Fast transform and point deduplication** | Transforms points without temporary allocations, removes consecutive identical points, and performs transform, deduplication, and bounds calculation in one pass | **60–69 %** fewer points and an additional **1.4–1.6×** speed-up; roughly two times faster redraw on medium drawings |
| **Pen cache** | Reuses GDI pens instead of creating and deleting them on every frame | **15–19 %** lower frame time; most noticeable on drawings with many colors or layers |
| **Contours-only mode** (`GeometryOnly`) | Hides fill and hatch, draws base contours, and skips repeated array copies | Curve draw count drops by an order of magnitude (from thousands to hundreds); on hatch-heavy drawings the gain is about **1.5×** or more |
| **Curve tessellation cache** (`BezierCache`, optional) | Reuses tessellated Bezier curves until their control points or tolerance change | Up to **2.5×** on curves; especially useful on dense drawings with many curves. Disabled by default |
| **DIB rasterizer and fast buffers** (experimental, disabled by default) | Draws lines with an internal rasterizer into a DIB buffer, fills and copies buffers directly, and renders background and grid in one pass | About **2×** faster line rasterization; **1–2 ms per frame** saved on grid/background; output is pixel-identical |
| **Arc tessellation tolerance** (`ArcTolPx`) | Controls how finely arcs and curves are split into line segments | At higher tolerance, dense curved drawings use up to **2.3×** fewer points; almost no effect on drawings without arcs |
| **Zoom smoothing** | Options to coalesce or throttle wheel-zoom repaints | Avoids unnecessary redraws on heavy drawings; defaults are tuned for smooth zooming |

### Overall estimate

- On medium drawings in contours-only mode, redraw time is approximately **35–45× shorter** than in the stock view. This is an upper estimate for this class of drawings; other files and modes give smaller gains.
- With hatching enabled, the gain is still several times faster thanks to the fast contour path, fast point transform, and pen cache.
- On dense drawings with thousands of curves and hatches, the typical gain is **1.5–2.5×**, depending on enabled options.
- Further growth is limited by GDI rasterization; noticeable additional speed-up would require replacing the rasterizer and caching arc tessellation.

---

## Features

### Command bar and interface

- **Additional command bar** at the top of the main window: 32 icon buttons with tooltips in Russian and English and hover highlighting. It provides alignment, trim/offset, hatch/combine, array, transform, grouping, zoom, panel visibility, and settings commands.
- **Stable layout:** the bar does not overlap the working field or standard toolbars and does not flicker or drift when switching tools, maximizing the window, or showing/hiding panels.
- **Layout persistence** (`LayoutSave`): remembers panel and toolbar visibility, dock position and size, tabs, and floating windows, and restores them on the next start. Standard EzCad2 settings are not modified.
- **Settings dialog** (`F10` or the **EzPerf** main-menu item): two tabs, **Optimization** and **Interface**, scrollable on small screens, language switch, adjustable interface font size (`UiFontPt`), and immediate application of changed settings.

### Equipment profiles

- Save the current EzCad2 configuration as a named profile: `EZCAD.CFG`, topology/optics/axes configuration (`plug\*markcfg*`), marking modes (`PARAM\MarkParam.lib`), `res\param.ini`, ini/par files.
- Apply a profile: EzPerf saves the current document, closes EzCad2, copies the profile files and restarts EzCad2 with the same document.
- Storage as a folder or a single zip archive (`ProfileZip`); export/import; custom profile folder (`ProfileDir`); validation of incomplete profiles and name-conflict handling.

### Reliability options

- **LinkGuard**: catches exceptions raised in UI message handling during device-link failures and keeps EzCad2 running, logging details to `EzPerf.crash.log` so the project can be saved before reconnecting the board.
- **Full mode (`SoftFun`)**: removes demo-mode restrictions (import, open/save projects) when the board/dongle is absent.
- **Window title path (`TitlePath`)**: appends the full path of the running `EzCad2.exe` to the main window title, useful when several EzCad2 copies are installed.

### Keyboard shortcuts

Shortcuts can be disabled in the settings dialog.

| Keys | Action |
|---|---|
| `L` / `R` / `T` / `B` | Align edges between objects |
| `C` / `E` / `P` | Center the selection relative to the working-field center (`P` moves it to the origin) |
| `H` / `V` | Mirror horizontally / vertically |
| `Ctrl+Shift+Z` | Redo |
| `F11` | Toggle contours-only mode |
| `F6` / `Ctrl+0` | Zoom to all objects |
| `F10` | Open EzPerf settings (always available) |

### Completion sounds

`MarkBeep` plays a sound when marking finishes. The sound is selected from the standard Windows sounds and can be previewed in the settings dialog.

- **Single operation sound** (`MarkBeepSound`, default `chimes.wav`) — when one operation completes.
- **All jobs finished sound** (`MarkBeepFinalSound`, default `tada.wav`) — on the final pass of a multi-repeat job.
- When `Loop Count` is greater than 1, intermediate cycles stay silent; for example, 150 repeats produce one final sound at the end. Per-cycle sound can be enabled with `MarkBeepCycle=1`.

### SVG import

The built-in SVG importer in EzCad2 does not support files encoded in UTF-16. With `SvgFix=1`, EzPerf automatically passes a temporary UTF-8 copy to the importer for UTF-16LE/UTF-16BE files (with or without BOM). The original file is not modified; UTF-8 and UTF-8-with-BOM files are imported as usual.

### Additional settings

- `LineWidth` — forced contour width, 0–16 px;
- `GeometryOnly` — contours-only display;
- `WheelInvert` — reverse mouse-wheel zoom direction;
- `ArcTolPx` — arc and curve tessellation tolerance;
- diagnostic counters are disabled by default.

## Configuration

The default configuration is in `EzPerf.ini` in the EzCad2 folder. Most options can be changed in the `F10` dialog; advanced options can be edited in the file directly.

| Key | Default | Description |
|---|---|---|
| `Probe` | `1` | Write timing diagnostics to `EzPerf.log` |
| `FastPLine` | `1` | Fast contour drawing path |
| `FastImpl` | `1` | Fast point transform path |
| `ImplDedup` | `1` | Remove consecutive identical points |
| `ImplSimplify` | `0` | Decimate points closer than `ImplSimplifyPx` pixels (may shift contours slightly) |
| `PenCache` | `1` | Reuse GDI pens |
| `GeometryOnly` | `1` | Contours-only display |
| `LineWidth` | `0` | Forced contour width, 0–16 px (0 = original) |
| `ArcTolPx` | `0.2` | Arc/curve tessellation tolerance in pixels |
| `BezierCache` | `0` | Cache Bezier tessellation (optional) |
| `DibLines` | `0` | Experimental internal DIB line rasterizer |
| `OwnGrid` | `1` | Combined background/grid rendering when `DibLines=1` |
| `ZoomCoalesce` / `ZoomDelayMs` | `0` / `80` | Coalesce wheel-zoom repaints |
| `ZoomThrottleMs` | `0` | Limit zoom repaint rate (0 = off) |
| `WheelInvert` | `0` | Reverse mouse-wheel zoom direction |
| `UiBar` | `1` | Show the additional command bar |
| `LayoutSave` | `1` | Remember and restore window layout |
| `Hotkeys` | `1` | Enable keyboard shortcuts |
| `MarkBeep` | `1` | Play a sound when marking finishes |
| `MarkBeepSound` | `chimes.wav` | Sound for a single operation |
| `MarkBeepFinalSound` | `tada.wav` | Sound for the final pass of all repeats |
| `MarkBeepCycle` | `0` | Play a sound on every intermediate repeat |
| `SvgFix` | `1` | Convert UTF-16 SVG files on import |
| `LinkGuard` | `1` | Guard against device-link exceptions in UI message handling |
| `SoftFun` | `0` | Full mode: remove demo-mode restrictions without a board |
| `TitlePath` | `1` | Append full exe path to the main window title |
| `UiFontPt` | `8` | Settings dialog font size (6–12 pt) |
| `ProfileDir` | *(empty)* | Profile folder; empty = `profiles` next to the exe |
| `ProfileZip` | `0` | Store profiles as single zip archives |

## Compatibility and notes

- Primary target: EzCad2 2.14.10; EzCad2 2.14.11 is supported as well.
- Equipment profiles are file-level snapshots and are compatible with the config layouts of EzCad2 2.9.4, 2.14.10 and 2.14.11 (the plugin itself targets 2.14.x).
- If an EzCad2 build differs from the supported ones, incompatible patches are skipped and logged instead of modifying memory.
- Contours-only mode hides hatching by design. Point simplification may shift a contour by about 1 px.
- Experimental and diagnostic features are disabled by default.
- Public source code is not included in this repository. EzPerf is distributed free of charge and is not for sale.

## Files in this repository

- `README.md` — this description;
- `CHANGELOG.md` — version history;
- `EzPerf.ini` — default configuration;
- `PLUGIN_GUIDE.md` — guide for creating EzCad2 plugins (plain and hook/customization plugins).

Release assets (downloaded separately):

- `EzPerf.plg` — plugin binary;
- `EzPerf.ini` — default configuration file.

