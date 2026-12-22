# KC Metro Temporary Stop Tracker

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)
[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=seattle-bus-stop-changes)

Polls King County Metro's GTFS-Realtime service alerts feed every 30 minutes,
classifies alerts as **Stop Closure**, **Stop Relocation**, or **Route Change**,
and displays affected stops on an interactive Leaflet map — including upcoming
changes as well as ongoing ones.

## Live map

When hosted on GitHub Pages the map is updated automatically by a GitHub Actions
workflow twice an hour, at :25 and :55. These off-peak minutes avoid the busy
top of the hour on GitHub's scheduler and reduce load on the OneBusAway servers.

## Prerequisites

- Python 3.11+
- An [OneBusAway API key](https://onebusaway.org/api-key-request/) for the
  Puget Sound region (`api.pugetsound.onebusaway.org`)
- A [CARTO API key](https://carto.com/basemaps/apikey/) for the default basemap
  tiles (Voyager)

## Local setup

```bash
# 1. Copy and fill in your API keys
cp .env.example .env
#    → edit .env and set OBA_API_KEY=<your key> and CARTO_API_KEY=<your key>

# 2. Install Python dependencies
make install

# 3. Download King County Metro static GTFS (extracts stops.txt into data/)
make fetch-gtfs
```

> If `make fetch-gtfs` fails due to a URL change, download the GTFS zip
> manually from https://www.soundtransit.org/help-contacts/business-information/open-transit-data-otd/otd-downloads
> and run `unzip google_transit.zip stops.txt -d data/`.

## Running locally

```bash
# Start both the poller and the local web server in parallel
make all

# Or in two separate terminals:
make fetch   # polls every 30 min, writes data/active_alerts.geojson
make serve   # builds _site/ with your CARTO key, serves at http://localhost:8000
```

Open **http://localhost:8000/** in a browser. `make serve` reads `CARTO_API_KEY`
from `.env`; `_site/data` is a symlink to `data/`, so new alerts show up on refresh.

**Testing without an OBA key:** `make seed` writes realistic fake data so you
can develop against the map UI before your key arrives. Without a CARTO key,
switch to the OpenStreetMap layer in the layer control.

## Architecture

See `CLAUDE.md` for full conventions and field-level schema documentation.

| Path | Role |
|------|------|
| `worker/fetch_alerts.py` | GTFS-RT poller — classifies alerts, writes `data/active_alerts.geojson` |
| `worker/seed_data.py` | Writes fake GeoJSON for UI testing (`make seed`) |
| `web/index.html` | Leaflet SPA — reads the GeoJSON, auto-refreshes every 30 min |
| `data/stops.txt` | Static GTFS stops (downloaded by `make fetch-gtfs`) |
| `data/active_alerts.geojson` | Latest alert output — committed and served via Pages |
| `.github/workflows/refresh.yml` | Scheduled Actions workflow — keeps GeoJSON up to date |

## License

[MIT](LICENSE.txt) © 2026 Clayton Sasaki
