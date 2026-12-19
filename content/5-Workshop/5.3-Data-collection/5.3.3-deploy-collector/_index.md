---
title : "Deploy the DataCollector Stack to AWS"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3.3 </b> "
---

#### Objective

Stage TV1's Lambda package, deploy the `agripulse-int-data` CloudFormation stack to `ap-southeast-1` with schedules initially disabled, and capture its stack outputs into PowerShell variables.

#### 1. Stage `build/lambda/`

In `data-collection/template.yaml`, `CodeUri` points to `build/lambda/`. Run `prepare_lambda.py` to copy `src/` and `src/requirements.txt`:

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
.\.venv\Scripts\python.exe -m scripts.prepare_lambda
```

**Expected result:** Terminal prints `Lambda source prepared successfully.` along with the `data-collection\build\lambda` path.

#### 2. Lint and Build with AWS SAM

```powershell
sam validate --lint --region ap-southeast-1
sam build
```

**Expected result:** `sam validate --lint` reports a valid template and `sam build` ends with `Build Succeeded`.

#### 3. Deploy the INT Stack (`agripulse-int-data`)

Deploy initially with `EnableWeatherSchedules=false` and `EnablePriceSchedule=false` so you can backfill historical data safely before turning on automation:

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
    EnableWeatherSchedules=false `
    EnablePriceSchedule=false
```

**Expected result:** SAM prints the CloudFormation changeset and finishes with `Successfully created/updated stack - agripulse-int-data`. Open the [AWS CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-data` → **Events** tab to confirm `CREATE_COMPLETE` / `UPDATE_COMPLETE`.

![CloudFormation Stack Events TV1](/images/5-Workshop/5.3-Data-collection/sam-deploy-tv1.png)

{{% notice warning %}}
**Troubleshooting failed deployments (`ROLLBACK_COMPLETE`):**
+ Open `agripulse-int-data` in CloudFormation Console → **Events** tab and inspect the first red `CREATE_FAILED` event.
+ Common causes: missing `--capabilities CAPABILITY_IAM`, skipping `prepare_lambda` before `sam build` (missing `src.app` module), or a pre-existing `agripulse-int-source-data` table name collision. If stuck in `ROLLBACK_COMPLETE`, run `sam delete --stack-name agripulse-int-data --region ap-southeast-1 --profile agripulse` and retry.
{{% /notice %}}

#### 4. Read CloudFormation Outputs into PowerShell Variables

1. Display all stack outputs:

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --profile agripulse `
  --query "Stacks[0].Outputs" `
  --output table
```

**Expected result:** The table displays all 11 outputs (`SourceTableName`, `SourceTableArn`, `SourceStreamArn`, `DataCollectorFunctionName`, `SchedulerGroupName`, `SchedulerDLQUrl`, `CollectorFailureQueueUrl`, etc.).

![TV1 Stack Outputs](/images/5-Workshop/5.3-Data-collection/tv1-stack-outputs.png)

2. Store the integration outputs using the `Get-StackOutput` helper from Section 5.2:

```powershell
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$SourceTableArn  = Get-StackOutput agripulse-int-data SourceTableArn
$SourceStreamArn = Get-StackOutput agripulse-int-data SourceStreamArn

Write-Output "Table=$SourceTableName"
Write-Output "Stream=$SourceStreamArn"
```

Next, you will backfill 60 days of weather/verification history, enable EventBridge schedules, and verify CloudWatch Heartbeat alarms.
