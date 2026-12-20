---
title: "System Testing & Validation"
date: 2026-12-19
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

### 5.9.1. Overview

After deploying all four subsystems on AWS, integration testing is carried out to verify that the entire AgriPulse platform works together as expected.

Testing focuses on two main business flows:

* Data Processing Flow: From external data sources to analytical insights displayed on the Dashboard.
* Notification Flow: From eligible analytical events to emails delivered to subscribers.

Beyond functional behavior, the system is checked for data consistency, error handling, duplicate event control, and recovery.

#### Testing Scope

| Level | Purpose |
| --- | --- |
| Unit Testing | Verify logic inside each module |
| Integration Testing | Verify data exchange between subsystems |
| End-to-End Testing | Validate full business workflows |
| Reliability Testing | Check retries, error handling, and duplicate events |
| User Interface Testing | Verify data and features on the Dashboard |

### 5.9.2. Testing Environment

Integration testing runs in the INT environment in the AWS Singapore Region (ap-southeast-1).

| Subsystem | CloudFormation Stack |
| --- | --- |
| TV1 - Data Collection | agripulse-int-data |
| TV2 - Data Analytics | agripulse-int-analytics |
| TV3 - Web & API | agripulse-int-application |
| TV4 - Notification | agripulse-int-notification |

Fault-injection tests, fixture-based tests, and test email runs are carried out in DEV or a separate staging environment.

#### Check Stack Status

```powershell
$stacks = @(
  "agripulse-int-data",
  "agripulse-int-analytics",
  "agripulse-int-application",
  "agripulse-int-notification"
)

foreach ($stack in $stacks) {
  aws cloudformation describe-stacks `
    --stack-name $stack `
    --region ap-southeast-1 `
    --query "Stacks[0].{Stack:StackName,Status:StackStatus}" `
    --output table
}
```

Expected result: All stacks exist and show a stable status such as CREATE_COMPLETE or UPDATE_COMPLETE.

![Active CloudFormation Stacks in INT and DEV](/images/5-Workshop/5.8-Cleanup/cloudformation-stacks-deleted.png "Active CloudFormation Stacks in INT and DEV (Figure 5.43)")

### 5.9.3. End-to-End Data Processing Test

This scenario verifies data collection, storage, analysis, and display on the AgriPulse Dashboard.

<!-- TODO: Add the end-to-end data processing test flow diagram (Figure 5.44) here -->

#### Step 1. Verify TV1 Source Data

Go to the Data Collection folder and run the verification scripts provided in the repository:

```powershell
cd D:\AWS\project_agripulse\data-collection
.\.venv312\Scripts\Activate.ps1
python -m scripts.check_weather_aws --env int
python -m scripts.check_backfill --env int
python -m scripts.check_prices --env int
```

You can also inspect Buon Ma Thuot weather data directly in the agripulse-int-source-data table:

```json
{
  "PK": "WEATHER#dl-bmt#CURRENT",
  "SK": "LATEST"
}
```

Validation criteria:

* The record exists with the expected key format.
* The update timestamp and validity period are accurate.
* Fields follow the SourceData Contract.
* No fixture data is mixed into the INT environment.

![SourceData items in DynamoDB](/images/5-Workshop/5.3-Data-collection/dynamodb-source-items.png "SourceData items in DynamoDB (Figure 5.45)")

#### Step 2. Verify TV2 Event Processing

Once SourceData has new or updated valid records, inspect the DynamoDB Streams Event Source Mapping on AnalysisEngine:

```powershell
aws lambda list-event-source-mappings `
  --function-name agripulse-int-tv2-AnalysisEngine `
  --region ap-southeast-1
```

Check execution logs:

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-tv2-AnalysisEngine `
  --since 1h `
  --region ap-southeast-1
```

Expected result: AnalysisEngine receives and processes valid events, updating insights for the affected region.

If a source record has no meaningful business change, the system may skip running a new analysis cycle.

#### Step 3. Check RegionalInsights

Open DynamoDB, select agripulse-int-tv2-RegionalInsights, and look up the record:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "BRIEFING#LATEST"
}
```

Verify the following fields:

| Field | Validation Check |
| --- | --- |
| weatherRegionId | Matches the weather region |
| marketRegionId | Matches the price region |
| version | Analysis result version |
| generatedAt | Timestamp when the briefing was created |
| expiresAt | Expiration timestamp |
| status | Data reliability status |
| isFixture | Matches the target environment |
| price | Price analysis results |
| weather | Weather data |
| waterBalance | Water balance results |
| verification | Forecast verification metrics |
| advice | Rule-based recommendations |

