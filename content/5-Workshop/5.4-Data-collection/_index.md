---
title: "Data Collection & Storage"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### 5.4.1. Overview

The Data Collection & Storage subsystem (TV1) is responsible for collecting, normalizing, validating, and storing input data for the AgriPulse platform.

It runs on a serverless AWS architecture using Amazon EventBridge Scheduler to trigger scheduled jobs, AWS Lambda to process data, and Amazon DynamoDB to store records. DynamoDB Streams then emits change events for the analytics subsystem.

After completing this section, you will be able to:

* Deploy the data collection infrastructure using AWS SAM.
* Automate coffee price and weather data collection.
* Store data following a unified Data Contract.
* Check data quality and monitor collection jobs.
* Provide clean input data for the Data Analytics subsystem.

<!-- TODO: Add the Data Collection & Storage flow diagram (Figure 5.6 - draw.io) here -->

### 5.4.2. Data Sources and Regional Configuration

The system collects five main groups of data:

| Data Group | Source | Purpose |
| --- | --- | --- |
| Coffee Price | Chocaphe.vn or valid CSV | Track coffee prices by province |
| Current Weather | Open-Meteo Forecast API | Monitor current weather conditions |
| Weather Forecast | Open-Meteo - GFS Seamless | Provide a 7-day weather forecast |
| Historical Weather | Open-Meteo Historical API - ERA5 | Provide historical weather records |
| Forecast Verification | Open-Meteo Previous Runs API and ERA5 | Provide data to evaluate 24h, 48h, and 72h forecasts |

Weather data is collected across five representative Robusta coffee growing areas in the Central Highlands.

| Area | Weather Region ID | Market Region ID |
| --- | --- | --- |
| Buon Ma Thuot | dl-bmt | dak-lak |
| Buon Ho | dl-bh | dak-lak |
| Gia Nghia | dn-gn | dak-nong |
| Di Linh | ld-dl | lam-dong |
| Pleiku | gl-pl | gia-lai |

Separating weatherRegionId from marketRegionId lets the system track weather at specific locations while managing coffee prices at the provincial level.

Notes:

* ERA5 is reanalysis data rather than direct weather station measurements.
* Automated price collection is only enabled when data source usage conditions are met.

### 5.4.3. Prepare the Data Collection Module

#### Step 1. Go to the Source Directory

After completing the prerequisites in Section 5.3, open PowerShell in the project folder:

```powershell
cd D:\AWS\project_agripulse
git branch --show-current
cd data-collection
```

Make sure your active branch is integration/agripulse.

#### Step 2. Set Up the Python Environment

```powershell
py -3.12 -m venv .venv312
.\.venv312\Scripts\Activate.ps1

python -m pip install -r requirements-dev.txt
```

#### Step 3. Run Unit Tests

```powershell
python -m pytest tests/ -q
```

These tests verify the collection, normalization, validation, and error-handling logic before deploying to AWS.

Expected result: All tests pass without errors.

![Data Collection Pytest results](/images/5-Workshop/5.3-Data-collection/local-pytest-pass.png "Data Collection Pytest results (Figure 5.7a)")

![Local collectors execution output](/images/5-Workshop/5.3-Data-collection/local-collectors-run.png "Local collectors execution output (Figure 5.7b)")

#### Folder Structure

```text
data-collection/
|-- docs/
|-- fixtures/
|-- scripts/
|-- src/
|   |-- collectors/
|   |-- config/
|   |-- services/
|   |-- utils/
|-- tests/
|-- requirements-dev.txt
|-- README.md
|-- template.yaml
```

### 5.4.4. Deploy Infrastructure Using AWS SAM

AWS SAM is used to define and deploy AWS resources as Infrastructure as Code (IaC). This keeps infrastructure setups repeatable and consistent across DEV and INT environments.

#### Step 1. Prepare the Lambda Deployment Package

```powershell
python -m scripts.prepare_lambda
```

#### Step 2. Validate and Build the SAM Template

```powershell
sam validate --lint
sam build
```

#### Step 3. Deploy the Data Collection Stack

For a new INT environment, deploy the stack first with the collection schedules turned off:

```powershell
sam deploy `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --capabilities CAPABILITY_NAMED_IAM `
  --resolve-s3 `
  --parameter-overrides `
    Environment=int `
    EnableWeatherSchedules=false `
    EnablePriceSchedule=false `
    PriceCollectionEnabled=false
