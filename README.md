# EnviroWatch

Environmental enforcement intelligence dashboard for EPA analysts and policy researchers.

**Stack:** Python + FastAPI · Plain HTML + Alpine.js + Leaflet.js · SQLite · APScheduler · Ollama (mistral:7b)

---

## Setup

### 1. Install Ollama and pull the model

```bash
# macOS / Linux
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull mistral:7b

# Windows: download the installer from https://ollama.ai
```

### 2. Install Python dependencies

```bash
pip install fastapi uvicorn[standard] httpx apscheduler ollama aiosqlite
```

### 3. Run the server

```bash
# From the project root (the folder containing backend/ and frontend/)
uvicorn backend.main:app --reload --port 8000
```

### 4. Open in browser

```
http://localhost:8000
```

---

## Usage

| URL | Description |
|-----|-------------|
| `http://localhost:8000/` | Facility search + ranked list |
| `http://localhost:8000/facility/<id>` | Facility detail with risk breakdown, violations, air quality, memo |
| `http://localhost:8000/map` | Leaflet map with risk-colored markers |
| `GET /api/refresh?state=TX` | Manually re-fetch all data for a state |

### Search

- Enter a **US state abbreviation** (e.g. `TX`, `CA`) or a **ZIP code** (e.g. `77001`)
- Results are sorted by risk score (highest first)
- Risk badges: **RED** > 70 · **AMBER** 40–70 · **GREEN** < 40

### Risk score (0–100)

| Component | Max | Source |
|-----------|-----|--------|
| Violation recency | 25 | EPA ECHO (violations × 5) |
| Inspection gap | 25 | EPA ECHO (years since last × 5) |
| Satellite anomaly | 25 | OpenAQ NO₂/PM2.5 or Sentinel-5P CH₄ |
| EJ percentile | 25 | EJScreen national percentile ÷ 4 |

All four components are shown separately on the facility detail page so analysts can audit the score.

### AI enforcement memo

The **Generate enforcement memo** button calls Ollama locally (no external API, no cost). Requires Ollama running with `mistral:7b` pulled. Output streams via Server-Sent Events directly into the text box. Use **Copy to clipboard** to export.

---

## Data sources

All public, no API keys required.

| Source | Data | URL |
|--------|------|-----|
| EPA ECHO | Facilities, violations, inspections | https://echo.epa.gov/api/services/ |
| EPA EJScreen | Environmental justice scores | https://ejscreen.epa.gov/mapper/ejscreenRESTbroker.aspx |
| OpenAQ v3 | NO₂, PM2.5 air quality | https://api.openaq.org/v3 |
| Copernicus STAC | Sentinel-5P methane (CH₄) | https://catalogue.dataspace.copernicus.eu/stac/ |

API responses are cached in `envirowatch.db` (SQLite). The scheduler re-fetches all cached states every Sunday at 2 AM.

---

## Project structure

```
envirowatch/
├── backend/
│   ├── main.py          # FastAPI app + all API routes
│   ├── db.py            # SQLite schema + init
│   ├── scoring.py       # Risk score engine (transparent, no ML)
│   ├── memo.py          # Ollama SSE memo generation
│   ├── scheduler.py     # APScheduler weekly refresh
│   └── ingest/
│       ├── echo.py      # EPA ECHO fetcher + SQLite upsert
│       ├── ejscreen.py  # EJScreen percentile fetcher
│       ├── openaq.py    # OpenAQ 30-day air quality averages
│       └── sentinel.py  # Copernicus STAC methane scene fetch
├── frontend/
│   ├── index.html       # SPA: facility list + detail view
│   ├── map.html         # Leaflet map
│   └── static/
│       └── app.js       # Alpine.js component logic
├── requirements.txt
└── README.md
```