![BRIEFING#LATEST records in RegionalInsights](/images/5-Workshop/5.4-Analytics/regional-insights-items.png "BRIEFING#LATEST records in RegionalInsights (Figure 5.46a)")

![Briefing JSON structure](/images/5-Workshop/5.4-Analytics/briefing-json-structure.png "Briefing JSON structure (Figure 5.46b)")

#### Step 4. Verify the Backend API

Get the API URL from CloudFormation:

```powershell
$ApiUrl = aws cloudformation describe-stacks `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue | [0]" `
  --output text
```

Query the regional briefing:

```powershell
$response = Invoke-RestMethod `
  -Uri "$ApiUrl/regions/dl-bmt/briefing" `
  -Method Get
$response | ConvertTo-Json -Depth 20
```

Compare the API response with the BRIEFING#LATEST record in RegionalInsights.

Because the backend normalizes field names and applies query-time freshness checks, compare business values and analysis versions rather than expecting two identical JSON structures.

![Backend API JSON response](/images/5-Workshop/5.5-Web-API/api-curl-test.png "Backend API JSON response (Figure 5.47)")

#### Step 5. Verify the Dashboard

Open the CloudFront website URL:

[https://d2escos1j99vfn.cloudfront.net/](https://d2escos1j99vfn.cloudfront.net/)

Select Buon Ma Thuot and check the displayed sections:

* Coffee prices and price changes.
* Temperature, humidity, and rainfall.
* Weather forecast.
* Farming weather windows.
* Water balance.
* Forecast verification metrics.
* Care recommendations.

![Dashboard displaying Backend API results](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-3.png "Dashboard displaying Backend API results (Figure 5.48)")

### 5.9.4. End-to-End Notification Test

This scenario verifies event creation, queue delivery, and email delivery to subscribers.

<!-- TODO: Add the end-to-end notification test flow diagram (Figure 5.49) here -->

#### Step 1. Check the TV2 Event

In the RegionalInsights table, look for an Outbox record with:

```text
PK = REGION#weatherRegionId
SK = ALERT#eventId
```

Verify the fields:

* eventId
* type
* insightVersion
* expiresAt
* outboxStatus

A QUEUED status confirms that TV2 pushed the event to SQS via the Outbox pattern, though it does not yet confirm that TV4 has finished processing it.

#### Step 2. Check NotificationWorker Logs

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-notification-worker `
  --since 1h `
  --region ap-southeast-1
```

Check the logs for the matching event to confirm that the worker received, validated, and processed the message.

#### Step 3. Check the Delivery Record

Open the TV4 Notifications table and query by Partition Key:

```text
EVENT#eventId
```

Check the delivery record for each subscription and its processing state.

#### Step 4. Verify Email Delivery

Notification delivery is verified at three levels:

| Verification Level | Evidence |
| --- | --- |
| Event delivery | TV2 pushes the event to SQS |
| SES acceptance | SENT status and sesMessageId |
| Email delivery | Email arrives in the recipient's inbox |

In dry-run mode, only event intake and processing logic are verified. Never treat dry-run results as proof of live email delivery.

![Delivery records with SENT status and sesMessageId in Notifications table](/images/5-Workshop/5.6-Notification/smoke-dedup-sent.png "Delivery records with SENT status and sesMessageId (Figure 5.50)")

### 5.9.5. Functional Test Cases

Functional test cases are designed around AgriPulse business requirements.

| Test ID | Scenario | Expected Result |
| --- | --- | --- |
| FT-01 | Weather collection | Valid weather data stored for 5 areas |
| FT-02 | Coffee price collection | Valid price data available for 4 provinces |
| FT-03 | Source data update | Analysis triggers on valid data changes |
| FT-04 | Price analysis | Provides price, changes, SMA7, and SMA30 when data is sufficient |
| FT-05 | Weather analysis | Provides current weather and forecast |
| FT-06 | Water balance analysis | Provides 7-day and 14-day water balance results |
| FT-07 | Forecast verification | Provides metrics at 24h, 48h, and 72h lead times |
| FT-08 | Recommendation generation | Displays recommendations matching the data |
| FT-09 | API query | Returns data for the requested region |
| FT-10 | Morning Digest | Generates daily briefing on the 06:30 schedule |
| FT-11 | Price Change | Sends alert when price crosses subscribed threshold |
| FT-12 | Correction | Sends correction notice when conditions are met |
