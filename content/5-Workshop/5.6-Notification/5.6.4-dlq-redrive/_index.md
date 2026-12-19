---
title : "DLQ Failure Drill, Redrive, and SNS Alarms"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.6.4 </b> "
---

#### Objective

Understand the SES delivery state machine, execute a poison-message drill into the **Dead-Letter Queue (DLQ)** on DEV, inspect the SQS redrive console, and configure CloudWatch Alarm notifications via Amazon SNS.

#### 1. Delivery States and Error Handling in `aws_store.py`

`NotificationWorker` disables automatic boto3 SES retries (`retries={"total_max_attempts": 1}`) to prevent duplicate sends during timeouts. Every attempt resolves to one of four states:

| State | Cause | Worker / SQS Behavior |
|---|---|---|
| `SENT` | SES accepted the email and returned `MessageId` | Deletes SQS message, stores `sesMessageId` |
| `RETRYABLE` | SES throttling (`Throttling`, HTTP `429`) | Reports `batchItemFailures` for SQS redelivery |
| `FAILED` | Permanent rejection (`4xx` other than `408`) | Persists `FAILED`, does not retry |
| `UNKNOWN` | Timeout or ambiguous transport error after calling SES | Persists `UNKNOWN` to block duplicates; requires manual reconciliation |

#### 2. Poison-Message Drill into the Dead-Letter Queue (`smoke --case dlq`)

`NotificationQueue` sets `VisibilityTimeout: 180` seconds and `maxReceiveCount: 5`. After 5 failed attempts, SQS moves the message to `NotificationDLQ`.

1. Against DEV stack `agripulse-dev-tv4`, inject an intentionally invalid payload (`{"schemaVersion":999}`):

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
python scripts/lab.py --profile agripulse smoke --case dlq
```

2. Wait ~15 minutes (5 receives × 180s visibility timeout), then open [Amazon SQS Console → Queues](https://ap-southeast-1.console.aws.amazon.com/sqs/v3/home?region=ap-southeast-1#/queues) and filter by `agripulse`.
**Expected result:** **Messages available** on the DLQ (`agripulse-dev-tv4-NotificationDLQ-...`) increments to `1`.

![SQS Queues and DLQ Counts](/images/5-Workshop/5.6-Notification/sqs-dlq-messages.png)

#### 3. Inspect the SQS DLQ Redrive Console

1. Click `agripulse-dev-tv4-NotificationDLQ-...` in the SQS queue list.
2. Locate the **Start DLQ redrive** button in the top-right toolbar. (Only redrive messages once you inspect the root cause and fix the consumer/data; invalid schema payloads such as `{"schemaVersion":999}` will return to the DLQ after 5 more attempts.)

![SQS DLQ Redrive Console](/images/5-Workshop/5.6-Notification/sqs-dlq-redrive.png)

#### 4. CloudWatch Alarms and SNS Notifications (`OpsEmail`)

1. Open [CloudWatch Console → Alarms](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#alarmsV2:) and filter by `agripulse-int-notification`.
**Expected result:** Lists all 4 TV4 alarms (`QueueAgeAlarm`, `DeliveryErrorAlarm`, `WorkerErrorAlarm`, `WorkerDLQAlarm`). Notice `QueueAgeAlarm` enters **In alarm** whenever messages wait in `NotificationQueue` for over 5 minutes while `EnablePolling=false`; **Actions** displays `No actions` until `OpsEmail` is supplied.

![TV4 Notification Alarms](/images/5-Workshop/5.6-Notification/sns-alarm-subscription.png)

2. To enable email notifications via SNS `OpsTopic` and create the 10 USD/month lab budget, pass `OpsEmail=<ops-email> CreateAccountBudget=true` in `sam deploy` for `agripulse-int-notification`, then click **Confirm subscription** in the AWS SNS confirmation email.

{{% notice info %}}
If an item stays stuck in `SENDING` after a sudden Lambda timeout, pause polling, verify SES logs, and conditionally update `status = SENDING AND updatedAt = <observed-value>` to `UNKNOWN` to block duplicate sends. Never reset `SENDING` or `UNKNOWN` back to `RETRYABLE`.
{{% /notice %}}
