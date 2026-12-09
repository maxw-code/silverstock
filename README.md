# Silverstock — Disc Label Editor

Silverstock is a Windows editor for designing labels and printing them directly onto inkjet-printable CD, DVD and Blu-ray discs.

**[Download for Windows — 0.4.2 pre-release](https://github.com/maxw-code/silverstock/releases/download/v0.4.2/Silverstock_0.4.2_x64-setup.exe)** · [release notes and checksum](https://github.com/maxw-code/silverstock/releases/tag/v0.4.2)

> **Pre-release.** First discs have printed correctly on a Canon PIXMA TS705, but Silverstock is still a test build. Check the preview carefully before printing onto discs.
>
> From 0.1.1 on, Silverstock updates itself: it offers new versions in the app. If you have 0.1.0, install the latest version once by hand.

## What it does

- Start from a catalogue of your saved designs and templates, or from a blank disc.
- Design 120 mm disc labels: background, images (PNG, JPEG, SVG), straight and curved text with per-character formatting, rings, rectangles and lines.
- Repeat jobs: reopen a previous label, make a copy, change the date and print again — the original stays unchanged.
- Exact print preview, clipped to the printable area of your disc and printer.
- Standard and hub-printable discs, with your own stock sizes.
- Track lists from an audio folder or playlist, as a table, columns, a ring or a single line.
- Fields and disc series: each disc of a set gets its own title, date or disc number; batches print the series one disc at a time.
- Front inserts and back inlays for jewel cases, printed on A4 with cutting marks.
- Curves drawn with a pen tool or from arc and wave presets; outline, shadow, glow and gradient text effects.
- Image adjustments (brightness, contrast, saturation, black and white, sepia) and rounded or circle frames.
- QR codes, clipart, background patterns and more templates.
- Export a label as PNG or as a real-size PDF.

## Requirements

- Windows 10 or 11, 64-bit. The installer downloads the Microsoft Edge WebView2 Runtime if it is missing.
- First target printer: Canon PIXMA TS700 series, printing directly onto inkjet-printable discs. Ready-made settings for other Canon and Epson disc printers are included but untested.

The installer is not code-signed, so Windows SmartScreen may show a warning. Compare the file with the SHA-256 checksum on the release page before running it.

## Tested combinations

| Silverstock | Windows | Printer | Canon driver | Disc stock |
|---|---|---|---|---|
| 0.4.2 | Windows 10 22H2 | Simulator | — | Orbital After Hours disc and A4 previews verified |
| 0.4.1 | Windows 10 22H2 | Simulator and Microsoft Print to PDF | — | Physical disc checks pending |
| 0.4.0 | Windows 10 22H2 | Simulator and Microsoft Print to PDF | — | Physical disc checks pending |
| 0.3.0 | Windows 10 22H2 | Simulator | — | Physical disc and insert checks pending |
| 0.2.2 | Windows 10 22H2 | Simulator and read-only Windows driver checks | — | Physical disc checks pending |
| 0.2.1 | Windows 10 22H2 | not yet tested on hardware | — | — |
| 0.2.0 | Windows 10 Pro 22H2 | Canon PIXMA TS705 | 3.35.2.30 | calibration disc printed with a saved disc setup; the automatic disc setup is not yet confirmed on a disc |
| 0.1.1 | Windows 10 22H2 | not yet tested on hardware | — | — |
| 0.1.0 | Windows 10 22H2 | not yet tested on hardware | — | — |

## Printer driver

Install Canon's own Windows driver for your PIXMA printer from Canon's support site. Silverstock uses that driver. If you haven't saved a setup, Silverstock picks the driver's printable-disc media and disc tray automatically; you can still change them once in Silverstock's driver settings, and it reuses that setup for every disc.

## Release notes

See the [Releases](https://github.com/maxw-code/silverstock/releases) page and [CHANGELOG.md](CHANGELOG.md).
