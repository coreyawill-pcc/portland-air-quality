# Portland Air Quality Map

A static Leaflet map (GitHub Pages) of air quality around Portland, OR, built
for the Cully neighborhood with Neighbors for Clean Air. It combines live
PurpleAir sensor readings, modeled AQI, ArcGIS Online reference layers, and
animated "downwind footprints" for DEQ-permitted facilities.

There is no server. A scheduled GitHub Action fetches PurpleAir data into a
JSON file, and the page reads that file plus public services directly from the
browser.

## How it fits together

```
GitHub Action (every 15 min, .github/workflows/purpleair.yml)
  └─ scripts/fetch_purpleair.py
       ├─ GET api.purpleair.com/v1/sensors (bounding box, outdoor, last hour)
       ├─ EPA correction + PM2.5 → AQI
       └─ writes sensors.json → force-pushed as a single commit to branch `data`

index.html (GitHub Pages, main branch)
  ├─ raw.githubusercontent.com/<owner>/<repo>/data/sensors.json  (PurpleAir)
  ├─ Open-Meteo air-quality API (modeled CAMS AQI, alternate source)
  ├─ ArcGIS Online FeatureServers via esri-leaflet (SVI/cancer by tract,
  │   schools/parks, Cully housing, Cully boundary, affordable housing, DEQ sites)
  └─ wind_stats.json (static, from wind_stats.py) → animated downwind wedges
```

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole front end: Leaflet 1.9.4 + esri-leaflet 3, inline JS/CSS |
| `scripts/fetch_purpleair.py` | Fetches sensors, corrects PM2.5, computes AQI, keeps 7 days of ~hourly history. Standard library only |
| `.github/workflows/purpleair.yml` | Runs the fetch every 15 min (plus a manual "Run workflow" button) and publishes `sensors.json` to the `data` branch |
| `wind_stats.json` | Precomputed wind roses for PDX and Troutdale (TTD), 2005–2024, from `wind_stats.py` (lives in the GIS project, not this repo) |

## PurpleAir pipeline

- **Area:** bounding box `nwlng -122.85, nwlat 45.65, selng -122.47, selat 45.43` (WGS84).
- **Filters:** outdoor sensors only (`location_type=0`), reported within the last hour (`max_age=3600`).
- **Fields requested:** `name, latitude, longitude, pm2.5_cf_1, humidity` (`sensor_index` comes back by default).
- **Correction:** US EPA PurpleAir correction, `PM2.5 = 0.524·cf_1 − 0.0862·RH + 5.75` (applied below 343 µg/m³; raw value above that).
- **AQI:** US EPA PM2.5 breakpoints (2024 revision, 0–9.0 µg/m³ = Good).
- **History:** carries forward the previous run's `hist` arrays, appends a point if ≥55 min since the last one, drops points older than 7 days.
- **Publishing:** the `data` branch is re-created and force-pushed each run, so it always holds exactly one commit (no history bloat on `main`).

### `sensors.json` schema

```json
{
  "updated": 1796239237,            // Unix seconds (UTC)
  "sensors": [
    {"id": 3404, "name": "Woods Park", "lat": 45.45524, "lon": -122.72118,
     "aqi": 32, "pm": 5.7,          // corrected PM2.5, µg/m³
     "hist": [[1795636427, 11], ...] // [unix seconds, AQI], ~hourly, 7 days
    }
  ]
}
```

## Setup

1. **Secret:** add a PurpleAir *read* key as the repository secret `PURPLEAIR_API_KEY` (Settings → Secrets and variables → Actions).
2. **Actions:** make sure workflows are enabled and that `GITHUB_TOKEN` has write access (the workflow requests `contents: write`).
3. **Pages:** serve `index.html` from the `main` branch. On `*.github.io` the page derives the `sensors.json` URL itself; anywhere else, set `DATA_URL_OVERRIDE` in `index.html`.
4. **Run locally:** `PURPLEAIR_API_KEY=... python3 scripts/fetch_purpleair.py prev.json sensors.json` (`prev.json` can be `{}`).

## Downwind footprints (web)

For each DEQ site the page draws 16 wedges (22.5°, 2,000 m), colored by the %
of hours the wind blows toward that sector at the nearer station (PDX or TTD),
animated by month or hour of day. It shows wind frequency only: it is a
screening illustration, not a dispersion model (no emission rates, stack
heights, or terrain).

## Known issues / to do

- **Update cadence.** GitHub's scheduler is best-effort; 15-minute cron jobs on free public repos are often delayed or skipped. The `hist` timestamps show gaps of 7–17 hours. Options: an external scheduler calling the `workflow_dispatch` API every 15 min, or a small cloud function.
- **Direction binning.** ASOS reports direction in 10° steps; nearest-sector binning over-weights N/E/S/W. `wind_stats.py` has `BIN_MODE = "split"` to fix this; confirm which mode produced the current `wind_stats.json` and regenerate if needed.
- **Consistency with the ArcGIS Pro layers.** The Pro footprints use 1,500 m wedges and 2010–2025 data; the web map uses 2,000 m and 2005–2024. Pick one and align both.
- **EPA correction scope.** Uses the low-concentration equation only; EPA's full 2021 correction adds a piecewise fit for smoke-level concentrations.
