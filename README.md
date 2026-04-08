# ASCII CAM

> Real-time webcam → ASCII art renderer. Day 23 of [#30AppsIn30Days](https://x.com/likhith1542).

**🔴 Live:** [likhith1542.github.io/ascii-cam](https://likhith1542.github.io/ascii-cam)

---

## What is it?

ASCII CAM transforms your webcam feed into live ASCII art running entirely in the browser — no install, no backend, no dependencies. Every frame of your camera is sampled, converted to characters, and painted to a canvas at up to 60fps.

---

## Features

| Feature | Detail |
|---|---|
| **8 Character sets** | Classic, Dense, Blocks, Minimal, Binary, Braille, Hex, Symbols |
| **6 Color modes** | Green phosphor, Amber, Blue, Red, White, Full RGB |
| **Video recording** | Records the ASCII output as WebM (VP9 + Opus audio) |
| **Mic audio** | Microphone captured alongside the ASCII video |
| **Edge detection** | Sobel operator applied per-frame for outline rendering |
| **Mirror / Invert** | Flip horizontally, invert luminance |
| **Brightness & Contrast** | Per-frame adjustments with live sliders |
| **CRT scanlines** | Toggleable retro overlay |
| **Export PNG** | Snapshot the current frame as a PNG |
| **Export TXT** | Download the ASCII art as a plain text file |
| **Copy ASCII** | One-click clipboard copy of current frame |
| **Auto-fit** | ASCII fills the full canvas — recomputes on resize |
| **Zero dependencies** | Single HTML file, no npm, no build step |

---

## How it works

### 1. Capture — WebRTC → hidden canvas

When you click **Start Camera**, the browser calls `getUserMedia` to get the webcam stream (and optionally microphone). Each animation frame, the video element is drawn onto a small hidden `<canvas>` at the target resolution (e.g. 120 columns wide):

```
webcam stream → <video> → ctx.drawImage(vid, 0, 0, cols, rows)
```

The canvas is sized to exactly `cols × rows` pixels — each pixel represents one character cell.

### 2. Sample — pixel luminance → character index

`getImageData` reads the raw RGBA bytes from the canvas. For each pixel:

1. Luminance is computed: `lum = 0.299·R + 0.587·G + 0.114·B`
2. Brightness and contrast adjustments are applied
3. Luminance is mapped to a character index: `ci = round((lum / 255) × (charset.length - 1))`
4. The character is looked up from the active charset (e.g. `" .,:;i1tfLCG08@#"`)

Darker pixels → early characters (spaces, dots). Brighter pixels → denser characters (`@`, `#`, `█`).

For **color modes**, the same pixel's RGB values are passed through a color function:
- Green phosphor: `hsl(140, 100%, lum%)`
- Full RGB: `rgb(r, g, b)` — each character gets the original pixel color

For **edge mode**, a Sobel operator computes the gradient magnitude across neighboring pixels before the charset mapping — outlines light up, fills go dark.

### 3. Render — canvas fillText (zero DOM)

Rather than building HTML `<span>` elements (which causes layout thrashing), every character is painted directly onto a `<canvas>` display element using `ctx.fillText()`:

```js
ctx.font = `${fontPx}px 'Share Tech Mono', monospace`;
// for each run of same-colored characters:
ctx.fillStyle = color;
ctx.fillText(ch, x, y);
```

This is GPU-accelerated text rendering with zero DOM manipulation — the reason the feed stays smooth even at high column counts.

### 4. Auto-fit — fills the canvas edge to edge

On start and on every window resize, `computeAutoFit()` derives the font size from the panel width divided by the density slider value, then recomputes columns to exactly fill the width. Rows are computed from panel height divided by font size. The ASCII always fills the entire black area.

### 5. Recording — canvas captureStream + MediaRecorder

When you hit **Record**, the app:

1. Calls `recCv.captureStream(30)` on a dedicated offscreen recording canvas
2. Adds the mic audio track from the separately-captured `audioStream`
3. Starts a `MediaRecorder` with `video/webm;codecs=vp9,opus`
4. Each render frame, the ASCII is painted onto `recCv` using the same `fillText` pipeline
5. On stop, all `ondataavailable` chunks are assembled into a `Blob` and auto-downloaded

The recording canvas is separate from the display canvas so its resolution stays fixed for the duration of the recording regardless of window resizing.

---

## Project structure

```
ascii-cam/
├── index.html                    # Landing page
├── app/
│   └── index.html                # The app (self-contained)
├── .github/
│   └── workflows/
│       └── deploy.yml            # GitHub Pages auto-deploy
└── README.md
```

---

## Deploy to GitHub Pages

```bash
git init
git add -A
git commit -m "feat: ASCII CAM - Day 23 #30AppsIn30Days"
git remote add origin https://github.com/likhith1542/ascii-cam.git
git branch -M main
git push -u origin main
```

Then: **GitHub repo → Settings → Pages → Source → GitHub Actions**

Every push to `main` auto-deploys. Live at:
```
https://likhith1542.github.io/ascii-cam/        ← landing page
https://likhith1542.github.io/ascii-cam/app/    ← the app
```

---

## Run locally

No build step needed:

```bash
# macOS
open index.html

# any local server
npx serve .
python3 -m http.server 8080
```

> Note: Camera/mic access requires `localhost` or `https` — won't work from `file://` in some browsers. Use a local server.

---

## Tech stack

- **Vanilla JS** — no frameworks
- **Canvas 2D API** — `fillText` for rendering, `getImageData` for sampling
- **WebRTC** — `getUserMedia` for camera + mic
- **MediaRecorder API** — video recording with audio
- **Web Fonts** — Share Tech Mono (rendering), Bebas Neue (UI)

---

Built by [Likhith](https://likhith.co.in) · [X / Twitter](https://x.com/likhith1542) · #BuildInPublic · #IndieHacker