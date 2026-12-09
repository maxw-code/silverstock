# Changelog

## 0.4.2 — pre-release (2026-12-09)

### New

- **Orbital After Hours** is a green-and-gold record-label template for hub-printable discs. It includes a front cover and a back inlay with an editable track list and lettering on both spines.
- The two case inserts share an A4 sheet with bleed, cut marks and fold marks.

## 0.4.1 — pre-release (2026-12-08)

### Fixed

- The **Effects** section of a text layer and the **Adjust colours** sections for images stay open or closed as you leave them, instead of opening and closing when effects are turned on or off or undone.
- The Glow settings are laid out like Drop shadow, so the glow size is readable in a narrow window.

## 0.4.0 — pre-release (2026-12-08)

### New

- **Curves.** A pen tool (*Shape › Draw curve…*) plus arc, wave and one-bend presets, with points and handles to drag on the disc; solid, dashed or dotted lines, gradient colour and fills for closed shapes.
- **Text effects:** outline, drop shadow, glow and gradient fill, for straight and curved text.
- **Image adjustments:** brightness, contrast, saturation, black and white or sepia, and rectangle, rounded or circle frames. The original image stays unchanged.
- **QR codes**, with a warning when the squares get too small to scan.
- **Export as PNG or PDF** (Ctrl+E); the PDF is real size, with optional crop marks.
- **Eight more templates**, clipart and background patterns.
- **Ink density** per printer (50–100 %) for dark, full-coverage designs; only the print gets lighter.
- **Printer profiles** with ready-made limits for more Canon and Epson disc printers.
- **Drag and drop in the Layers panel** to reorder layers and move them into or out of groups.
- The AI assistant can add curves, QR codes and text effects, and export the label.

### Fixed

- Showing or unlocking a group affects every layer in it, and so does unlocking several selected layers.
- Layer names no longer look like a text box on hover.
- No browser right-click menu, and F5 or Ctrl+R no longer reload the window and lose the open design.

### Upgrading

- From 0.1.1 or later, use **Settings → Updates → Check now**. From 0.1.0, run the Windows installer once.
- Projects using curves, QR codes, image adjustments, frames or text effects use project format 3, which 0.3.0 and older cannot open. Other designs still open in older versions.
- Windows tests used the print simulator and Microsoft Print to PDF. Physical disc checks, phone scans of printed QR codes and the printer profiles other than the Canon TS700 are untested.

## 0.3.0 — pre-release (2026-12-08)

### New

- **Track lists** from an audio folder, a playlist or typed in: a table, columns, a ring along the rim or a single line, with fit-to-space text.
- **Fields and disc series.** Fields such as *Event* or *Date*, plus *Disc number* and *Number of discs*, give each disc of a series its own text. Batches print the series set by set or disc by disc, one confirmed disc at a time.
- **Paper inserts.** A front insert and a back inlay next to the disc, printed on A4 with cutting marks.
- **Several layers at once.** Select, align, group into folders, duplicate and delete layers together; copy and paste them between projects and onto inserts.

### Changed

- New workspace layout: a context bar, a **Project** menu for disc setup, fields and inserts, zoom controls on the canvas, and one shared side panel in narrow windows.
- The print preview keeps Print, Done and the number of copies visible at the bottom; batch details open on demand.
- Message boxes match the Silverstock design.

### Fixed

- Paper preflight checks artwork and cutting marks against printer margins and refuses sheets with cutting marks only.
- Group order, Delete focus, part-tab arrow keys and alignment of cropped images behave as expected.

### Upgrading

- From 0.1.1 or later, use **Settings → Updates → Check now**. From 0.1.0, run the Windows installer once.
- Projects using inserts, fields, series, track lists or groups use a new project format that 0.2.2 and older cannot open. Plain disc designs still open in older versions.
- Windows tests used the print simulator. Physical checks of inserts and batches on the Canon TS700 are pending.

## 0.2.2 — pre-release (2026-12-07)

### Printing

- Reprints show the artwork stored with the original job before you confirm the quantity.
- Preflight checks the driver's disc media, tray and page, and prevents placement outside the printable page.
- Calibration follows the verified driver setup. Settings lets you apply an older calibration to a tray you measured.
- The File menu includes **Print jobs…**, and pending jobs are offered after crash recovery.

### Saving and editing

- Crash recovery is protected across windows. Older recovery files without a source stamp open as independent copies.
- Settings updates from separate windows are merged. Saving breaks typing undo coalescing, and assistant edits keep their own undo step when they interrupt a drag.
- Missing-font checks include SVG font shorthand. Light artwork text remains readable while editing.
- Improved keyboard navigation in the catalogue and menus. Crop controls include picture offsets, and the catalogue shows recent designs in shorter windows.

### Upgrading

- From 0.1.1 or later, use **Settings → Updates → Check now**. From 0.1.0, run the Windows installer once.
- Windows tests used the simulator and a read-only printer-driver check. Physical disc checks on the Canon TS700 are pending for this build.

## 0.2.1 — pre-release (2026-12-06)

### New
- **Rotate the background image.** Select the background and set *Rotation* in degrees, or turn it in 90° steps with the ↺ / ↻ buttons. The image turns about its own centre; *Reset position* sets it back to 0°. AI assistants can set it too.

### Fixed — printing
- One click on Print can never send two jobs, and Silverstock prints exactly the preview you checked.
- A printer setup the driver rejects now stops printing with a message instead of printing with wrong settings.
- A print job interrupted while it was being sent stays visible in the job list. Retrying it asks for the number of discs and reuses exactly the same image.
- Silverstock refuses to print an empty disc, or a disc whose hole lies outside the printable coating.
- In a small window, the print dialog keeps keyboard focus, and an invalid number of copies is ignored.

### Fixed — saving and recovery
- Edits you make while a save is still running are no longer lost; recovery keeps them.
- Changing a label while an update is downloading keeps your recovered work, and the update waits to install.
- Edits by an AI assistant are checked as a whole before they apply; centring on both axes is one undo step.

### Upgrading
- From 0.1.1 or later: Silverstock offers this update itself (or Settings › Updates › Check now).
- From 0.1.0: download and run this installer once over your installation; 0.1.0 cannot update itself.

### Known issues
- Projects with a rotated background open unrotated in Silverstock 0.2.0 and older.
- Tested on Windows 10 only.
- The installer is not code-signed, so Windows SmartScreen may warn. Choose **More info → Run anyway** if the SHA-256 checksum matches.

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
