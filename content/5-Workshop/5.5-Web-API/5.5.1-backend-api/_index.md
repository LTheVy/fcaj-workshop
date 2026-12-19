---
title : "Backend API Design, Freshness Checks, and Local Tests"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---

#### Objective

Understand the 3 public API routes, `freshness.py` re-evaluation rules, and verify both the Python backend (`unittest`) and React/Vite frontend (`npm run lint`, `npm run build`) locally before deploying to AWS.

#### 1. Public API Routes and HTTP Status Codes

`backend/src/handlers/api_handler.py` handles `GET /regions/{id}/{resource}`:

| Endpoint | Returned Payload |
|---|---|
| `GET /regions/{id}/briefing` | Full regional briefing (price, weather, windows, water balance, verification, advice) |
| `GET /regions/{id}/price` | Latest price, session delta, `SMA7`, `SMA30`, and timestamps |
| `GET /regions/{id}/weather` | Current weather, hourly forecast, `weatherWindows`, `verification`, `waterBalance` |

HTTP status conventions:

+ **`200 OK`:** Valid briefing, or expired/stale data that still has displayable fields (`STALE` / `UNAVAILABLE`). Every response sets `Cache-Control: no-store`.
+ **`404 Not Found`:** Invalid route or unknown `regionId`.
+ **`405 Method Not Allowed`:** Any method other than `GET`.
+ **`503 Service Unavailable`:** No usable data available.

#### 2. Repository Modes and Region Mapping

In `backend/src/repositories/dynamodb_repository.py`, `REGION_DEFINITIONS` exposes all 5 weather stations (`dl-bmt`, `dl-bh`, `dn-gn`, `ld-dl`, `gl-pl`) while keeping backwards compatibility for the 4 province IDs (`dak-lak`, `dak-nong`, `lam-dong`, `gia-lai`). Under `REPOSITORY_MODE=dynamo`, the Lambda reads `Configuration` (`REGIONS` / `REGION#<weatherRegionId>`) and `RegionalInsights` (`REGION#<weatherRegionId>` / `BRIEFING#LATEST`), then `services/freshness.py` re-checks `expiresAt`, `generatedAt` (> 60 min → `STALE`, > 120 min → `UNAVAILABLE`), and weather timestamps (> 4 h → `STALE`, > 6 h → `UNAVAILABLE`).

#### 3. Run Python Backend Unit Tests

Navigate to `web-api/`, create a Python 3.12 virtual environment, and run `unittest`:

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
python -m unittest discover -s backend/tests -p "test_*.py" -v
```

**Expected result:** All **12** test cases (`test_api_handler.py`, `test_dynamodb_repository.py`, `test_freshness.py`) pass (`Ran 12 tests ... OK`).

![TV3 Backend Tests](/images/5-Workshop/5.5-Web-API/tv3-backend-tests.png)

#### 4. Lint and Test-Build the Frontend Locally

Move into `web-api/frontend/`, install dependencies cleanly, lint, and build:

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api\frontend
npm ci
npm run lint
npm run build
```

**Expected result:** `npm run lint` exits cleanly and `npm run build` produces `dist/` (`dist/index.html`, `dist/assets/...`).

![Frontend Local Build](/images/5-Workshop/5.5-Web-API/frontend-local-fixture.png)
