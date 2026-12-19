---
title : "Workshop Overview"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Problem Statement and Objectives

In Vietnam's Central Highlands, decisions on harvesting, drying, spraying, or supplemental irrigation for Robusta coffee depend simultaneously on short-term weather, multi-day soil moisture balance, and provincial purchase prices. Free weather feeds can lag or carry seasonal errors, while market prices are scattered across regional pages.

**AgriPulse** addresses this with an **event-driven serverless** architecture on AWS:

+ Automatically collects, normalizes, and validates input feeds; prevents overwriting newer records with stale data and never interpolates missing trading sessions.
+ Surfaces cultivation advice only when inputs pass freshness and consistency checks (`FRESH`, `STALE`, `UNAVAILABLE`, `CONFLICT`) at the `Reliability Gate`.
+ Strictly separates isolated **DEV** environments (using fixtures) from the integrated **INT** environment.

#### Overall AWS Architecture

All 4 modules are defined and deployed via **AWS SAM (Serverless Application Model)** in `ap-southeast-1` (Singapore):

![AgriPulse AWS Architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.jpg)

#### End-to-End Data Flow

1. **Ingestion:** `EventBridge Scheduler` triggers the `DataCollector` Lambda on schedule (every 30 minutes for current weather, 3 hours for forecasts, 4 times/day for prices when enabled, and daily for ERA5 reanalysis and verification). Normalized items are saved to the `SourceData` DynamoDB table.
2. **Analysis (Stream & Tick):** `DynamoDB Streams` (`NEW_IMAGE`) from `SourceData` and `Configuration` invoke `AnalysisEngine` Lambda (filtered via `FilterCriteria` to ignore `HEALTH` and `SNAPSHOT#`). The engine computes analytics, writes `BRIEFING#LATEST` to `RegionalInsights`, and enqueues Outbox events (`DIGEST`, `CORRECTION`, `PRICE_CHANGE`) to `NotificationQueue` (SQS).
3. **Web & API Serving:** Users load the React SPA via `CloudFront` (HTTPS) backed by a private `S3` bucket with OAC. The frontend queries `API Gateway HTTP API` → `BackendApi` Lambda to read `Configuration` and `RegionalInsights` with `Cache-Control: no-store`.
4. **Async Notifications:** `NotificationWorker` Lambda polls SQS (`BatchSize: 1`, `MaximumConcurrency: 2`), matches active consented subscriptions in `Notifications`, re-verifies source prices and weather freshness against `SourceData` and `RegionalInsights`, records idempotent delivery state (`EVENT#/DELIVERY#`), and sends emails through `Amazon SES`. Poison messages exceeding 5 receives are routed to `NotificationDLQ` for inspection and redrive.

#### Team Module Ownership

| Member | Responsibility | Module & Directory | Git Branch | Core AWS Services |
|---|---|---|---|---|
| **TV1** – Triệu Phúc Hiếu | Data Collection & Storage | `data-collection/` | `feature/tv1-data-collection` | EventBridge Scheduler, Lambda, DynamoDB (`SourceData` + Stream), SQS DLQ, CloudWatch |
| **TV2** – `NguyenKhacd` | Analytics & Outbox | `analytics/` | `feature/tv2-analytics` | DynamoDB Streams, Lambda (`AnalysisEngine`), DynamoDB (`Configuration`, `RegionalInsights` + GSI), EventBridge Scheduler, SQS DLQ |
| **TV3** – Lục Thế Vỹ | Web & Backend API | `web-api/` | `feature/tv3-web-api` | API Gateway HTTP API, Lambda (`BackendApi`), S3 Private, CloudFront (OAC), React/Vite |
| **TV4** – Phạm Võ Nhất Kha | Notifications & Operations | `notification/` | `codex/tv4-notification` | SQS + DLQ, Lambda (`NotificationWorker`), DynamoDB (`Notifications`), Amazon SES, SNS, CloudWatch, AWS Budgets |

#### Configured Deployment Regions

| `weatherRegionId` | Weather Location | `marketRegionId` | Market Province | Coordinates |
|---|---|---|---|---|
| `dl-bmt` | Buôn Ma Thuột | `dak-lak` | Đắk Lắk | 12.67, 108.04 |
| `dl-bh` | Buôn Hồ | `dak-lak` | Đắk Lắk | 12.92, 108.27 |
| `dn-gn` | Gia Nghĩa | `dak-nong` | Đắk Nông | 12.00, 107.69 |
| `ld-dl` | Di Linh | `lam-dong` | Lâm Đồng | 11.58, 108.08 |
| `gl-pl` | Pleiku | `gia-lai` | Gia Lai | 13.98, 108.00 |

#### Integration Deployment Order (INT)

Each SAM template supports both isolated **DEV** deployments and integrated **INT** deployments:

| Order | INT Stack | Owner | Outputs Handed Over to Next Step |
|---|---|---|---|
| **Step 1** | `agripulse-int-data` | TV1 | `SourceTableName`, `SourceTableArn`, `SourceStreamArn` |
| **Step 2** | `agripulse-int-notification` (`Phase=base`) | TV4 | `QueueUrl`, `QueueArn`, `NotificationsName` |
| **Step 3** | `agripulse-int-analytics` | TV2 | `ConfigurationTableName/Arn`, `RegionalInsightsTableName/Arn` |
| **Step 4** | `agripulse-int-application` | TV3 | `ApiUrl`, `WebUrl`, `BucketName`, `DistributionId` |
| **Step 5** | `agripulse-int-notification` (`Phase=worker`) | TV4 | `WorkerName`, controlled polling & sending mode |

{{% notice info %}}
The sequence **TV1 → TV4 (base) → TV2 → TV3 → TV4 (worker)** avoids circular dependencies: TV2 requires TV1's `SourceStreamArn` and TV4's `QueueUrl/QueueArn` at stack creation time, whereas TV4 attaches `NotificationWorker` (which reads TV1 and TV2 tables) only during `Phase=worker`.
{{% /notice %}}
