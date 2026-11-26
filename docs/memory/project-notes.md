---
name: project-notes
description: "static app to fix uneven lighting on painting photos: files, correction modes, worker, export rules"
metadata:
  type: project
---

# Paintings Up — Project Memory

## What it is
Web app to fix uneven lighting on painting photos. Static HTML/JS/CSS, no build step.
Deployed on Vercel via GitHub repo `dpitch/paintings-up`.

## Architecture
- `index.html` — Main page, FR by default
- `app.js` — UI logic, drag/drop, sliders, before/after comparison, loading overlay
- `correction.js` — LAB color space utils + 4 correction modes (LAB Divide, RGB Divide, Additive, Levels) + highlight protection (Soft Shoulder, Highlight Guard, Brightness Lift)
- `lightmap.js` — Impl 1: border sampling + bilinear interpolation (main thread, used for re-renders)
- `lightmap2.js` — Impl 2: polynomial surface fitting (NOT loaded, kept on disk only — too slow, no better results)
- `worker.js` — Web Worker running sampleBorders + buildLightmap off main thread (duplicates LAB utils + lightmap code). Used for initial load so scan animation doesn't freeze.
- `export.js` — Download corrected image (JPEG, max 5000px, max 1.5MB) + lightmap (PNG). Filename = originalname-corrected.jpg
- `lang.js` — FR/EN i18n
- `style.css` — Light/dark theme via CSS vars, responsive

## Key decisions
- **Impl 2 (poly surface) abandoned** — slower and no better results than bilinear. Code stays in lightmap2.js but script tag removed from HTML.
- **Web Worker for initial processing** — sampleBorders + buildLightmap block main thread for seconds on large images. Worker keeps scan animation smooth. applyCorrection still runs on main thread (fast enough).
- **Loading overlay** — Shows blurred preview of painting + scan line (rAF-driven) + 4 step indicators. Fades out when done.
- **Export as JPEG** — iterates quality from 92% down by 5% steps until ≤1.5MB. Max dimension 5000px with high-quality resize.

## Plan history
- Original plan had 8 correction modes (Screen, Soft Light, Overlay, Gamma added). Only 4 were kept: LAB Divide, RGB Divide, Additive (Linear Light), Levels.
- Two lightmap approaches discussed: (1) border sampling + bilinear interp (used), (2) polynomial surface least squares (abandoned).

## User preferences
- Language: French
- Prefers clean, functional UI
- Wants smooth animations — no freezing during processing
- Downloads should keep original filename + "-corrected"
