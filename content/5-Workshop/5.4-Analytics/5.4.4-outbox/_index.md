---
title : "Outbox Pattern, SQS Event Contract, and Schedules"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4.4 </b> "
---

#### Objective

Understand TV2's **Transactional Outbox** (`OutboxIndex`), inspect `ALERT#` items in DynamoDB, review how to enable the `tick` and `digest` schedules, and manually test the `tick` job.

#### 1. Inspect Outbox Items (`ALERT#<eventId>`) in `RegionalInsights`

To prevent lost alerts during transient SQS outages, TV2 persists both `BRIEFING#LATEST` and an `ALERT#<eventId>` item in `RegionalInsights`. Undelivered items remain `outboxStatus = "PENDING"` under `outboxPk = "PENDING"` in `OutboxIndex`; once `sqs.send_message` succeeds, TV2 conditionally updates them to `QUEUED` and removes the index keys.

1. Open [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → select `agripulse-int-tv2-RegionalInsights`.
2. Under **Filters**, set **Attribute name** = `SK`, **Condition** = `Begins with`, **Value** = `ALERT#` → click **Run**.

**Expected result:** Lists `ALERT#<regionId>:<type>:...` records with `attemptCount`, `createdAt`, `expiresAt`, and `insightVersion`.

![Outbox Index Items](/images/5-Workshop/5.4-Analytics/outbox-index-items.png)

#### 2. SQS Event Contract Between TV2 and TV4

Three event types are defined in `analytics/docs/analytics_contract_v1.md`:

+ **`DIGEST`:** `eventId = "<regionId>:DIGEST:<YYYY-MM-DD>"` (VN date), emitted at `06:30` by `MorningDigestSchedule`.
+ **`CORRECTION`:** `eventId = "<regionId>:CORRECTION:<insightVersion>"`, linking `supersedesEventId` to the same-day `DIGEST` when conditions or reliability shift significantly.
+ **`PRICE_CHANGE`:** `eventId = "<regionId>:PRICE_CHANGE:<seriesId>:<currentDate>"`, carrying `previousPrice`, `currentPrice`, `previousDate`, `currentDate`, `currency`, and `unit`.

```json
{
  "schemaVersion": 1,
  "isFixture": false,
  "eventId": "dl-bmt:DIGEST:2026-12-15",
  "regionId": "dl-bmt",
  "type": "DIGEST",
  "insightVersion": 101,
  "expiresAt": "2026-12-16T08:00:00Z",
  "supersedesEventId": null,
  "payload": {}
}
```

#### 3. Inspect and Enable TV2 EventBridge Schedules (`ScheduleState=ENABLED`)

1. Open [Amazon EventBridge Console → Scheduler → Schedules](https://ap-southeast-1.console.aws.amazon.com/scheduler/home?region=ap-southeast-1#schedules) and filter by `agripulse-int-tv2`.
**Expected result:** Initially deployed with `ScheduleState=DISABLED`, `agripulse-int-tv2-digest-0630` (`cron(30 6 * * ? *)`) and `agripulse-int-tv2-tick-15m` (`rate(15 minutes)`) appear in **Disabled** state as shown below.

![TV2 Schedules (Default Disabled)](/images/5-Workshop/5.4-Analytics/tv2-schedules-enabled.png)

2. When the team is ready for automated runs on INT, update `agripulse-int-analytics` with `ScheduleState=ENABLED` (type `y` at the changeset prompt):

```powershell
sam deploy `
  --config-env int `
  --profile agripulse `
  --parameter-overrides `
    "Environment=int ScheduleState=ENABLED ExternalSourceTableName=$SourceTableName ExternalSourceTableArn=$SourceTableArn ExternalSourceStreamArn=$SourceStreamArn ExternalQueueUrl=$QueueUrl ExternalQueueArn=$QueueArn"
```

#### 4. Manually Invoke `tick` and Inspect `tick_complete` Logs

Whether schedules are enabled or disabled, you can trigger the two-step `tick` job manually (via `payload-tick.json`) to verify freshness checks and `OutboxIndex` recovery:

```powershell
'{"source":"scheduler","job":"tick"}' | Out-File -Encoding ascii payload-tick.json
aws lambda invoke `
  --function-name agripulse-int-tv2-AnalysisEngine `
  --payload fileb://payload-tick.json `
  out_tick.json `
  --region ap-southeast-1 `
  --profile agripulse
Get-Content out_tick.json
```

**Expected result:** `out_tick.json` returns `step1Freshness` and `step2Recovery` with empty error lists. In CloudWatch Log Analytics / Logs Insights, filtering for `tick_complete` confirms `"step": "tick_complete", "outcome": "DONE"` (the screenshot below captures a `tick_complete` event from DEV stack `agripulse-dev-tv2` while INT schedules are Disabled).

![Tick Complete Log Event](/images/5-Workshop/5.4-Analytics/manual-tick-invoke.png)

TV2 is now computing insights and emitting events. Next, you will deploy TV3's backend HTTP API and CloudFront-backed React frontend.
