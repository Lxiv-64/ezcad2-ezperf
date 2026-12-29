# EzPerf for EzCad2

EzPerf is a free plugin for EzCad2 that speeds up viewport rendering and adds a set of everyday productivity features: an additional command bar, keyboard shortcuts, layout persistence, LightBurn (.lbrn2) project import, configurable completion sounds, improved SVG import, equipment profiles, and optional reliability options (LinkGuard, full mode).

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
5. Press `F10` or use the **EzPerf** menu in the main menu bar: **EzPerf settings** opens the settings dialog, **Import LightBurn (.lbrn2)...** imports a LightBurn project.

The plugin writes its log to `EzPerf.log` next to `EzCad2.exe`.

## Performance

EzPerf speeds up redraw of the working field: contours, curves, hatching, grid, and display buffers. Results depend on drawing complexity, zoom level, and enabled options; the values below are measured improvements on typical drawings.

| Feature | What it does | Expected effect |
|---|---|---|
| **Fast contour rendering** | Draws a contour through a fast single-polyline path instead of clipping and issuing a separate call for every segment | **3.6–6×** faster contour drawing |
| **Fast transform and point deduplication** | Transforms points without temporary allocations, removes consecutive identical points, and performs transform, deduplication, and bounds calculation in one pass | **60–69 %** fewer points and an additional **1.4–1.6×** speed-up; roughly two times faster redraw on medium drawings |
| **Pen cache** | Reuses GDI pens instead of creating and deleting them on every frame | **15–19 %** lower frame time; most noticeable on drawings with many colors or layers |
| **Contours-only mode** (`GeometryOnly`) | Hides fill and hatch, draws base contours, and skips repeated array copies | Curve draw count drops by an order of magnitude (from thousands to hundreds); on hatch-heavy drawings the gain is about **1.5×** or more |
| **Curve tessellation cache** (`BezierCache`) | Reuses tessellated Bezier curves across frames and zoom levels (cached by geometry and a quantized tolerance) | Up to **2.5×** on curves; stays effective while zooming and on dense drawings. Enabled by default |
| **DIB rasterizer and fast buffers** (experimental, disabled by default) | Draws lines with an internal rasterizer into a DIB buffer, fills and copies buffers directly, and renders background and grid in one pass | About **2×** faster line rasterization; **1–2 ms per frame** saved on grid/background; output is pixel-identical |
| **Arc tessellation tolerance** (`ArcTolPx`) | Controls how finely arcs and curves are split into line segments | At higher tolerance, dense curved drawings use up to **2.3×** fewer points; almost no effect on drawings without arcs |
| **Responsive zoom** (`ZoomForcePaint`, `ZoomToMouse`, `ZoomSensitivity`) | Repaints immediately on each wheel step (newest state), zooms towards the cursor, and allows several scale steps per wheel event | The picture tracks the wheel without lag; zoom towards cursor; faster navigation across the workspace |

### Overall estimate

- On medium drawings in contours-only mode, redraw time is approximately **35–45× shorter** than in the stock view. This is an upper estimate for this class of drawings; other files and modes give smaller gains.
- With hatching enabled, the gain is still several times faster thanks to the fast contour path, fast point transform, and pen cache.
- On dense drawings with thousands of curves and hatches, the typical gain is **1.5–2.5×**, depending on enabled options.
- Further growth is limited by GDI rasterization; noticeable additional speed-up would require replacing the rasterizer and caching arc tessellation.

### Recommended settings (speed vs quality)

EzPerf works well with the shipped defaults. If you want to fine-tune the balance:

**Everyday (balanced):**
- `ZoomForcePaint=1`, `ZoomToMouse=1`, `ZoomSensitivity=1` (use 2–3 to cross large ranges faster; 1 = standard 10 % per notch).
- `ArcTolPx=0.2` (default quality) — raise to 0.5–1.0 on arc-heavy drawings for faster redraw (slightly coarser curves).
- `BezierCache=1` — helps on curve-heavy drawings, including while zooming.
- `ImplSimplify=0` keeps contours exact; set `ImplSimplify=1` (1–2 px) for extra speed on very dense drawings (may shift a contour by about 1 px).
- Set `Probe=0` for production to skip diagnostic timing/logging overhead.

