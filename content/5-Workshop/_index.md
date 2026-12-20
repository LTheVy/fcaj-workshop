---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# AgriPulse - A Serverless Platform for Robusta Coffee Market Monitoring, Agro-weather Analytics and Cultivation Advisory on AWS

#### Overview

Robusta coffee growers in Vietnam's Central Highlands often check provincial purchase prices and weather updates across disconnected sources, without unified indicators such as 7/14-day water balance (ET₀ minus precipitation), contiguous dry weather windows for spraying or drying, or forecast reliability verification before acting on cultivation advice.

**AgriPulse** is a **serverless** agricultural briefing platform deployed on AWS in the **Asia Pacific (Singapore – `ap-southeast-1`)** region, covering 5 weather stations across the Central Highlands (**Buôn Ma Thuột**, **Buôn Hồ**, **Gia Nghĩa**, **Di Linh**, **Pleiku**) in 4 provinces (**Đắk Lắk**, **Đắk Nông**, **Lâm Đồng**, **Gia Lai**). In this workshop, you will build, integrate, and operate all 4 modules developed by our 4-member team:

+ **Data Collection & Storage (TV1 – DataCollector):** Uses **Amazon EventBridge Scheduler** to trigger **AWS Lambda** for collecting weather data (Open-Meteo Current, Forecast, Historical ERA5, Verification) and domestic Robusta coffee prices (Chocaphe.vn or fallback CSV), validating and storing records in **Amazon DynamoDB** (`SourceData`) with **DynamoDB Streams** enabled.
+ **Analytics & Briefing Generation (TV2 – AnalysisEngine):** Processes DynamoDB Streams and scheduled ticks via **AWS Lambda** to compute price metrics (SMA 7/30), dry weather windows, 7/14-day water balance, 24/48/72h forecast verification metrics, and rule-based advice gated by a `Reliability Gate`, persisting results to `RegionalInsights` with a **Transactional Outbox** dispatching events to **Amazon SQS**.
+ **Public Web & API (TV3 – BackendApi & Frontend):** Exposes read-only endpoints via **Amazon API Gateway (HTTP API)** and **AWS Lambda**, serving a React/Vite single-page application hosted in a private **Amazon S3** bucket behind **Amazon CloudFront** with **Origin Access Control (OAC)**.
+ **Email Notification & Operations (TV4 – NotificationWorker):** Consumes **Amazon SQS** messages (with a **Dead-Letter Queue**), enforces idempotency and rate limits in DynamoDB (`Notifications`), re-validates price/freshness rules before sending emails via **Amazon SES**, and monitors the platform using **Amazon CloudWatch**, **Amazon SNS**, and **AWS Budgets**.

#### Content

1. [Workshop Overview](5.1-Workshop-overview/)
2. [Prerequisites](5.2-Prerequisite/)
3. [Data Collection and Storage (TV1)](5.3-Data-collection/)
4. [Analytics and Briefing Engine (TV2)](5.4-Analytics/)
5. [Web and Backend API (TV3)](5.5-Web-API/)
6. [Email Notifications and Operations (TV4)](5.6-Notification/)
7. [Monitoring, Cost Management, and End-to-End Testing (Bonus)](5.7-Monitoring/)
8. [Clean up](5.8-Cleanup/)