```

Keeping the schedules disabled at first lets you verify the infrastructure and initial data before turning on automated runs.

If the INT stack is already running, skip the initial deployment and check the current configuration to avoid disrupting the integrated environment.

#### Step 4. Verify the CloudFormation Stack

1. Open the AWS Management Console.
2. Select the Asia Pacific (Singapore) Region.
3. Open AWS CloudFormation.
4. Choose the agripulse-int-data stack.
5. Review the Resources, Outputs, and Events tabs.

Main resources created by the SAM template:

| Resource | Name or Configuration |
| --- | --- |
| CloudFormation Stack | agripulse-int-data |
| AWS Lambda | agripulse-int-data-collector |
| DynamoDB Table | agripulse-int-source-data |
| Scheduler Group | agripulse-int-data |
| Collector Failure Queue | agripulse-int-collector-failures |
| Scheduler DLQ | agripulse-int-scheduler-dlq |
| CloudWatch Log Group | /aws/lambda/agripulse-int-data-collector |
| IAM Roles | Execution roles for Lambda and Scheduler |
| CloudWatch Alarms | Monitor errors and collection status |

Expected result: The stack reaches CREATE_COMPLETE or UPDATE_COMPLETE.

![SAM deploy TV1 output](/images/5-Workshop/5.3-Data-collection/sam-deploy-tv1.png "SAM deploy TV1 output (Figure 5.8a)")

![TV1 CloudFormation stack outputs](/images/5-Workshop/5.3-Data-collection/tv1-stack-outputs.png "TV1 CloudFormation stack outputs (Figure 5.8b)")

### 5.4.5. Configure Amazon DynamoDB

Amazon DynamoDB serves as the source database for AgriPulse. The table stores multiple types of records together using a Partition Key and Sort Key to identify each item.

#### Table Configuration

| Attribute | Value |
| --- | --- |
| Table name | agripulse-int-source-data |
| Partition key | PK - String |
| Sort key | SK - String |
| Capacity mode | On-demand |
| DynamoDB Streams | Enabled |
| Stream view type | NEW_IMAGE |
| TTL attribute | expiresAt |
| Snapshot retention | 30 days |

On-demand capacity handles traffic spikes during scheduled runs without manual capacity planning.

#### Key Design

The SourceData table uses the following key patterns:

| Data Type | Partition Key (PK) | Sort Key (SK) |
| --- | --- | --- |
| Price | PRICE#marketRegionId#seriesId | DATE#YYYY-MM-DD |
| Current Weather | WEATHER#weatherRegionId#CURRENT | LATEST |
| Forecast Weather | WEATHER#weatherRegionId#FORECAST | LATEST |
| Reanalysis | WEATHER#weatherRegionId#REANALYSIS | DATE#YYYY-MM-DD |
| Verification | VERIFY#weatherRegionId#model#leadHours | DATE#YYYY-MM-DD |
| Health | Current/Forecast PK | HEALTH |
| Snapshot | Current/Forecast PK | SNAPSHOT#id |

For example, the current weather record for Buon Ma Thuot uses:

```json
{
  "PK": "WEATHER#dl-bmt#CURRENT",
  "SK": "LATEST"
}
```

This is an example of the key structure, not an actual data record.

#### Verify the DynamoDB Table

1. Open the Amazon DynamoDB Console.
2. Select Tables.
3. Choose agripulse-int-source-data.
4. Check the Partition Key, Sort Key, and Capacity Mode.
5. Check DynamoDB Streams and Time to Live settings.

![SourceData table schema in DynamoDB](/images/5-Workshop/5.3-Data-collection/dynamodb-source-schema.png "SourceData table schema in DynamoDB (Figure 5.9a)")

![SourceData DynamoDB Streams enabled](/images/5-Workshop/5.3-Data-collection/source-stream-enabled.png "SourceData DynamoDB Streams enabled (Figure 5.9b)")

### 5.4.6. Configure AWS Lambda Data Collector

AWS Lambda runs the collection, normalization, validation, and storage tasks.

#### Lambda Function Configuration

| Attribute | Value |
| --- | --- |
| Function name | agripulse-int-data-collector |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Memory | 256 MB |
| Timeout | 120 seconds |
| Handler | src.app.lambda_handler |

#### Environment Variables

| Environment Variable | Role |
| --- | --- |
| SOURCE_TABLE_NAME | Target DynamoDB table name |
| APP_ENV | Identifies DEV or INT environment |
| PRICE_COLLECTION_ENABLED | Controls automated coffee price collection |

Lambda uses the IAM Execution Role defined in the SAM template to access DynamoDB and send failed events to Amazon SQS.

#### Test the Lambda Function

1. Open the AWS Lambda Console.
2. Select agripulse-int-data-collector.
3. Go to the Test tab.
4. Create a Test Event with:

```json
{
  "job": "current"
}
```

5. Run the Test Event.
6. Check the execution result and CloudWatch Logs.

Other jobs can be tested using their corresponding payloads:

| Task | Event payload |
| --- | --- |
| Current Weather | {"job":"current"} |
| Weather Forecast | {"job":"forecast"} |
| Historical Weather | {"job":"historical","days":7} |
| Forecast Verification | {"job":"verification","days":7} |
| Coffee Price | {"job":"price"} |

Only run the Coffee Price task when automated price collection is permitted and enabled.

![Data Collector check scripts output](/images/5-Workshop/5.3-Data-collection/check-scripts-output.png "Data Collector check scripts output (Figure 5.10a)")

![CloudWatch heartbeat metrics and logs](/images/5-Workshop/5.3-Data-collection/cloudwatch-heartbeat.png "CloudWatch heartbeat metrics and logs (Figure 5.10b)")

### 5.4.7. Automate Data Collection with EventBridge Scheduler

Amazon EventBridge Scheduler triggers the Data Collector Lambda automatically without keeping any servers or background processes running.

#### Schedule Configuration

| Job | Frequency | Time |
| --- | --- | --- |
| Current Weather | Every 30 minutes | Periodic |
| Weather Forecast | Every 3 hours | Periodic |
| Coffee Price | 4 times/day | 06:00, 10:00, 14:00, 18:00 |
| Historical Weather | Once/day | 01:00 |
| Forecast Verification | Once/day | 02:00 |

Cron schedules use the Asia/Ho_Chi_Minh timezone. Current and Forecast schedules run periodically, so the exact start time depends on when the schedule was created. Coffee Price only runs when enabled.

#### Enable Weather Schedules

After testing the Lambda function and preparing initial data, update the stack:

```powershell
sam deploy `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --capabilities CAPABILITY_NAMED_IAM `
  --resolve-s3 `
  --parameter-overrides `
    Environment=int `
    EnableWeatherSchedules=true `
    EnablePriceSchedule=false `
    PriceCollectionEnabled=false
```

