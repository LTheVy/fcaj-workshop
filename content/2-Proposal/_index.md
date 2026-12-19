---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AgriPulse: Serverless Farm Cost Ledger, Break-Even Analytics and Peer Benchmarking for Robusta Cooperatives

**Proposal v3.2 · 27 November 2026**

## Problem and value

Coffee farmers can struggle to know their cost per kilogram of green coffee: costs are spread across a season, family labour often goes unrecorded, and harvests are weighed in different forms. AgriPulse is a shared four-member FCAJ workshop (four engineering weeks, `ap-southeast-1`) aimed at Robusta cooperatives in Dak Lak. No partner cooperative is confirmed yet. It records seasonal costs and harvests (by farmers or by cooperative staff on their behalf), calculates break-even only when the data qualify, compares closed seasons with disclosure controls, and emails an opted-in farmer when a reference price crosses that farmer's target. It gives no selling, storage, fertiliser or irrigation advice.

## Data and calculation rules

- One record per member and crop season, with productive area and expected full-season green yield.
- Six cost categories: fertiliser, irrigation, pesticide, labour, transport/post-harvest, and finance/other. Family labour is valued at one cooperative-set daily rate as a non-cash cost. Both full and cash break-even are reported.
- Each category is `UNKNOWN`, `IN_PROGRESS`, `COMPLETE` or `NOT_APPLICABLE`. A missing event never means zero cost.
- An open-season projection equals incurred plus confirmed remaining cost, divided by **expected full-season** yield. It requires no unknown category and no missing or stale estimate. Any later change in a category invalidates its estimate, which prevents double counting.
- Final break-even requires a closed season: every category complete or not applicable, and actual green yield above zero.
- Fresh and dried cherry require an explicit conversion ratio and its source. Demo ratios are rejected in the live stack.
- Reference price minus break-even is computed at read time and is not presented as realised profit. A price change does not change break-even.

## Benchmarking

Only closed seasons are compared, within the same cooperative, region and season. Farmers see value ranges only: nothing below 10 farms, the median range for 10 to 19, and p25, p50 and p75 ranges from 20. A cooperative administrator publishes one fixed snapshot per group and season. These controls reduce but **do not guarantee** protection against identification. With linear interpolation, for example, the median of 11 values is one farm's exact value. Tree age, density and intercropping are not yet controlled for, and lower cost is not described as better farming.

## Architecture

![AWS Architecture overview for AgriPulse v3.2](/images/2-Proposal/AgriPulse_v3.2_AWS_Architecture.png)

[Editable draw.io diagram](/images/2-Proposal/AgriPulse_v3.2_AWS_Architecture.drawio)

The reference diagram uses a global delivery area and one regional AWS boundary, with separate flows for seasonal costs, benchmarking, price alerts, and display-only weather. The two DynamoDB Streams use different source tables. The PRICE and WEATHER nodes represent different keys in the same SignalSnapshots table.
- **Cost ledger and break-even.** The Ledger API writes FarmEvents and increments the CropSeasons version in one transaction. The CropSeasons stream triggers EconomicsEngine, which refreshes FarmInsights.
- **Benchmark.** A cooperative administrator invokes BenchmarkEngine through the publish API. It reads eligible closed seasons with FINAL insights and writes a fixed snapshot to CoopBenchmarks.
- **Price crossing.** IngestPrices writes PriceSeries and the PRICE snapshot. The SignalSnapshots stream triggers AlertEvaluator, which publishes PriceTargetCrossed. Dispatcher persists DeliveryLogs and queues a message for Notifier, which rechecks consent before calling Amazon SES.
- **Weather.** EventBridge Scheduler runs IngestWeather four times per day. The function stores a WEATHER snapshot in DynamoDB and archives data in private Amazon S3.
- **Recovery.** Stream mappings, target delivery failures, and asynchronous Lambda failures use the standard Ops DLQ. The mail queue uses a FIFO DLQ. CloudWatch alarms notify operators through Amazon SNS.


CloudFront with a private S3 origin serves the web application. Cognito (code flow with PKCE) and an API Gateway HTTP API secure the Lambda APIs. Member profiles are separate from login accounts and are linked through single-use invitation codes. Cooperative and member identity are resolved server-side, and cross-cooperative access is rejected.

Every input change increments a season version in the same DynamoDB transaction. A stream on that table triggers an idempotent full recomputation. Reopening a closed season is blocked (`409`) once a benchmark snapshot for that group and season is published. A second stream on cooperative-scoped `SignalSnapshots` (`PRICE#<coopId>#<seriesId>`) drives alert evaluation, which checks `LIVE` non-correction updates and publishes `PriceTargetCrossed` to EventBridge, followed by a dispatcher, a single-group SQS FIFO queue, and a paced SES sender. Only a new, fresh live observation crossing the target from below raises an alert; backfills and corrections never do. A repeatedly failing message can delay the queue for about 12–15 minutes. Ambiguous sends are marked `UNKNOWN` and are not resent automatically, so exactly-once delivery is not claimed. SQS stream-failure records hold metadata only, so recovery recomputes from the source tables or replays from stored price history. Observability uses structured logs, five alarms, SNS and two dead-letter queues. Infrastructure is defined with AWS SAM.

Prices are imported by cooperative staff with source provenance. The 60-day mean plus or minus one sample standard deviation is descriptive only. Open-Meteo weather is display-only, attributed, and used under its non-commercial terms for this academic lab.

## Privacy, EUDR and cost

The lab uses synthetic farm data and consenting test inboxes. Real farmer data would first require a legal review under Vietnam's Personal Data Protection Law (No. 91/2025/QH15, effective 1 January 2026). Plots above 4 ha require a polygon; plots of 4 ha or less may use a point, and coordinates require at least six decimal digits under Article 2(28) of Regulation (EU) 2023/1115. `geolocationValid` is not EUDR compliance. Application dates are 30 December 2026 for large and medium operators and 30 June 2027 for qualifying micro and small operators and natural persons.

No monthly or per-farm cost is claimed before the AWS Pricing Calculator estimate is produced for 100 and 300 farms. The v2 estimate is historical. Use a separate Calculator export for the v3.2 workload. SES sandbox limits (200 messages per 24 hours, one per second, verified recipients or the mailbox simulator) restrict the lab; sending to real farmers requires production access.

## Validation and deliverables

Acceptance covers the worked break-even example, completeness and stale-estimate rules, benchmark thresholds, price-crossing behaviour, tenant isolation, invitation misuse, geometry and six-decimal boundaries, failure recovery, latency (`p95 <= 1s` with no 5xx over 100 requests per measured API: public signals, season insights, and event creation), clean redeployment and clean-up. Sixty synthetic farms verify technical behaviour only; they are not evidence of adoption, savings or return on investment. Cooperative-assisted entry, the cooperative model and the value of benchmarking remain hypotheses for field validation. Deliverables are the repository, a bilingual Hugo workshop, a student-drawn AWS diagram, the calculator export, test and clean-up evidence, slides and a 5–6 minute demo.