**Quality first (show everything as EzCad2 does):**
- `GeometryOnly=0` (or press `F11` to toggle), `ArcTolPx=0.2`, `ImplSimplify=0`.

**Maximum drafting speed (contours only):**
- `GeometryOnly=1`, `ArcTolPx=0.5–1.0`, `ImplSimplify=1`, `BezierCache=1`.

Leave test/experimental options off: `ZoomCoalesce`, `ZoomDelayMs`, `ZoomThrottleMs` are hidden and disabled by default; `DibLines`/`OwnGrid` are experimental — enable them only if you want a little extra speed and accept experimental rendering.

---

## Features

### Command bar and interface

- **Additional command bar** at the top of the main window: 32 icon buttons with tooltips in Russian and English and hover highlighting. It provides alignment, trim/offset, hatch/combine, array, transform, grouping, zoom, panel visibility, and settings commands.
- **Stable layout:** the bar does not overlap the working field or standard toolbars and does not flicker or drift when switching tools, maximizing the window, or showing/hiding panels.
- **Layout persistence** (`LayoutSave`): remembers panel and toolbar visibility, dock position and size, tabs, and floating windows, and restores them on the next start. Standard EzCad2 settings are not modified.
- **Settings dialog** (`F10` or the **EzPerf** main-menu item): two tabs, **Optimization** and **Interface**, scrollable on small screens, language switch, adjustable interface font size (`UiFontPt`), and immediate application of changed settings.

### LightBurn (.lbrn2) project import

- Import a LightBurn project by dropping a `.lbrn2` file onto the EzCad2 window or via **EzPerf → Import LightBurn (.lbrn2)...**.
- Import mode dialog (`Lbrn2Ask=1`):
  - **Contours and colour only** — geometry and layer colours are imported; EzCad2 marking parameters stay untouched.
  - **Contours + parameters** — also imports the layer name, speed, power, frequency, clears the "Use default param" checkbox, and transfers the per-layer **Advance mark param** values: Jump Speed, Min/Max jump delay, Wobble (enable, diameter, distance) and the Laser On / Laser Off / End / Polygon TC timings.
  - The dialog has a **Don't ask again** option that remembers the choice (`Lbrn2Ask=0`).
- **Groups** — LightBurn group nesting is kept as native EzCad2 groups: the Object list shows one row per top-level group, and Group / UnGroup work as usual without recolouring the children.
- **Layer colours** — an explicit `<color>` from the file is kept as-is; standard layers 0–7 use pure RGB primaries (Gray/Blue/Red/Green/Yellow/Orange/Cyan/Magenta); layers 8–31 use the LightBurn palette.
- **Text** is imported as outlines.
- **Drag-and-drop routing** (`DropFiles=1`): `.ezd` opens normally, vector files (SVG/DXF/AI/PDF/…) use EzCad2's Import Vector File, and bitmaps use Import Bitmap.
- **Not transferred (planned for a later release):** hatch/fill settings, arrays, and live text.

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
| `Ctrl+A` | Select all shapes on the workspace |
| `Ctrl+Shift+A` | Zoom to the selection (fit the view to the selected objects) |
| `Ctrl+Shift+Z` | Redo |
| `F11` | Toggle contours-only mode |
| `F6` / `Ctrl+0` | Zoom to all objects |
| `F10` | Open EzPerf settings (always available) |

### Completion sounds

`MarkBeep` plays a sound when marking finishes. The sound is selected from the standard Windows sounds and can be previewed in the settings dialog.

- **Single operation sound** (`MarkBeepSound`, default `chimes.wav`) — when one operation completes.
- **All jobs finished sound** (`MarkBeepFinalSound`, default `tada.wav`) — on the final pass of a multi-repeat job.
- When `Loop Count` is greater than 1, intermediate cycles stay silent; for example, 150 repeats produce one final sound at the end. Per-cycle sound can be enabled with `MarkBeepCycle=1`.

