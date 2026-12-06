# Changelog

## 0.2.0 — pre-release (2026-12-06)

First disc prints on a Canon PIXMA TS705 worked with a disc setup saved in the driver; a disc printed from the new automatic setup is still to be confirmed.

### New
- **Start screen with your designs.** Silverstock now opens on a catalogue instead of a blank disc: a *Blank disc* tile (choose the stock right there), the bundled templates, and your saved designs as thumbnail tiles with search and sorting. Click a design to start from an unsaved copy (the original stays as it is), or use *Open original* to edit the file itself. *File › New from template…* (Ctrl+Shift+N) brings it back; *File › New blank disc* (Ctrl+N) skips it. You can turn it off in Settings › Designs or at the bottom of the screen.
- **Designs folder.** New designs are saved to `Documents\Silverstock` by default (changeable in Settings › Designs) and appear in the catalogue automatically. Files you open from elsewhere are listed too.
- **"Live recording" template**: a night-blue concert disc with a waveform through the hub and the date on the lower arc.
- **Automatic disc setup for the printer.** If you haven't saved a driver setup for your printer yet, Silverstock asks the driver for its printable-disc media, disc tray and disc page size instead of sending A4 plain paper. A setup you save yourself still wins.

### Changed
- The separate *Preview* button is gone: *Print…* (Ctrl+P) always shows the final preview before anything is printed.
- *Open Recent* is replaced by the start screen, which lists your recent files.

### Fixed
- An AI assistant that started Silverstock through `--mcp` could hang waiting for it.

### Upgrading
- From 0.1.1: Silverstock offers this update itself (or Settings › Updates › Check now). Your settings, presets, printer setup and recent files are kept.
- From 0.1.0: download and run this installer once over your installation.

### Known issues
- Tested on Windows 10 only.
- The installer is not code-signed, so Windows SmartScreen may warn. Choose **More info → Run anyway** if the SHA-256 checksum matches.

## 0.1.1 — pre-release (2026-12-06)

Still not verified on a Canon PIXMA TS700 printer.

### New
- In-app updates: Silverstock checks for new versions at start-up (at most twice a day, can be turned off in Settings › Updates) and offers them in a banner. Updates are verified against Silverstock's signing key and install only when you click; settings, presets, printer setup and recovered work are kept.

### Fixed
- A project saved right before closing Silverstock could be missing from Open Recent.

### Upgrading from 0.1.0
0.1.0 cannot update itself: run the 0.1.1 installer once over it. Later versions are offered in the app.

## 0.1.0 — pre-release (2026-12-06)

First test build. Not yet verified on a Canon PIXMA TS700 printer.

### Design
- Blank 120 mm disc on launch, with standard and hub-printable stock presets and your own saved stock sizes.
- Background as solid colour, gradient, image or none.
- Image layers from PNG, JPEG and SVG with crop, fit, fill, aspect-ratio lock and Fill disc.
- Straight and curved text — including upright text along the bottom of the disc — with fonts, sizes, colours, bold, italic and underline per character.
- Rings, rectangles and lines with solid or gradient fill and outline.
- Layers: reorder, hide, lock, lock position, duplicate; undo and redo.
- Light and dark appearance.

### Repeat jobs
- Open Recent with thumbnails and Create copy: change the date and print without touching the original.
- Unsaved work is recovered after a crash.

### Printing
- Exact print preview clipped to the printable area of your disc and printer.
- Uses the Canon driver; its disc settings are stored once and reused.
- Calibration pattern with 100 mm and 60 mm rings and millimetre ticks, with helpers for size and centring corrections.
- Print jobs are tracked; nothing is ever reprinted without your confirmation.

### AI assistants
- `Silverstock.exe --mcp` lets MCP clients such as Claude or Codex edit the open disc. Printing always stays your decision.

### Known issues
- Not yet tested on real disc printing hardware; default stock and printer limits may need adjusting.
- The installer is not code-signed, so Windows SmartScreen shows a warning.
- Tested on Windows 10 only.
