---
title : "Analysis Engines, Reliability Gate, and BRIEFING Schema"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

#### Objective

Understand TV2's 6 domain engines, the `Reliability Gate` freshness policy, and the `BRIEFING#LATEST` schema, and run all TV2 unit tests locally before deploying to AWS.

#### 1. Understand the 6 Domain Engines

Under `analytics/src/engines/`, TV2 implements 6 focused engines orchestrated by `src/services/pipeline.py`:

1. **`price_analytics.py`:** Computes latest price, session delta (`deltaVndPerKg`, `deltaPct`), `SMA7`, and `SMA30`. Returns `null` with `INSUFFICIENT_SESSIONS` when fewer than 7 or 30 sessions exist (never interpolating). Emits a `PRICE_CHANGE` candidate only when `trigger_market_date` matches the latest session and at least 2 valid sessions exist.
2. **`weather_window.py`:** Finds contiguous daytime hourly blocks (`06:00–17:59` VN time, minimum `3` hours, rain probability ≤ `30%`, precipitation `0.0 mm`) with strict 1-hour continuity (`next_dt - prev_dt == 3600s`).
3. **`water_balance.py`:** Sums `totalEt0Mm - totalRainMm` over consecutive `7` and `14` calendar days from ERA5 reanalysis; returns `INSUFFICIENT_DATA` if any calendar day is missing.
4. **`verification.py`:** Calculates Accuracy, Rain Recall (`1.0 mm` threshold), Temperature MAE, and Rain MAE at `24`, `48`, and `72`-hour lead times once at least `30` valid pairs exist (`VERIFICATION_MIN_SAMPLES`).
5. **`rule_engine.py`:** Evaluates `APPROVED` rules from `Configuration` against current month, live rain, 24h forecast rain, dry windows, and 7-day water deficit.
6. **`reliability.py` (Reliability Gate):** Derives overall briefing status from `SourceData` freshness:
   + `CURRENT`: > `60` min → `STALE`; > `120` min → `UNAVAILABLE`.
   + `FORECAST`: > `240` min (4 h) → `STALE`; > `360` min (6 h) → `UNAVAILABLE`.
   + Primary/secondary source conflict → `CONFLICT`.
   + Any non-`FRESH` status suppresses rain-sensitive advice (`sensitiveToRain`) and restricts actionable `weatherWindows`.

#### 2. Set Up Virtual Environment and Run Local Unit Tests

Move into `analytics/`, create a Python 3.12 virtual environment, and run `pytest`:

```powershell
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pytest tests/ -v
```

**Expected result:** All **19** TV2 unit tests pass (`19 passed`).

![TV2 Pytest Pass](/images/5-Workshop/5.4-Analytics/tv2-pytest-pass.png)

#### 3. `BRIEFING#LATEST` Structure in `RegionalInsights`

| Attribute | Meaning |
|---|---|
| `PK` / `SK` | `REGION#<weatherRegionId>` / `BRIEFING#LATEST` |
| `version` | Monotonically increasing integer on each recomputation |
| `status` | `FRESH` \| `STALE` \| `UNAVAILABLE` \| `CONFLICT` |
| `modelFreshness` | `KNOWN` \| `UNKNOWN` (`UNKNOWN` when Open-Meteo `modelRunAt` is `null`) |
| `price`, `weather`, `weatherWindows`, `waterBalance`, `verification`, `advice` | Computed payloads filtered by `Reliability Gate` |

Below is the live DynamoDB JSON output for `REGION#dl-bmt` / `BRIEFING#LATEST` inspected after Step 5.4.3:

![Briefing JSON Structure](/images/5-Workshop/5.4-Analytics/briefing-json-structure.png)

Next, you will deploy TV4's base SQS infrastructure (`Phase=base`) and TV2's `agripulse-int-analytics` stack.
