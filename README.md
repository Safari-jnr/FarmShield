# FarmShield

Agricultural threat reporting and mapping for Nigeria — tech solutions for sustainable agriculture and food security.

FarmShield lets farmers report threats (bandits, floods, pests, sick crops, dead animals), see verified threats on a map, check the safety status of an area, and earn points and badges for verified reports and check-ins. It also provides soil analysis by GPS location and email/in-app notifications.

## Features

- **Threat reporting** — submit reports with type, description, GPS coordinates, and an optional photo
- **Verified threat map** — Leaflet/OpenStreetMap map of verified threats near a location
- **Area safety check** — GREEN / YELLOW / RED risk level based on verified threats nearby
- **Rewards** — points, badge levels, and a leaderboard for active reporters
- **Check-ins** — location check-ins that earn points
- **Soil analysis** — soil health and crop recommendations by GPS location (simulated data; IoT sensor ingestion endpoint ready for ESP32/Arduino kits)
- **Notifications** — email and in-app alert history
- **Authentication** — register/login with phone number, token-based sessions

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, React Router, Leaflet / React Leaflet, Axios |
| Backend | Python, FastAPI, SQLAlchemy, Uvicorn |
| Database | PostgreSQL |
| Deployment | Render (`render.yaml`) |

## Project structure

```
backend/    FastAPI app (app/), tests, requirements.txt, .env.example
frontend/   React app (src/, public/), package.json, .env.example
API.md      Public API reference
render.yaml Render deployment config for the API
```

## Getting started

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # set DATABASE_URL and SMTP settings
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env   # REACT_APP_API_URL=http://localhost:8000
npm start
```

## API

See [API.md](API.md) for the full public API reference: authentication, safety checks, reports, rewards, check-ins, soil analysis, and notifications. All endpoints return JSON.

## Author

Adegboyega Faruq Adisa — [GitHub](https://github.com/Safari-jnr) · [Portfolio](https://oluwasafari.vercel.app)
