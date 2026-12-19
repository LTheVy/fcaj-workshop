---
title : "Monitoring, Cost Management, and End-to-End Testing (Bonus)"
date : 2024-01-01
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

#### Objective

Monitor CloudWatch Alarms across all 4 stacks, trace cross-module execution via CloudWatch Logs Insights, verify the end-to-end pipeline, and track spending with AWS Budgets.

#### 1. CloudWatch Alarms Across All 4 INT Stacks

1. Open [CloudWatch Console → Alarms → All alarms](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#alarmsV2:) and filter by `agripulse`.

| Module | Alarm Name / Component | Metric & Threshold | Operational Purpose |
|---|---|---|---|
| **TV1** | `agripulse-int-collector-errors`, `collector-throttles` | `AWS/Lambda` `Errors` / `Throttles` >= 1 | Detects `DataCollector` execution errors or throttling |
| **TV1** | `agripulse-int-scheduler-dlq`, `collector-failures` | `AWS/SQS` `ApproximateNumberOfMessagesVisible` >= 1 | Detects failed Scheduler deliveries or async invocations |
| **TV1** | `agripulse-int-heartbeat-{current,forecast,historical,verification}` | `AgriPulse/int/DataCollector` < 1 (`TreatMissingData: breaching`) | Alerts when a scheduled job misses its window or targets |
| **TV2** | `agripulse-int-tv2-AnalysisEngine-Errors` | `AWS/Lambda` `Errors` >= 1 | Detects analytics or outbox processing failures |
| **TV2** | `agripulse-int-tv2-TechnicalDlq-Visible` | `AWS/SQS` `ApproximateNumberOfMessagesVisible` >= 1 | Alerts when Stream/Scheduler events enter `AnalyticsTechnicalDlq` |
| **TV2** | `agripulse-int-tv2-Stream-IteratorAge` | `AWS/Lambda` `IteratorAge` >= 300,000 ms (5 min) | Alerts on DynamoDB Stream processing lag |
| **TV4** | `WorkerDLQAlarm`, `QueueAgeAlarm` | SQS DLQ > 0; oldest message > 300s | Alerts on poison messages or stalled queue consumption |
| **TV4** | `WorkerErrorAlarm`, `DeliveryErrorAlarm` | Lambda `Errors` > 0; Metric Filter `AgriPulse/Notifications` > 0 | Alerts on SES failures (`FAILED`/`UNKNOWN`) via `OpsTopic` |

**Expected result:** Filtered alarms display clear `OK` / `In alarm` states and trigger thresholds.

![CloudWatch Alarms Overview](/images/5-Workshop/5.7-Monitoring/cloudwatch-alarms-overview.png)

#### 2. Cross-Module CloudWatch Logs Insights Query

1. Open [CloudWatch Console → Logs Insights](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logs-insights:).
2. Under **Select log group(s)**, select all three INT Lambda Log Groups:
   + `/aws/lambda/agripulse-int-data-collector`
   + `/aws/lambda/agripulse-int-tv2-AnalysisEngine`
   + `/aws/lambda/agripulse-int-notification-worker`
3. Set the time range to **1w**, paste the query below, and click **Run query**:

```text
fields @timestamp, @logStream, @message
| filter @message like /ERROR|FAILED|UNKNOWN|notification_dry_run|HEARTBEAT|region_analysis/
| sort @timestamp desc
| limit 50
```

**Expected result:** Returns the timeline histogram and matching log entries across all 3 Lambda functions (`region_analysis`, `HEARTBEAT`, `notification_dry_run`).

![CloudWatch Logs Insights](/images/5-Workshop/5.7-Monitoring/logs-insights-query.png)

#### 3. End-to-End Verification Checklist

1. **TV1:** `agripulse-int-data-collector` writes fresh `CURRENT` and `PRICE` items to `agripulse-int-source-data` (`isFixture = false`).
2. **TV2:** DynamoDB Streams triggers `agripulse-int-tv2-AnalysisEngine`, increments `BRIEFING#LATEST` `version` in `agripulse-int-tv2-RegionalInsights`, and enqueues `QUEUED` events to `NotificationQueue`.
3. **TV3:** `GET $ApiUrl/regions/dl-bmt/briefing` returns HTTP `200` with the updated `version` and `Cache-Control: no-store`; the CloudFront `$WebUrl` renders the new values.
4. **TV4:** `agripulse-int-notification-worker` consumes the SQS message, records one `EVENT#<eventId>/DELIVERY#<subId>` item as `SENT`, and delivers the email to the verified inbox.

#### 4. Cost Governance with AWS Budgets and Pricing Calculator

1. Open [AWS Billing and Cost Management → Budgets](https://console.aws.amazon.com/billing/home#/budgets).
2. When `agripulse-int-notification` is deployed with `CreateAccountBudget=true` and `OpsEmail=<ops-email>`, AWS Budgets creates **`agripulse-int-notification-lab`** (**10 USD/month**) with alerts at **50%**, **80%**, and **100%**. Before enabling that parameter, the Budgets overview displays only pre-existing account budgets (such as `My-200$-budget`). Budgets alert only and do not halt services.

![AWS Budgets Console](/images/5-Workshop/5.7-Monitoring/aws-budget-10usd.png)
