# SENTINEL

AI-assisted urban waterlogging intelligence platform. "Small signals. Smarter warnings. Safer communities."

## Workflow

1. **Citizen submission (`/report` -> `POST /api/reports`):** Users submit descriptions, optional severity (1-5), address, GPS coordinates, and observation time. Backend EXIF-stripped photo upload (`POST /api/reports/upload-photo`) is built; frontend photo picker UI and automatic address geocoding are planned.
2. **Backend analysis (`backend/app/analysis/`):** Intake triggers `scikit-learn` severity classification, rule-based location/depth/time extraction, cosine-similarity duplicate checks (`HashingVectorizer` TF-IDF mode; `sentence-transformers` optional/planned), and composite confidence scoring.
3. **Geotagging and clustering (`POST /api/incidents/cluster`):** Geo-referenced reports within 300 m and 72 h are grouped via Haversine distance, multi-factor pair matching, and connected-component clustering; unmapped reports remain unplotted.
4. **Missing-Signal Detector and prioritisation (`backend/app/prioritisation/`):** Incidents get a 0-100 score across 6 weighted factors and 8 deterministic audit checks (`MS-LOC` to `MS-PHOTO`). Live Doppler/rain-gauge weather ingestion (`MS-WX`) is planned.
5. **Map dashboard and verification (`/`, `/map`, `/incidents/:id`):** Interactive Leaflet views display reports, cluster buffers, priority breakdowns, missing-signal flags, human verification transitions (`PATCH /api/incidents/{id}/verification`), and GeoJSON/CSV exports.

## Tech Stack

- **Frontend:** React 19, TypeScript 6, Vite 8, Tailwind CSS v4, React Router v7, Leaflet / React Leaflet, Lucide icons, Vitest
- **Backend:** Python 3.14, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2, Pillow, Pytest
- **Database:** SQLite (`backend/sentinel.db`)
- **ML Libraries:** `scikit-learn` (`TfidfVectorizer`, `LogisticRegression`, `HashingVectorizer`), `joblib`, `numpy` (`sentence-transformers` optional/planned)

## Setup

**Prerequisites:** Node.js >= 20 (tested `v24.21.0`), npm >= 10 (tested `12.2.0`), Python 3.11-3.14 (tested `3.14.6`; 3.11-3.12 recommended for PyTorch), Git.

Create root `.env` once (set `VITE_USE_MOCK_API=false` in `.env` to use the live backend):

```powershell
Copy-Item .env.example .env
```

**Backend (VS Code PowerShell Terminal 1):**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m app.seed
python run.py
```

**Frontend (VS Code PowerShell Terminal 2):**

```powershell
cd frontend
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://127.0.0.1:8000`
- API Docs (Swagger): `http://127.0.0.1:8000/docs`
- Health Check: `http://127.0.0.1:8000/api/health`