To enable automated coffee price collection, both EnablePriceSchedule and PriceCollectionEnabled must be set to true.

#### Verify the Scheduler

1. Open the Amazon EventBridge Console.
2. Go to Scheduler -> Schedule groups.
3. Select the agripulse-int-data group.
4. Check the status, schedule expression, and Lambda target for each job.

![Collection schedules in EventBridge Scheduler](/images/5-Workshop/5.3-Data-collection/eventbridge-schedules.png "Collection schedules in EventBridge Scheduler (Figure 5.11)")

### 5.4.8. Data Quality and Failure Handling

To keep input data reliable, the subsystem runs validation and update rules before writing records to DynamoDB.

#### Data Processing Rules

* Normalize values to consistent units and formats.
* Use UTC ISO 8601 format for timestamps.
* Use the Vietnam timezone for market dates.
* Do not interpolate missing coffee price data.
* Avoid duplicate writes and never overwrite newer data with older data.
* Keep the latest valid record if an external source fails.
* Separate test data from operational data.

HEALTH records track the latest collection attempt, the last successful collection, and any error details.

#### Failure Handling

<!-- TODO: Add the data collection failure handling diagram (Figure 5.12) here -->

The system uses two separate Amazon SQS queues to tell event delivery failures apart from Lambda execution failures.

| Setting | Value |
| --- | --- |
| Scheduler maximum retry attempts | 2 |
| Lambda asynchronous retry attempts | 1 |
| Maximum event age | 900 seconds |
| SQS message retention | 14 days |
| CloudWatch Logs retention | 7 days |

CloudWatch monitors Lambda errors, throttling, queued messages, and weather collection heartbeats.

### 5.4.9. Testing and Validation

After deployment, verify the stored data in the INT environment using the scripts provided in the repository.

Check weather data:

```powershell
python -m scripts.check_weather_aws --env int
```

Check historical backfill data:

```powershell
python -m scripts.check_backfill --env int
```

Check coffee price data:

```powershell
python -m scripts.check_prices --env int
```

You can also inspect items directly in the console under DynamoDB -> Explore items.

#### Validation Criteria

| Test case | Expected result | Actual result |
| --- | --- | --- |
| TC-TV1-01 | Stack deploys successfully | Pending evidence |
| TC-TV1-02 | Current weather data available for 5 areas | Pending evidence |
| TC-TV1-03 | 7-day weather forecast data available | Pending evidence |
| TC-TV1-04 | Valid price data available for 4 provinces | Pending evidence |
| TC-TV1-05 | Historical weather data available | Pending evidence |
| TC-TV1-06 | Forecast verification data available for 24h, 48h, and 72h | Pending evidence |
| TC-TV1-07 | Newer data is not overwritten by older data | Pending evidence |
| TC-TV1-08 | Scheduler runs according to configured schedules | Pending evidence |
| TC-TV1-09 | TV2 receives events from DynamoDB Streams | Pending evidence |

### 5.4.10. Integration with Data Analytics

Once data collection and storage are ready, this subsystem provides three main outputs for Data Analytics through CloudFormation Outputs.

| Output | Purpose |
| --- | --- |
| SourceTableName | Identifies the source data table |
| SourceTableArn | Grants read permissions to the table |
| SourceStreamArn | Sets up the Lambda Event Source Mapping for TV2 |

<!-- TODO: Add the integration flow diagram between Data Collection and Data Analytics here -->

HEALTH and SNAPSHOT records do not directly trigger the analytics pipeline. Filtering stream events (accepting only matching LATEST or DATE# records from DynamoDB Streams with NEW_IMAGE) prevents unnecessary Lambda invocations and lowers processing costs.

For large historical data loads, run the backfill before enabling the Stream Event Source Mapping or use a controlled rebuild process.

The Data Collection subsystem provides the source data and DynamoDB Streams, while the Data Analytics subsystem consumes those events and runs the analysis.
