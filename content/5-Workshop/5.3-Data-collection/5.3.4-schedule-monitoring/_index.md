---
title : "Enable Schedules and Heartbeat Monitoring"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.3.4 </b> "
---

#### Objective

Backfill initial weather and verification data (60-day window), enable TV1's EventBridge schedules, verify persisted items in DynamoDB, and confirm CloudWatch Heartbeat alarms reach `OK`.

#### 1. Invoke DataCollector Directly for Initial 60-Day Backfill

{{% notice note %}}
On Windows PowerShell 5.1, inline JSON like `'{"job":"current"}'` can strip quotes when forwarded to `aws.exe`. Always write payloads to ASCII files and pass `fileb://`, and specify `--cli-read-timeout 150` because `DataCollector` has a 120-second timeout (longer than the AWS CLI's 60-second default read timeout).
{{% /notice %}}

Invoke `agripulse-int-data-collector` for all four weather jobs:

```powershell
'{"job":"current"}' | Out-File -Encoding ascii payload-current.json
'{"job":"forecast"}' | Out-File -Encoding ascii payload-forecast.json
'{"job":"historical","days":60}' | Out-File -Encoding ascii payload-historical.json
'{"job":"verification","days":60}' | Out-File -Encoding ascii payload-verification.json

aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-current.json --cli-read-timeout 150 out_current.json --region ap-southeast-1 --profile agripulse
aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-forecast.json --cli-read-timeout 150 out_forecast.json --region ap-southeast-1 --profile agripulse
aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-historical.json --cli-read-timeout 150 out_hist.json --region ap-southeast-1 --profile agripulse
aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-verification.json --cli-read-timeout 150 out_verify.json --region ap-southeast-1 --profile agripulse

Get-Content out_current.json
```

**Expected result:** Each call returns `"StatusCode": 200` with no `FunctionError`, and each output JSON reports `"status": "SUCCESS"`, `"successfulTargets": 5`, `"failedTargets": 0`.

#### 2. Enable TV1 EventBridge Schedules

Update `agripulse-int-data` with `EnableWeatherSchedules=true` (only set `PriceCollectionEnabled=true EnablePriceSchedule=true` once price source reuse is approved):

```powershell
sam deploy `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --profile agripulse `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=int `
    PriceCollectionEnabled=false `
    EnableWeatherSchedules=true `
    EnablePriceSchedule=false
```

Open [Amazon EventBridge Console → Scheduler → Schedules](https://ap-southeast-1.console.aws.amazon.com/scheduler/home?region=ap-southeast-1#schedules) and filter by `agripulse-int`:

| Schedule | Rate / Cron (`Asia/Ho_Chi_Minh`) | Input Payload |
|---|---|---|
| `agripulse-int-current` | `rate(30 minutes)` | `{"job":"current"}` |
| `agripulse-int-forecast` | `rate(3 hours)` | `{"job":"forecast"}` |
| `agripulse-int-price` | `cron(0 6,10,14,18 * * ? *)` | `{"job":"price"}` |
| `agripulse-int-historical` | `cron(0 1 * * ? *)` | `{"job":"historical","days":7}` |
| `agripulse-int-verification` | `cron(0 2 * * ? *)` | `{"job":"verification","days":7}` |

**Expected result:** Schedules in group `agripulse-int-data` show **Enabled** pointing to `agripulse-int-data-collector`.

![EventBridge Schedules](/images/5-Workshop/5.3-Data-collection/eventbridge-schedules.png)

#### 3. Verify DynamoDB Items and Run Acceptance Scripts

1. Open [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → select `agripulse-int-source-data` → click **Run** (Scan).
**Expected result:** The table lists operational records (`CURRENT`, `FORECAST`, `REANALYSIS`, `VERIFY#`, `HEALTH`, `SNAPSHOT#`) with `isFixture = false`.

![DynamoDB Source Items](/images/5-Workshop/5.3-Data-collection/dynamodb-source-items.png)

2. Run TV1's acceptance scripts (requires the `agripulse` profile and `botocore[crt]` from Section 5.2):

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
.\.venv\Scripts\python.exe -m scripts.check_weather_aws --env int
.\.venv\Scripts\python.exe -m scripts.check_backfill --env int
.\.venv\Scripts\python.exe -m scripts.check_prices --env int
```

**Expected result:** `check_weather_aws` prints `Passed: 10/10` (`RESULT: PASS` across all 5 regions for `CURRENT` and `FORECAST`); `check_prices` lists latest prices for the 4 provinces if price collection or CSV import has populated them.

![Check Scripts Output](/images/5-Workshop/5.3-Data-collection/check-scripts-output.png)

#### 4. Verify Heartbeat Metric Filters and CloudWatch Alarms

Whenever a job succeeds across all expected targets, `emit_heartbeat` in `src/services/monitoring.py` writes `HEARTBEAT <job> SUCCESS` to `/aws/lambda/agripulse-int-data-collector`. CloudWatch **Metric Filters** transform these into namespace `AgriPulse/int/DataCollector`.

Open [CloudWatch Console → Alarms → All alarms](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#alarmsV2:) and filter by `agripulse-int-heartbeat`.
**Expected result:** All 4 alarms (`historical`, `verification`, `forecast`, `current`) report **OK** once their respective jobs complete a cycle.

![CloudWatch Heartbeat Alarms](/images/5-Workshop/5.3-Data-collection/cloudwatch-heartbeat.png)

You have completed deploying and verifying TV1 (`SourceData`). Next, you will deploy TV4's base queue infrastructure and TV2's analytics engine.
