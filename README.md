# Manhattan Beach Pier Holiday Fireworks 2026 — 3D Cinema Suite (v1.0)

Standalone, photorealistic Three.js WebGL2 3D digital twin and satellite fly-through of the **38th Annual Skechers Manhattan Beach Holiday Fireworks** (Sunday, December 13, 2026).

## Included Files
- `mb2026_photoreal_flythrough.html` — Complete self-contained v1.0 WebGL2 Cinema Suite (single HTML file).
- `index.html` — Static-host entry launcher (for GitHub Pages, Netlify, or Cloudflare Pages).
- `show_chapters.json` — Machine-readable manifest of all 18 chapters, Rack 46 & 48 windows, 9 soundtrack tracks, 8 cameras, and pier geo-coordinates.
- `youtube_chapters.txt` — Copy-paste YouTube Studio chapter timestamps for `https://youtu.be/OyOo3E-z1fY`.
- `serve_local.py` — Zero-dependency Python 3 local server for running smoothly on desktop.

## Quick Start
1. **Local Server (Recommended):**
   ```bash
   python3 serve_local.py
   ```
   Opens `http://127.0.0.1:8080/mb2026_photoreal_flythrough.html` automatically.
2. **Direct File / Static Host:**
   Upload all files to GitHub Pages, Netlify, or Cloudflare Pages, or open `mb2026_photoreal_flythrough.html` in a modern WebGL2 browser (Chrome, Edge, Safari, Firefox).

## Key Features
- **Hardened Zero-Glare HDR Pipeline:** `HalfFloatType` HDR `EffectComposer`, calibrated `UnrealBloomPass`, `OutputPass`, and `FinalFilmPass` with real-time iris auto-exposure damping and zero-NaN GLSL shaders.
- **Strictly Zero-Bloom Pacific Ocean:** 7 non-harmonic Pacific swells, 3-octave domain-warped capillary ripples, drifting wind-gust roughness, pier/Roundhouse shadow occlusion, dual-line breaking surf, and soft-knee Reinhard compression capped strictly below bloom threshold.
- **Dual-Ring Esri World Imagery Terrain:** Zoom-17 + Zoom-15 satellite tiles aligned to Manhattan Beach Pier (`33.88472° N, -118.41092° W`, `246.2°` WSW, `928 ft`) with offline procedural coastline fallback and Palos Verdes Peninsula night silhouette.
- **360° December 13, 2026 Coastal Night Context:** 17% Waxing Crescent Moon, 1,400 stars, LAX west-flow departure strobes, 9 bobbing offshore spectator boats outside the 1,000 ft safety perimeter, and Skechers Snow Park plaza lights.
- **20 Zero-GC Pyrotechnic Archetypes:** Rising lift-charge comets from physical pier mortar racks, brief ignition sparks, salute Fresnel shockwave halos, tapered volumetric quad ribbon trails, mid-burn color shifts, and dual-layer Ekman wind-sheared smoke across all 18 chapters (`00:00–16:45`).
- **3D Spatialized Audio + BYOA Sync:** Built-in 9-track timecode-synced holiday soundtrack through a 3D `PannerNode` Pier PA bus, speed-of-sound delayed pyro SFX, 4-bar `AnalyserNode` EQ, and a local audio file loader (`MP3/WAV/M4A/OGG`) with `±15.0s` (`0.1s` step) sync offset.
- **Director Tools:** In-browser 60fps `MediaRecorder` video clip export (`V`), clean PNG snapshot (`P`), shareable `#t=&cam=` deep links, toggleable 3D Pier & Safety Telemetry (`T`), and mobile Free-Fly virtual thumbstick.

## Keyboard Shortcuts
| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `1` – `8` | Switch camera presets |
| `W A S D` / `Q E` / `Shift` | Move / Up-Down / Boost in `[8] Free Fly` |
| `←` / `→` | Scrub -5s / +5s |
| `H` | Toggle Cinema Mode (hide UI) |
| `T` | Toggle 3D Pier & Safety Telemetry |
| `M` | Mute / Unmute Audio |
| `P` | Save Clean PNG Snapshot |
| `V` | Start / Stop 60fps Video Clip Recording |
| `C` | Toggle 18-Chapter Drawer |
