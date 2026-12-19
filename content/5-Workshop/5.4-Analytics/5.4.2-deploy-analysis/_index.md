---
title : "Deploy TV4 Base Queue and TV2 INT Stack"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.4.2 </b> "
---

#### Objective

Provision TV4's base SQS queue and `Notifications` table (`Phase=base`) to obtain `QueueUrl` and `QueueArn`, then deploy TV2's `agripulse-int-analytics` stack wired to TV1's `SourceData` stream and verify the Lambda triggers.

{{% notice note %}}
**Reload variables if you opened a new PowerShell window:**
```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$SourceTableArn  = Get-StackOutput agripulse-int-data SourceTableArn
$SourceStreamArn = Get-StackOutput agripulse-int-data SourceStreamArn
```
{{% /notice %}}

#### 1. Deploy TV4 Base Stack (`Phase=base`)

Because `agripulse-int-analytics` requires `ExternalQueueUrl` and `ExternalQueueArn` at creation time, deploy `agripulse-int-notification` with `Phase=base` first (creates `Notifications`, `NotificationQueue`, and `NotificationDLQ` only):

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
sam validate --lint --region ap-southeast-1
sam build
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile agripulse `
  --stack-name agripulse-int-notification `
  --parameter-overrides Environment=int Phase=base
```

Inspect and store the base outputs:

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-notification `
  --region ap-southeast-1 `
  --profile agripulse `
  --query "Stacks[0].Outputs" `
  --output table

$QueueUrl = Get-StackOutput agripulse-int-notification QueueUrl
$QueueArn = Get-StackOutput agripulse-int-notification QueueArn
Write-Output "QueueUrl=$QueueUrl"
```

**Expected result:** Outputs show `QueueUrl`, `QueueArn`, `DLQUrl`, `DLQArn`, `NotificationsName`, and `NotificationsArn` (`WorkerName` is added later when upgrading to `Phase=worker` in Step 5.6.2).

![TV4 Base Outputs](/images/5-Workshop/5.4-Analytics/tv4-base-outputs.png)

#### 2. Deploy TV2 INT Stack (`agripulse-int-analytics`)

1. Switch to `analytics/`, validate, and build:

```powershell
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
sam validate --lint --region ap-southeast-1
sam build
```

2. Deploy using `--config-env int` (from `samconfig.toml`) and pass all 5 integration parameters from TV1 and TV4 while keeping `ScheduleState=DISABLED`:

```powershell
sam deploy `
  --config-env int `
  --profile agripulse `
  --parameter-overrides `
    "Environment=int ScheduleState=DISABLED ExternalSourceTableName=$SourceTableName ExternalSourceTableArn=$SourceTableArn ExternalSourceStreamArn=$SourceStreamArn ExternalQueueUrl=$QueueUrl ExternalQueueArn=$QueueArn"
```

{{% notice note %}}
In `analytics/samconfig.toml`, `[int.deploy.parameters]` sets `confirm_changeset = true`. When SAM CLI prompts `Deploy this changeset? [y/N]:`, type **`y`** and press Enter.
{{% /notice %}}

**Expected result:** CloudFormation finishes with `CREATE_COMPLETE`. Open the [CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-analytics` → **Resources** tab to confirm 14 resources (`AnalysisEngineFunction`, `ConfigurationTable`, `RegionalInsightsTable`, `SourceDataStreamMapping`, `ConfigurationStreamMapping`, `AnalyticsTechnicalDlq`, etc.).

![TV2 Stack Resources](/images/5-Workshop/5.4-Analytics/tv2-deploy-int.png)

{{% notice warning %}}
**Troubleshooting:** If `SourceDataStreamMapping` fails during deploy, verify `$SourceStreamArn` is non-empty (`Write-Output $SourceStreamArn`) and keep `CAPABILITY_NAMED_IAM` (applied automatically by `samconfig.toml`) because the template declares an explicit role name `agripulse-int-tv2-AnalysisEngineRole`.
{{% /notice %}}

#### 3. Verify `AnalysisEngine` Lambda Triggers

1. Open [AWS Lambda Console → Functions](https://ap-southeast-1.console.aws.amazon.com/lambda/home?region=ap-southeast-1#/functions) → **`agripulse-int-tv2-AnalysisEngine`**.
2. Click **Configuration** → **Triggers** in the left sidebar.

**Expected result:** **Triggers (4)** lists:
+ 2 DynamoDB Stream triggers (`agripulse-int-source-data` and `agripulse-int-tv2-Configuration`) in **Enabled** state (with `FilterCriteria` skipping `HEALTH` and `SNAPSHOT#`).
+ 2 EventBridge Scheduler triggers (`agripulse-int-tv2-digest-0630` and `agripulse-int-tv2-tick-15m`) in **DISABLED** state.

![Stream Event Mappings](/images/5-Workshop/5.4-Analytics/stream-event-mappings.png)
