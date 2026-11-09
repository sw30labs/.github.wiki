---
id: basigstoke-view
name: BASINGSTOKE·VIEW
repo_path: ~/Documents/sw30labs/repos/basigstoke-view
remote_url: https://github.com/sw30labs/basigstoke-view.git
primary_language: JavaScript
framework: custom canvas + stdlib Python static server
category: miscellaneous-research
stacks: [cli]
ingested: 2026-11-09
last_commit_date: 2026-09-17
---

## Purpose
Local intelligence console permanently pointed at one town — Basingstoke, Hampshire (OS grid SU85). Inspired by gods-eye-view but inverted: everything about one place. Custom canvas engine (no Cesium/Leaflet). Zero npm runtime deps, zero API keys, zero tracking. `python3 server.py` → `http://127.0.0.1:8123`.

## Architecture
- Four lenses: TACTICAL, RELIEF (SRTM hillshade), RADAR (PPI + live aircraft), NIGHT OPS.
- `src/geo.js` — ENU projection, OSGB36 grid refs, Helmert/OSTN15 approximation.
- `src/terrain.js` — DEM load, Lambertian hillshade, marching-squares 10 m contours in-browser.
- `src/live.js` — OpenSky / USGS / Open-Meteo / CelesTrak TLE + SGP4 ISS pass solver.
- `src/main.js` — canvas renderer, radar scope, panels.
- `server.py` — static + allowlisted CORS proxy for CelesTrak on 127.0.0.1 only.
- Offline layers via `scripts/fetch_data.py` (SRTM, Overpass, Natural Earth) and `scripts/build_tles.py`.

## Dependencies
Python 3 for the static server; browser for the console. Optional `rasterio` only when rebuilding frozen terrain layers.

## CI/CD
`scripts/qa_headless.py` for headless QA. No GitHub Actions in tip.

## Entities and topics
- [[miscellaneous-research]]
- Tags: [cli, video]
