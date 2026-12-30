# RUNCAP // 2026 — Product Plan, Design System & Antigravity Handoff

## 1. Executive Summary
**RUNCAP // 2026** is a 100% client-side, zero-backend web studio for generating animated 2026 running recaps optimized for **Instagram Stories, Reels (9:16), and Feed Posts (4:5)**.

- **Core Differentiator:** No Strava OAuth API limits, no map tile servers, no cloud uploads. Everything runs locally in the browser from a single static HTML file (`index.html`).
- **Deployment Target:** GitHub Pages (static hosting over HTTPS, which also satisfies the Secure Context requirement for browser `WebCodecs` H.264 MP4 encoding).

## 2. Repository Structure & GitHub Pages Plan

### Target Repository Layout
```text
runcap/
├── index.html            # Self-contained client-side studio app
├── PLAN_AND_DESIGN.md    # Product specification & design system
└── README.md             # User-facing quickstart & Strava export instructions
```

### Deployment Steps (GitHub Pages)
1. Place the self-contained app at `index.html` in the repository root.
2. Push to the `main` branch.
3. In GitHub **Repository Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)`
4. Verify the live HTTPS URL (`https://rizafu.github.io/runcap/`).
5. *(Optional)* Add a `CNAME` file if using a custom domain.

## 3. Technical Architecture

### External Dependencies (CDN ES Modules — Zero Build Step)
- **Tailwind CSS (Play CDN):** Studio UI styling.
- **Google Fonts:** `Syne` (Display), `Space Grotesk` (UI/Telemetry), `JetBrains Mono` (Data/Labels).
- **`fflate@0.8.2` (jsDelivr ESM):** In-browser `.zip` extraction and `.gz` decompression.
- **`mp4-muxer@5.1.3` (jsDelivr ESM, lazy-loaded on export):** Muxes WebCodecs H.264 chunks into a fast-start `.mp4`.

### Client-Side Data Ingestion Pipeline
- **Supported Formats:**
  - **Strava Bulk Export `.zip`:** Extracts `activities.csv` via an RFC-4180 quoted-field CSV parser, matches referenced activity files (`.fit.gz`, `.gpx.gz`, `.tcx.gz`), and retains non-GPS/indoor runs in annual totals.
  - **Binary `.FIT` / `.fit.gz`:** Pure-JS `DataView` parser (no Node `Buffer`). Handles definition messages, compressed timestamp headers, Session (Msg 18) & Record (Msg 20) fields, semicircle-to-degree conversion, enhanced altitude, HR, and Developer Data Field byte-skipping (critical for COROS/Garmin exports).
  - **`.GPX` / `.gpx.gz` & `.TCX` / `.tcx.gz`:** Native browser `DOMParser` XML extraction.
  - **Demo Mode:** Built-in seeded 28-run 2026 season generator so users can test styles immediately.
- **Geometry & Privacy Processing:**
  - **Privacy Trim (`0m–500m`):** Crops start and end trackpoints by cumulative Haversine distance before projection (safely capped for short runs).
  - **2D Projection:** Cosine-corrected equirectangular projection normalized to `[0, 1]` preserving aspect ratio.
  - **Simplification:** Douglas-Peucker algorithm reduces each route to `≤ 180` points for 60fps Canvas performance.
  - **Elevation Smoothing:** `3.0m` deadband filter for elevation gain + 64-bucket resampled elevation profile.

## 4. Design System & Instagram Specifications

### Studio UI Tokens
- **Theme:** Dark editorial studio (`#09090b` background, `#18181b` surfaces, `#27272a` borders).
- **Primary Accent:** Volt Lime (`#D2FF28`).
- **Layout:** Left 3-tab control sidebar (`1. Data`, `2. Style`, `3. Export`) + Center live-scaled Canvas stage with playback scrubber and safe-zone toggle.

### Curated Canvas Palettes (+ Custom Accent Picker)

| Palette ID | Background | Accent | Text | Mode |
| :--- | :--- | :--- | :--- | :--- |
| `carbon-volt` | `#0A0B0D` | `#D2FF28` | `#F4F6F8` | Dark |
| `strava-flare` | `#0D0D0F` | `#FC4C02` | `#FAFAFA` | Dark |
| `alpine-ice` | `#08121E` | `#38BDF8` | `#F0F9FF` | Dark |
| `editorial-paper` | `#F4EFE6` | `#D9381E` | `#18181B` | Light |
| `midnight-rose` | `#110A14` | `#FB7185` | `#FDF2F8` | Dark |

### Instagram Canvas Resolutions & Safe Zones
- **Reels / Story (`9:16`):** `1080 × 1920`
  - **Safe Margins (enforced in all templates):** Top `250px` (profile/progress bar), Bottom `340px` (captions/reply), Right `120px` (Reels action buttons).
  - Toggleable `IG Safe` visual overlay in preview (never rendered into exports).
- **Feed Post (`4:5`):** `1080 × 1350`

## 5. The 4 Core Visual Templates
All templates implement a single deterministic render contract: `renderFrame(ctx, W, H, t)` where `t ∈ [0, 1]` over an `8.0s` animation cycle.

- **Route Tangle (`tangle`) — Reels / Story**
  - Overlays all filtered GPS routes centered on the same canvas box (`lighter` blend on dark, `multiply` on light).
  - Highlights top 3 efforts in the accent color with glow; animates all routes `0% → 100%` while annual Distance, Elevation, Runs, and Hours tick up.
- **Photo HUD / Sticker (`hud`) — Story / Transparent PNG**
  - Features the user-starred **Hero Run** with a glowing animated route trace, pulsing lead dot, elevation sparkline, Distance, Gain, Pace, Time, and Avg HR (if present).
  - Supports custom background photo upload with adjustable dark scrim (`0%–85%`) or Transparent PNG Sticker mode.
- **Contact Sheet (`grid`) — 4:5 Post / Story**
  - Swiss editorial grid displaying up to 48 GPS routes (30 on 4:5), popping in chronologically with top 3 runs accented and annual totals in the footer.
- **Elevation Ridgeline (`ridgeline`) — Trail / Climbs**
  - Stacked *Unknown Pleasures*-style elevation profiles of the top 16–18 runs.
  - Supports sorting by **Top Climbs** (highlights top 3 with `+m` labels) or **By Date**.

## 6. Export Engine
- **High-Res PNG:** Renders at native `1080×1920` or `1080×1350` (honors Transparent Sticker mode).
- **Reels MP4 (`8.0s @ 60fps`):**
  - **Primary:** WebCodecs `VideoEncoder` (`avc1.640028`, `10 Mbps`) + `mp4-muxer` stepping deterministically frame-by-frame (480 frames, zero dropped frames, silent for native IG Reels audio).
  - **Fallback:** Automatic `MediaRecorder` (`video/webm`) if `VideoEncoder` is unavailable.
