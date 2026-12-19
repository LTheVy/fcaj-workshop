---
title : "Email Notifications and Operations (TV4)"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

#### Introducing the TV4 Module (`NotificationWorker`)

The **Notifications & Operations** module (branch `codex/tv4-notification`, directory `notification/`), developed by TV4 (Phạm Võ Nhất Kha), consumes events from **Amazon SQS**, re-validates price pairs and weather freshness against DynamoDB (`SourceData`, `RegionalInsights`), enforces per-`(eventId, subscriptionId)` idempotency in `Notifications`, and dispatches emails through **Amazon SES** in `ap-southeast-1`.

The stack (`agripulse-int-notification`) deploys in two phases:

+ **`Phase=base`:** Provisioned earlier in Step 5.4.2 to supply `NotificationQueue`, `NotificationDLQ`, and the `Notifications` table to TV2.
+ **`Phase=worker`:** Updates the same stack to attach `NotificationWorker` Lambda, SQS event source mapping (`BatchSize: 1`, `MaximumConcurrency: 2`, `ReportBatchItemFailures`), CloudWatch → SNS alarms, and optional AWS Budgets.

#### Content

1. [Configure Amazon SES Sandbox and Run Preflight](5.6.1-ses-setup/)
2. [Upgrade Stack to Phase=worker in Dry-Run Mode](5.6.2-deploy-worker/)
3. [Create Subscriptions, Verify Deduplication, and Test Live Sending](5.6.3-subscription-test/)
4. [DLQ Failure Drill, Redrive, and SNS Alarms](5.6.4-dlq-redrive/)
