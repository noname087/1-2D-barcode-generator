# 1-2D Barcode Generator (Modul)

Modul is a web app that makes 1D and 2D barcodes. It is a single HTML file with no build step and no server.

**Open `index.html` in a browser and it works.** It can also be hosted as-is on GitHub Pages.

## What it can make

**2D barcodes:** QR Code, Micro QR, Data Matrix, Aztec, PDF417, Han Xin, DotCode

**1D (linear) barcodes:** EAN‑13, EAN‑8, UPC‑A, Code 128, Code 39, ITF‑14, Codabar

## Features

- **Automatic scan check.** Every render is decoded back with ZXing, and the app tells you whether it scans and whether the data matches the original.
- **Content templates:** link, text (Thai supported, with a UTF-8 ECI marker), Wi‑Fi, vCard, email, SMS, map coordinates, and PromptPay (EMVCo/Thai QR Payment with CRC16).
- **Styling:**
  - 6 module shapes and 4 finder-pattern shapes
  - Solid color or gradient
  - Transparent background
  - Center logo (QR only): built-in SCAN ME, website and Wi‑Fi icons, or upload your own image
  - 6 preset looks
- **Frames with text (all code types):** bottom bar, top bar, speech bubble, pointer, caption, or corner brackets. The text can be up to 200 characters; Thai text wraps at word boundaries. In batch mode the second column becomes the text on each frame.
- **Color-contrast warnings**, including a warning for inverted codes (light modules on a dark background).
- **Check digits:** for EAN/UPC/ITF‑14 the check digit is calculated for you. Bar height is adjustable and the human-readable digits follow the standard layout.
- **Export:** PNG up to 4096 px, SVG, or copy the SVG.
- **Decode from an image:** drag a picture in or paste it.
- **Batch mode (many codes at once):** paste one code per line, or copy two columns from Excel (code + caption), or open a CSV/TXT file. Up to 1,000 items, using the current code type and style.
  - Download all as a ZIP of PNG or SVG files (with a CSV index)
  - Scan-check every item with ZXing and list the ones that fail
  - **Warehouse labels:** paste 4 columns from Excel (Part No., part name, quantity, location). Each label shows the Part No. large, the name, QTY and LOC, a Code 128 of the Part No., and a QR whose content you set with `{part}` `{name}` `{qty}` `{loc}` (default `{part}|{qty}|{loc}`). The layout fits the chosen sticker size, and the scan check reads both the QR and the Code 128.
  - Print A4 label sheets: presets for 24 (3×8), 21 (3×7), 14 (2×7), 40 (4×10), 65 (5×13), 8 (2×4) and full-page labels, or a custom layout in mm. Choose the starting label (for half-used sheets), copies per item, and a caption under each code. Print at 100% scale or save as PDF.

## Libraries (loaded from CDN)

- [bwip-js](https://github.com/metafloor/bwip-js) 4.5.1: barcode encoding
- [@zxing/library](https://github.com/zxing-js/library) 0.21.3: decoding and the scan check
- [JSZip](https://stuk.github.io/jszip/) 3.10.1: ZIP export in batch mode (loaded only when used)

## Notes

- This app replaces [QR Label Maker](https://github.com/noname087/qr-label-maker): its frames and center icons now live here.
- Frame and label text use the IBM Plex Sans Thai web font on screen and in print. Exported PNG files use a font installed on your computer instead, so the text may look slightly different.
- There is no browser-side checker for Han Xin, DotCode, or Micro QR. Test those with a real reader before use.
- On Data Matrix and Aztec, the dot, bar, and halftone shapes often fail to scan. The app reports this when it happens.
- EAN‑13 and other product barcodes for real retail use need a number issued by GS1 Thailand.
