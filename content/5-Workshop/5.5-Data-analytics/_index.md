---
title: "Event-driven Data Analytics"
date: 2026-12-19
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 5.5.1. Overview

The Data Analytics subsystem (TV2) turns raw source data from Data Collection into analytical insights and cultivation guidance for Robusta coffee farmers.

Instead of running the whole analysis on a fixed schedule, the system uses an event-driven architecture. Whenever source data or business rules change, DynamoDB Streams triggers the AnalysisEngine Lambda function to update the results.

This subsystem handles the following tasks:

* Analyze coffee price movements and moving averages.
* Identify suitable weather windows for farming activities.
* Calculate 7-day and 14-day water balance.
* Evaluate weather forecast accuracy.
* Generate recommendations using coffee care rules.
* Check data reliability before showing recommendations.
* Create daily briefings and notification events.

<!-- TODO: Add the Data Analytics architecture and processing flow diagram (Figure 5.13 - draw.io) here -->

### 5.5.2. Data Analysis Functions

AnalysisEngine is organized into separate processing modules. Each module handles a specific type of analysis, and the results are combined into a regional briefing.

| Module | Function |
| --- | --- |
| Price Analytics | Analyze prices, price changes, SMA7, and SMA30 |
| Weather Window | Identify periods with suitable weather conditions |
| Water Balance | Calculate 7-day and 14-day water balance |
| Forecast Verification | Evaluate forecast quality at 24h, 48h, and 72h lead times |
| Rule Engine | Generate recommendations from approved rules |
| Reliability Gate | Check data reliability and hold back advice when data is unreliable |

#### Coffee Price Analysis

The system uses historical price data to provide:

* The latest price and update date.
* Price changes in VND/kg and percentage.
* SMA7 and SMA30 moving averages.
* Price history.
* Price change events that meet notification criteria.

#### Water Balance Analysis

The system uses rainfall and reference evapotranspiration (ET0) from historical weather records.

The water deficit or surplus is calculated by comparing total ET0 and total rainfall over 7-day and 14-day periods.

This helps spot dry conditions early, though it should not be treated as a direct soil moisture measurement or an exact irrigation volume.

#### Forecast Quality Evaluation

The system tracks the following metrics:

| Metric | Meaning |
| --- | --- |
| Accuracy | Accuracy of classifying rainy vs. dry days |
| Recall | Ability to detect actual rainy days |
| MAE Temperature | Mean absolute error for temperature |
| MAE Rainfall | Mean absolute error for rainfall |

ERA5 data is used as the reference dataset during evaluation. These metrics do not represent validation against local weather station measurements.

### 5.5.3. Prepare the Analytics Module

#### Step 1. Set Up the Codebase

```powershell
cd D:\AWS\project_agripulse\analytics
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
```

#### Step 2. Run Local Tests

```powershell
python -m pytest tests/ -v
```

#### Source Structure

```text
analytics/
|-- docs/
|-- fixtures/
|-- scripts/
|   |-- seed_dev.py
|   |-- seed_config_int.py
|   |-- invoke_rebuild.py
|-- src/
|   |-- config/
|   |-- engines/
|   |-- services/
|   |-- utils/
|   |-- app.py
|-- tests/
|-- samconfig.toml
|-- requirements-dev.txt
|-- template.yaml
```

The modules under engines/ handle business analysis, while services/ manage DynamoDB, SQS interactions, and workflow coordination.

![Analytics unit test results](/images/5-Workshop/5.4-Analytics/tv2-pytest-pass.png "Analytics unit test results (Figure 5.14)")

### 5.5.4. Deploy Analytics Infrastructure

This subsystem uses AWS SAM to manage two separate deployment environments.

| Component | DEV | INT |
| --- | --- | --- |
| Stack | agripulse-dev-tv2 | agripulse-int-analytics |
| SourceData | Dedicated test table | TV1 table |
| NotificationQueue | Dedicated test queue | TV4 queue |
| Scheduler | Disabled by default | Enabled when integration is ready |

#### Step 1. Validate and Build

```powershell
sam validate --lint
sam build
```

#### Step 2. Deploy the DEV Environment

```powershell
sam deploy --config-env dev
```

Seed test data:

```powershell
python scripts/seed_dev.py `
  --stack-name agripulse-dev-tv2 `
  --region ap-southeast-1 `
  --profile agripulse
```

The DEV environment lets you test TV2 on its own without affecting live TV1 or TV4 data.

#### Step 3. Gather INT Integration Parameters

Before deploying TV2 to INT, you need the following outputs from TV1 and TV4:

| Subsystem | Required Output |
| --- | --- |
| TV1 | SourceTableName |
| TV1 | SourceTableArn |
| TV1 | SourceStreamArn |
| TV4 | NotificationQueue URL |
| TV4 | NotificationQueue ARN |

Note: The TV4 NotificationQueue must exist before deploying TV2 INT, even though the detailed setup for TV4 is covered in Section 5.6.

#### Step 4. Deploy the INT Environment

```powershell
sam deploy --config-env int `
  --parameter-overrides `
    Environment=int `
    ScheduleState=DISABLED `
    ExternalSourceTableName=$SourceTableName `
    ExternalSourceTableArn=$SourceTableArn `
    ExternalSourceStreamArn=$SourceStreamArn `
    ExternalQueueUrl=$QueueUrl `
    ExternalQueueArn=$QueueArn
