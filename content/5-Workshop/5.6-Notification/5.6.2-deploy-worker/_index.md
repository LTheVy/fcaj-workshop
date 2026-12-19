---
title : "Upgrade Stack to Phase=worker in Dry-Run Mode"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.6.2 </b> "
---

#### Objective

Upgrade `agripulse-int-notification` (created in Step 5.4.2) from `Phase=base` to `Phase=worker` in safe `SendMode=dry-run`, wiring `NotificationWorker` to TV1 and TV2 tables, and inspect `notification_dry_run` logs in CloudWatch.

{{% notice note %}}
**Reload variables if you opened a new PowerShell window:**
```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$InsightsTable   = Get-StackOutput agripulse-int-analytics RegionalInsightsTableName
```
{{% /notice %}}

#### 1. Update `agripulse-int-notification` to `Phase=worker`

Run `sam validate`, `sam build`, and `sam deploy` with `Phase=worker`, `SendMode=dry-run`, and `EnablePolling=false` so queued INT messages are preserved until ready:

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
  --parameter-overrides `
    Environment=int `
    Phase=worker `
    UseFixtures=false `
    EnablePolling=false `
    SendMode=dry-run `
    SourceTableName=$SourceTableName `
    InsightsName=$InsightsTable
```

**Expected result:** `agripulse-int-notification` reaches `UPDATE_COMPLETE`. Open [CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-notification` → **Parameters** tab to confirm `Phase=worker`, `SendMode=dry-run`, `EnablePolling=false`, `SourceTableName=agripulse-int-source-data`, and `InsightsName=agripulse-int-tv2-RegionalInsights`.

![TV4 Worker Parameters](/images/5-Workshop/5.6-Notification/tv4-worker-deploy.png)

{{% notice warning %}}
**CloudFormation Rules check:** TV4 enforces parameter guardrails: `SendMode=test` is only valid on `dev` with `UseFixtures=true`, whereas `int` permits `SendMode=dry-run` or `SendMode=live` (requiring `SesFrom` and `SesIdentity`).
{{% /notice %}}

#### 2. Inspect `notification_dry_run` Logs in CloudWatch

In `dry-run` mode, `NotificationWorker` validates `SourceData`, `RegionalInsights`, and matching `Notifications` rows **without creating `DELIVERY#` rows or calling SES**, logging `notification_dry_run` instead.

Open [CloudWatch Console → Log groups](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logsV2:log-groups) → `/aws/lambda/agripulse-int-notification-worker` → filter by `notification_dry_run`.
**Expected result:** Shows `notification_dry_run kind=PRICE_CHANGE` (or `DIGEST` / `CORRECTION`) log lines when the worker is exercised.

![Dry-Run CloudWatch Logs](/images/5-Workshop/5.6-Notification/dry-run-cloudwatch-logs.png)
