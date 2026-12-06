# Changelog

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
