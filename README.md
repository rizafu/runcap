# RUNCAP // 2026

**100% Client-Side Running Recap Studio** for generating animated Instagram **Reels / Stories (`9:16`, 1080×1920)** and **Feed Posts (`4:5`, 1080×1350)** from your GPS activity files—no login, no Strava OAuth limits, no cloud uploads.

**Live Studio:** [https://rizafu.github.io/runcap/](https://rizafu.github.io/runcap/)

---

## Features

- **100% In-Browser Privacy:** Your files never leave your device. Includes a **Privacy Trim (`0m–500m`)** slider to automatically crop start/end locations around your home.
- **Multi-Format Ingestion:** Drag and drop a **Strava Bulk Export `.zip`**, binary **`.FIT` / `.fit.gz`** (COROS, Garmin, Suunto, Wahoo), **`.GPX` / `.gpx.gz`**, or **`.TCX` / `.tcx.gz`**.
- **4 Instagram-Ready Templates:**
  1. **Route Tangle (Ink Pile):** All your routes layered and drawn simultaneously with ticking annual totals.
  2. **Photo HUD / Sticker:** Your starred Hero Run traced over a custom photo (with adjustable scrim) or exported as a **Transparent PNG Sticker**.
  3. **Contact Sheet (Route Grid):** Swiss editorial grid of up to 48 runs popping in chronologically.
  4. **Elevation Ridgeline:** Stacked *Unknown Pleasures*-style elevation profiles, sortable by **Top Climbs** or **By Date**.
- **IG Safe-Zone Guides:** Toggleable preview overlay marking Reels/Story safe margins (top `250px`, bottom `340px`, right `120px`)—never baked into exports.
- **High-Res PNG & 60fps MP4 Export:** Deterministic frame-by-frame **WebCodecs H.264 MP4** export (`8.0s @ 60fps`, silent for native Instagram Reels audio), with automatic `MediaRecorder` WebM fallback.

---

## How to Export Your Running Data

### Option A: Strava Bulk Export (`.zip`)
1. Open [Strava](https://www.strava.com) on desktop and go to **Settings → My Account → Download or Delete Your Account → Get Started**.
2. Click **Request Your Archive** and wait for the download link in your email.
3. Drag and drop the downloaded `.zip` file directly into **RUNCAP** (no need to unzip it).

### Option B: COROS / Garmin / Suunto (`.FIT` or `.GPX`)
1. Export individual or batch `.FIT` / `.GPX` / `.TCX` files from your watch companion app or web portal (COROS Training Hub, Garmin Connect, Suunto App).
2. Drag and drop the files (or `.gz` archives) directly into **RUNCAP**—you can add multiple batches with **+ Add More Files**.

---

## Local Development

Zero build step required. Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Edge (WebCodecs MP4 export requires a Secure Context such as `localhost` or HTTPS).

---

## Architecture

See [PLAN_AND_DESIGN.md](./PLAN_AND_DESIGN.md) for the full technical architecture, design tokens, and canvas template specification.
