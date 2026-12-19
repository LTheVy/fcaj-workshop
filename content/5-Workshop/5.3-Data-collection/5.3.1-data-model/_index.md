---
title : "SourceData Schema and Normalization"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

#### Objective

Understand the external input feeds, the single-table `PK`/`SK` key design of the `SourceData` DynamoDB table, and the write-protection rules before running local tests and deploying to AWS.

#### 1. Review Data Sources and Configured Regions

Open `D:\AWS\AgriPulse-team\tv1-data-collection\data-collection\src\config\regions.json` to inspect the 5 Central Highlands weather stations (`dl-bmt`, `dl-bh`, `dn-gn`, `ld-dl`, `gl-pl`). The collector pulls from 4 feeds:

+ **Open-Meteo Forecast API:** Current weather (temperature °C, humidity %, precipitation mm, wind speed km/h, `weatherCode`) and 7-day hourly/daily forecast (`gfs_seamless`).
+ **Open-Meteo Historical API (ERA5):** Daily reanalysis covering temperature, rainfall, and reference evapotranspiration (`et0Mm`).
+ **Open-Meteo Previous Runs API:** Pairs historical forecast runs at `24`, `48`, and `72`-hour lead times against ERA5 reanalysis for verification.
+ **Chocaphe.vn / Fallback CSV:** Domestic Robusta coffee prices (`VND/kg`) by `Asia/Ho_Chi_Minh` trading date across 4 provinces (`dak-lak`, `dak-nong`, `gia-lai`, `lam-dong`).

#### 2. `agripulse-int-source-data` Key Schema

`data-collection/template.yaml` provisions a **Single-Table Design** DynamoDB table with **On-demand (`PAY_PER_REQUEST`)** billing, **TTL** on `expiresAt` (30-day retention for `SNAPSHOT#`), and **DynamoDB Streams (`NEW_IMAGE`)**.

| `dataType` | Partition Key (`PK`) | Sort Key (`SK`) |
|---|---|---|
| Coffee Price (`PRICE`) | `PRICE#<marketRegionId>#<seriesId>` | `DATE#YYYY-MM-DD` |
| Current Weather (`CURRENT`) | `WEATHER#<weatherRegionId>#CURRENT` | `LATEST` |
| 7-Day Forecast (`FORECAST`) | `WEATHER#<weatherRegionId>#FORECAST` | `LATEST` |
| Historical ERA5 (`REANALYSIS`) | `WEATHER#<weatherRegionId>#REANALYSIS` | `DATE#YYYY-MM-DD` |
| Forecast Verification (`VERIFICATION`) | `VERIFY#<weatherRegionId>#<model>#<leadHours>` | `DATE#YYYY-MM-DD` |
| Source Health | Same `PK` as `CURRENT` / `FORECAST` / `PRICE` | `HEALTH` |
| Historical Snapshot | Same `PK` as `CURRENT` / `FORECAST` | `SNAPSHOT#<id>` |

**Expected result (after Step 5.3.3):** In the [DynamoDB Console](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#tables) → `agripulse-int-source-data` → **Settings**, you will see `PK (String)`, `SK (String)`, **On-demand** capacity, and status **Active**.

![SourceData Schema Overview](/images/5-Workshop/5.3-Data-collection/dynamodb-source-schema.png)

#### 3. DynamoDB Streams and Write-Protection Rules

In `src/services/dynamodb.py` and `src/utils/validation.py`, every record passes strict validation before persistence:

1. **Schema & Fixture Guard:** Enforces `schemaVersion = 1`, Boolean `isFixture` (`allow_fixtures=False` inside the AWS Lambda), and UTC ISO-8601 `fetchedAt`.
2. **Deduplication & Stale Protection:** Updates `LATEST`/`DATE#` only on meaningful business changes (`WRITTEN`), skips identical payloads (`UNCHANGED`), and rejects older timestamps (`STALE` / `INVALID_REPLACEMENT`).
3. **Resilient Fallback:** If an upstream API fails, the existing valid `LATEST` record remains untouched while `HEALTH` records `lastAttemptAt` and the error.
4. **Stream Propagation to TV2:** Under **Exports and streams**, **DynamoDB stream details** displays **Stream status: On** and **View type: New image** (`HEALTH` and `SNAPSHOT#` items are filtered out by TV2's `FilterCriteria`).

![DynamoDB Stream Enabled](/images/5-Workshop/5.3-Data-collection/source-stream-enabled.png)

Next, you will test the collectors locally and run the Moto-backed test suite.