```

Make sure the PowerShell variables are set to the actual values exported by TV1 and TV4.

Setting ScheduleState=DISABLED only turns off the EventBridge schedules, not the DynamoDB Streams Event Source Mapping.

If the INT environment is already deployed, check the existing stack and review the Change Set before redeploying.

#### Step 5. Verify Deployed Resources

Open AWS CloudFormation and select the agripulse-int-analytics stack.

| Resource | INT Resource Name |
| --- | --- |
| AWS Lambda | agripulse-int-tv2-AnalysisEngine |
| DynamoDB Configuration | agripulse-int-tv2-Configuration |
| DynamoDB RegionalInsights | agripulse-int-tv2-RegionalInsights |
| Amazon SQS Technical DLQ | agripulse-int-tv2-AnalyticsTechnicalDlq |
| Scheduler Tick | agripulse-int-tv2-tick-15m |
| Scheduler Digest | agripulse-int-tv2-digest-0630 |

![Analytics Stack INT deployment](/images/5-Workshop/5.4-Analytics/tv2-deploy-int.png "Analytics Stack INT deployment (Figure 5.15)")

### 5.5.5. Configure AnalysisEngine and DynamoDB Streams

#### Lambda Configuration

| Attribute | Value |
| --- | --- |
| Function name | agripulse-int-tv2-AnalysisEngine |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Memory | 512 MB |
| Timeout | 60 seconds |
| Handler | src.app.lambda_handler |

#### Event Source Mapping Configuration

AnalysisEngine uses two Event Source Mappings to receive change events from two DynamoDB tables.

| Setting | SourceData | Configuration |
| --- | --- | --- |
| Starting position | LATEST | LATEST |
| Batch size | 25 | 10 |
| Batching window | 2 seconds | 2 seconds |
| Maximum retry attempts | 3 | 3 |
| Bisect batch on error | Enabled | Enabled |
| Partial batch failure | Enabled | Enabled |

For SourceData, Lambda only accepts INSERT and MODIFY events where the Sort Key is LATEST or starts with DATE#.

Example LATEST filter from the SAM template:

```json
{
  "eventName": ["INSERT", "MODIFY"],
  "dynamodb": {
    "NewImage": {
      "SK": {
        "S": ["LATEST"]
      }
    }
  }
}
```

HEALTH and SNAPSHOT records do not directly trigger the analysis pipeline.

AnalysisEngine groups incoming events by affected region so the same region is not analyzed multiple times within a single batch.

![DynamoDB Streams triggers on AnalysisEngine](/images/5-Workshop/5.4-Analytics/stream-event-mappings.png "DynamoDB Streams triggers on AnalysisEngine (Figure 5.16)")

### 5.5.6. Data Storage and Business Configuration

#### Configuration Table

The agripulse-int-tv2-Configuration table stores:

* Regional details.
* Mappings between weather regions and market price regions.
* Coffee care business rules.
* Rule groups used during analysis.

When configuration items change, DynamoDB Streams triggers AnalysisEngine to recalculate insights for the affected regions.

#### RegionalInsights Table

The agripulse-int-tv2-RegionalInsights table stores the analytical outputs produced by AnalysisEngine.

| Attribute | Configuration |
| --- | --- |
| Partition Key | PK |
| Sort Key | SK |
| Capacity mode | On-demand |
| Global Secondary Index | OutboxIndex |
| TTL attribute | ttlEpoch |

Data key structure:

| Partition Key | Sort Key | Purpose |
| --- | --- | --- |
| REGION#weatherRegionId | BRIEFING#LATEST | Latest regional briefing |
| REGION#weatherRegionId | BRIEFING#version | Version history |
| REGION#weatherRegionId | ALERT#eventId | Outbox event record |

Initialize configuration items:

```powershell
python scripts/seed_config_int.py `
  --stack-name agripulse-int-analytics `
  --region ap-southeast-1 `
  --profile agripulse
```

Generate initial analysis results:

```powershell
python scripts/invoke_rebuild.py `
  --stack-name agripulse-int-analytics `
  --region ap-southeast-1 `
  --profile agripulse
