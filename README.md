# GIF Editor

A browser-based GIF editor: load a GIF, trim it, add text, apply filters and padding, then download the edited GIF. Everything runs locally in your browser; nothing is uploaded.

[![Live demo](https://img.shields.io/badge/live%20demo-mrhakan.github.io%2FgifEditor-22c55e?style=for-the-badge&logo=githubpages&logoColor=white)](https://mrhakan.github.io/gifEditor/)
![JavaScript](https://img.shields.io/badge/javascript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)

![GIF Editor with a loaded GIF and a text layer](docs/screenshot.webp)

## Features

- **Load**: drag and drop a `.gif` or pick a file; shows dimensions, frame count, duration and file size
- **Trim and scrub**: play/pause, step through frames and choose a start and end frame
- **Text layers**: add as many as you like, edit the text, then drag each one on the preview to position it
  - 21 fonts (Inter, Roboto, Impact, Anton, Bebas Neue, Lobster, Permanent Marker, ...)
  - size, color, alignment, bold, italic, drop shadow (adjustable blur) and outline (color and width)
- **Filters** with individual reset buttons: brightness, contrast, saturation, grayscale, sepia, invert
- **Padding**: top, right, bottom and left margins with a background color
- **Export**: renders every frame in the selected range with all edits, keeps each frame's original delay, shows progress and downloads the new GIF

## Usage

Open the [live demo](https://mrhakan.github.io/gifEditor/), or run it locally:

```bash
git clone https://github.com/MrHakan/gifEditor.git
cd gifEditor
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Use a local server rather than opening `index.html`
directly: the GIF encoder runs in a Web Worker (`gif.worker.js`), which browsers block on `file://` pages.

An internet connection is needed on first load: the GIF libraries and fonts come from CDNs.

## How it works

1. [omggif](https://github.com/deanm/omggif) decodes the GIF into full frames (handling frame disposal) and their delays.
2. The preview is drawn on an HTML canvas; filters are applied per pixel and text with the Canvas 2D API.
3. On export, each frame is composed again at full size (padding, filtered frame, text) and passed to [gif.js](https://github.com/jnordberg/gif.js), which encodes the GIF in two Web Workers.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Layout and controls |
| `app.js` | Parsing, playback, text layers, filters, padding and export |
| `style.css` | Styling |
| `gif.worker.js` | gif.js encoder worker |

## License

GPL-3.0. See [LICENSE](LICENSE).