Known issue: after a marking job has been performed, the end-of-marking sound can also play when the **Light** contour trace (`F1`) finishes. A fix is planned for a later release.

### SVG import

The built-in SVG importer in EzCad2 does not support files encoded in UTF-16. With `SvgFix=1`, EzPerf automatically passes a temporary UTF-8 copy to the importer for UTF-16LE/UTF-16BE files (with or without BOM). The original file is not modified; UTF-8 and UTF-8-with-BOM files are imported as usual.

### Additional settings

- `LineWidth` — forced contour width, 0–16 px;
- `GeometryOnly` — contours-only display;
- `ZoomForcePaint` — immediate repaint on each wheel step (on by default);
- `ZoomToMouse` — zoom towards the cursor (on by default);
- `ZoomSensitivity` — scale steps per wheel event (1–6, default 1);
- `WheelInvert` — reverse mouse-wheel zoom direction;
- `ArcTolPx` — arc and curve tessellation tolerance;
- `TestOpts` / `ShowTestOpts` — which options are treated as test/experimental and hidden by default;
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
| `BezierCache` | `1` | Cache Bezier tessellation (stays valid across zoom) |
| `DibLines` | `0` | Experimental internal DIB line rasterizer |
| `OwnGrid` | `1` | Combined background/grid rendering when `DibLines=1` |
| `ZoomForcePaint` | `1` | Repaint immediately on each wheel step (newest state) |
| `ZoomToMouse` | `1` | Zoom towards the mouse cursor |
| `ZoomSensitivity` | `1` | Scale steps per wheel event, 1–6 |
| `WheelInvert` | `0` | Reverse mouse-wheel zoom direction |
| `TestOpts` | `ZoomCoalesce,ZoomDelayMs,ZoomThrottleMs,ZoomLod` | Options treated as test/experimental (hidden and disabled when `ShowTestOpts=0`) |
| `ShowTestOpts` | `0` | 0 = hide and disable test options; 1 = show them marked `[test]` |
| `ZoomCoalesce` / `ZoomDelayMs` | `0` / `80` | Coalesce wheel-zoom repaints (test, hidden by default) |
| `ZoomThrottleMs` | `0` | Limit zoom repaint rate, 0 = off (test, hidden by default) |
| `UiBar` | `1` | Show the additional command bar |
| `LayoutSave` | `1` | Remember and restore window layout |
| `Hotkeys` | `1` | Enable keyboard shortcuts |
| `MarkBeep` | `1` | Play a sound when marking finishes |
| `MarkBeepSound` | `chimes.wav` | Sound for a single operation |
| `MarkBeepFinalSound` | `tada.wav` | Sound for the final pass of all repeats |
| `MarkBeepCycle` | `0` | Play a sound on every intermediate repeat |
| `SvgFix` | `1` | Convert UTF-16 SVG files on import |
| `DropFiles` | `1` | Drag-and-drop files into the EzCad2 window (.ezd open, vector/bitmap import) |
| `Lbrn2Import` | `1` | Enable LightBurn (.lbrn2) project import |
| `Lbrn2Params` | `1` | Default .lbrn2 mode: 1 = contours + layer parameters, 0 = contours and colour only |
| `Lbrn2Ask` | `1` | Ask the import mode before each .lbrn2 import |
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
- LightBurn (.lbrn2) import transfers contours, native groups, layer colours and layer parameters (including the "Advance mark param" values). Hatch/fill settings, arrays and live text are not transferred yet; this is planned for a later release.
- Known issue: the end-of-marking sound can also play when the **Light** contour trace (`F1`) finishes after a marking job; a fix is planned for a later release.
- Public source code is not included in this repository. EzPerf is distributed free of charge and is not for sale.

## Files in this repository

- `README.md` — this description;
- `CHANGELOG.md` — version history;
- `EzPerf.ini` — default configuration;

Release assets (downloaded separately):

- `EzPerf.plg` — plugin binary;
- `EzPerf.ini` — default configuration file.