```

Running a rebuild is necessary because the Event Source Mapping starts at LATEST and does not automatically process historical records that existed before it was created.

![Seeded Configuration items in INT](/images/5-Workshop/5.4-Analytics/seed-config-int.png "Seeded Configuration items in INT (Figure 5.17a)")

![RegionalInsights items in DynamoDB](/images/5-Workshop/5.4-Analytics/regional-insights-items.png "RegionalInsights items in DynamoDB (Figure 5.17b)")

![OutboxIndex items in RegionalInsights](/images/5-Workshop/5.4-Analytics/outbox-index-items.png "OutboxIndex items in RegionalInsights (Figure 5.17c)")

### 5.5.7. Reliability Gate and Rule-based Recommendation

To avoid giving advice based on outdated or unreliable data, the system uses a Reliability Gate.

<!-- TODO: Add the recommendation reliability control flow diagram (Figure 5.18) here -->

Data status is classified into four states:

| Status | Meaning |
| --- | --- |
| FRESH | Data meets freshness requirements |
| STALE | Data has passed its freshness window |
| UNAVAILABLE | Required data is missing |
| CONFLICT | Conflicting data detected |

This separates having data from having data that is reliable enough for recommendations.

In the current version, recommendations are generated using rule-based analysis rather than Generative AI or Amazon Bedrock.

### 5.5.8. Scheduled Processing

Alongside event-driven analysis, TV2 uses Amazon EventBridge Scheduler to run two periodic jobs.

| Job | Frequency | Role |
| --- | --- | --- |
| Freshness & Outbox Tick | Every 15 minutes | Check data freshness and retry unsent Outbox events |
| Morning Digest | Daily at 06:30 | Generate daily regional summary briefings |

Tick Event:

```json
{
  "source": "scheduler",
  "job": "tick"
}
```

Digest Event:

```json
{
  "source": "scheduler",
  "job": "digest"
}
```

Morning Digest is scheduled in the Asia/Ho_Chi_Minh timezone.

Once TV1, TV2, TV3, and TV4 are ready for integration, update ScheduleState=ENABLED while keeping the SourceData and NotificationQueue parameters unchanged.

![Tick and Morning Digest schedules enabled](/images/5-Workshop/5.4-Analytics/tv2-schedules-enabled.png "Tick and Morning Digest schedules enabled (Figure 5.19a)")

![Manual tick invoke verification](/images/5-Workshop/5.4-Analytics/manual-tick-invoke.png "Manual tick invoke verification (Figure 5.19b)")

### 5.5.9. Outbox Pattern and Notification Events

To avoid losing events if sending to SQS fails, the system uses the Outbox pattern. Notification events are saved in RegionalInsights before being pushed to NotificationQueue.

#### Event Types

| Event type | Trigger condition |
| --- | --- |
| DIGEST | Daily summary briefing generation |
| PRICE_CHANGE | Price movement meeting alert criteria |
| CORRECTION | Briefing update when weather or advice changes significantly |

#### Outbox Processing Flow

<!-- TODO: Add the Outbox event delivery and recovery diagram (Figure 5.20) here -->

When an event is created, its initial status is PENDING.

Once sent to SQS successfully, the status changes to QUEUED.

If sending fails, the record stays in the table for retry.

The Tick job queries OutboxIndex to find events ready to be retried.

Events that expire or exceed retry limits are moved to their corresponding terminal status.

Each event uses an eventId to help prevent duplicate creation. However, the Outbox pattern does not guarantee strict once-only delivery, so TV4 still handles deduplication when consuming messages.

### 5.5.10. Monitoring and Validation

Amazon CloudWatch monitors the health and performance of AnalysisEngine.

#### Monitoring Settings

| Metric | Alarm Threshold |
| --- | --- |
| Lambda Errors | 1 or more errors in a 5-minute period |
| Technical DLQ Visible Messages | 1 or more messages in a 5-minute period |
| Stream Iterator Age | 300,000 ms or higher across two 5-minute periods |
| CloudWatch Logs Retention | 14 days |
| Technical DLQ Retention | 14 days |

DynamoDB Streams events that still fail after retries are sent to AnalyticsTechnicalDlq.

#### Inspect Analysis Results

In the AWS Management Console:

1. Open Amazon DynamoDB.
2. Select agripulse-int-tv2-RegionalInsights.
3. Open Explore items.
4. Query the item by key:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "BRIEFING#LATEST"
}
```

5. Check the price, weather, weatherWindows, waterBalance, verification, and advice sections.
6. Compare the update timestamp against TV1 source data.

#### Test Scenarios

| Test case | Expected result |
| --- | --- |
| TC-TV2-01 | AnalysisEngine triggers when TV1 data changes |
| TC-TV2-02 | Does not trigger directly from HEALTH or SNAPSHOT records |
| TC-TV2-03 | Creates BRIEFING#LATEST per region |
| TC-TV2-04 | Calculates price analysis metrics |
| TC-TV2-05 | Calculates 7-day and 14-day water balance |
| TC-TV2-06 | Generates advice from approved rules |
| TC-TV2-07 | Holds back advice when data is unreliable |
| TC-TV2-08 | Generates scheduled DIGEST briefings |
| TC-TV2-09 | Recovers failed Outbox events |
| TC-TV2-10 | TV4 receives notification events |

### 5.5.11. Integration with Web API and Notification

After analysis completes, TV2 provides outputs for the remaining two subsystems.

* TV3 (Web & API): reads and displays the latest regional analysis (BRIEFING#LATEST) on the Dashboard.
* TV4 (Notification): receives Outbox events through SQS, matches eligible subscribers, and sends email notifications.

This keeps responsibilities clearly separated. TV2 does not send emails or manage subscriber records directly.
