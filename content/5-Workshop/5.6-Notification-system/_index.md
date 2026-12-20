---
title: "Notification System"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### 5.6.1. Overview

The Notification System subsystem (TV4) receives events from Data Analytics, matches eligible subscribers, and sends email notifications.

It uses Amazon SQS for asynchronous event delivery, AWS Lambda to process notifications, Amazon DynamoDB to store subscriptions and delivery status, and Amazon SES to send emails.

Main capabilities include:

* Sending daily regional summary briefings.
* Sending alerts when coffee prices cross subscribed thresholds.
* Sending correction notices for earlier briefings.
* Checking data reliability and expiration before sending.
* Preventing duplicate email deliveries.
* Handling failures, recovering events, and monitoring system health.

<!-- TODO: Add the Notification System architecture and delivery flow diagram (Figure 5.21 - draw.io) here -->

### 5.6.2. Prepare the Notification Module

#### Step 1. Set Up the Environment

Open PowerShell and go to the Notification folder:

```powershell
cd D:\AWS\project_agripulse\notification

py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r requirements-dev.txt
```

#### Step 2. Run Unit Tests

```powershell
$env:PYTHONPATH = 'src'

python -m unittest discover -s tests -v
```

#### Step 3. Check AWS Configuration

```powershell
$agriProfile = 'agripulse'

python scripts/lab.py --profile $agriProfile preflight
```

The preflight script checks your AWS account details, Region, Amazon SES status, and sending quotas before deployment.

#### Folder Structure

```text
notification/
|-- docs/
|-- scripts/
|   |-- lab.py
|-- src/
|   |-- aws_store.py
|   |-- worker.py
|-- tests/
|-- README.md
|-- requirements-dev.txt
|-- template.yaml
```

Key files:

* worker.py: processes events, checks subscription rules, and builds email content.
* aws_store.py: interacts with DynamoDB, tracks delivery states, and calls Amazon SES.
* lab.py: helps verify the environment and run smoke test scenarios.

![Notification System local preflight check](/images/5-Workshop/5.6-Notification/lab-preflight-output.png "Notification System local preflight check (Figure 5.22)")

### 5.6.3. Deploy Notification Infrastructure

The Notification subsystem uses a two-phase deployment process to resolve the dependency between TV2 and TV4:

* Phase 1 - Base Infrastructure (TV4): creates the Notifications Table, NotificationQueue, and Dead-letter Queue, then passes the Queue URL and ARN to Data Analytics (TV2).
* Phase 2 - Notification Worker (TV4): connects TV1 SourceData and TV2 RegionalInsights, then runs tests and enables email delivery.

#### Step 1. Validate and Build the SAM Template

```powershell
sam validate --lint --region ap-southeast-1
sam build
```

#### Step 2. Deploy DEV Independently

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --stack-name agripulse-dev-tv4 `
  --parameter-overrides `
    Environment=dev `
    Phase=worker `
    UseFixtures=true `
    EnablePolling=true `
    SendMode=dry-run
```

The DEV environment uses separate test tables to avoid affecting the integrated system.

#### Step 3. Deploy INT - Base Phase

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --stack-name agripulse-int-notification `
  --parameter-overrides `
    Environment=int `
    Phase=base
```

Run this step before deploying TV2 INT. If the stack already exists and is running in Worker Phase, do not redeploy Base Phase.

Retrieve stack outputs:

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-notification `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --query "Stacks[0].Outputs"
```

Pass the QueueUrl and QueueArn values to the Analytics subsystem.

#### Step 4. Deploy INT - Worker Phase

Once TV1 and TV2 have provided their table names:

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --stack-name agripulse-int-notification `
  --parameter-overrides `
    Environment=int `
    Phase=worker `
    UseFixtures=false `
    EnablePolling=false `
    SendMode=dry-run `
    SourceTableName=agripulse-int-source-data `
    InsightsName=agripulse-int-tv2-RegionalInsights
```

The initial setup keeps polling disabled and uses dry-run mode to avoid sending unintended emails.

![Notification Base stack outputs](/images/5-Workshop/5.4-Analytics/tv4-base-outputs.png "Notification Base stack outputs (Figure 5.23a)")

![Notification Worker stack deployment](/images/5-Workshop/5.6-Notification/tv4-worker-deploy.png "Notification Worker stack deployment (Figure 5.23b)")

### 5.6.4. Configure Amazon SQS

Amazon SQS acts as the buffer queue between AnalysisEngine and NotificationWorker.

Separating event generation from email sending lets both subsystems run independently and supports retries when errors occur.

#### NotificationQueue

| Attribute | Configuration |
| --- | --- |
| Queue type | Standard |
| Visibility timeout | 180 seconds |
| Message retention | 4 days |
| Encryption | SQS-managed SSE |
| Maximum receive count | 5 |
| Dead-letter queue | NotificationDLQ |

#### NotificationDLQ

| Attribute | Configuration |
| --- | --- |
| Queue type | Standard |
| Message retention | 14 days |
| Encryption | SQS-managed SSE |

When a message fails processing and reaches the maximum receive count, SQS moves it to the Dead-letter Queue for inspection and troubleshooting.

Physical queue names are generated automatically by CloudFormation. Integration uses the Queue URL and ARN from Outputs rather than hardcoded names.

![NotificationQueue Redrive Policy](/images/5-Workshop/5.6-Notification/sqs-dlq-redrive.png "NotificationQueue Redrive Policy (Figure 5.24a)")

![Messages in NotificationDLQ](/images/5-Workshop/5.6-Notification/sqs-dlq-messages.png "Messages in NotificationDLQ (Figure 5.24b)")

### 5.6.5. Configure AWS Lambda NotificationWorker

#### Lambda Configuration

| Attribute | Value |
| --- | --- |
| Function name | agripulse-int-notification-worker |
| Runtime | Python 3.12 |
| Memory | 256 MB |
| Timeout | 30 seconds |
| Handler | aws_store.lambda_handler |
| Event source | Amazon SQS |
| Batch size | 1 |
| Maximum concurrency | 2 |
| Partial batch failure | Enabled |

Limiting concurrency keeps concurrent executions under control and reduces the risk of exceeding email sending limits.

#### Environment Variables

| Variable | Role |
| --- | --- |
| NOTIFICATIONS_TABLE | Table managing subscriptions and delivery states |
| SOURCE_TABLE | TV1 source data table |
| INSIGHTS_TABLE | TV2 analytics results table |
| SES_FROM | Sender email address |
| SEND_MODE | Notification execution mode |

#### Email Sending Modes

| Mode | Purpose |
| --- | --- |
| dry-run | Tests processing logic without calling SES or writing delivery records |
| test | Sends test emails using fixture data in DEV |
| live | Sends emails using integrated INT data |

Note that dry-run mode still consumes messages from SQS when polling is enabled. Use a separate test queue during acceptance testing.

![NotificationWorker dry-run CloudWatch logs](/images/5-Workshop/5.6-Notification/dry-run-cloudwatch-logs.png "NotificationWorker dry-run CloudWatch logs (Figure 5.25a)")

![Notifications table subscription item](/images/5-Workshop/5.6-Notification/notifications-subscription-item.png "Notifications table subscription item (Figure 5.25b)")

### 5.6.6. Configure Subscription and Delivery Storage

Amazon DynamoDB stores subscriber details and tracks the delivery status of each event.

#### Notifications Table Configuration

| Attribute | Value |
| --- | --- |
| Partition Key | PK - String |
| Sort Key | SK - String |
| Capacity mode | On-demand |
| TTL attribute | ttl |

#### Key Design

| Data Type | Partition Key | Sort Key |
| --- | --- | --- |
| Subscription | REGION#regionId | SUB#id |
| Delivery record | EVENT#eventId | DELIVERY#subscriptionId |

A Subscription record defines the recipient, target region, and alert conditions.

Example price alert subscription:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "SUB#example-001",
  "email": "farmer@example.com",
  "active": true,
  "consent": true,
  "priceSeriesId": "example-series",
  "priceDirection": "ABOVE",
  "priceThresholdVndPerKg": 100000
}
```

This is sample data only. Replace priceSeriesId, email, and threshold values with real subscription details.

The worker only processes subscriptions that are active and have user consent enabled.

### 5.6.7. Process Notification Events

NotificationWorker handles three event types published by TV2.

#### Daily Digest

A regional summary briefing generated by the Analytics subsystem's daily 06:30 schedule.

The email includes:

* Latest coffee price information.
* Recorded temperature.
* Approved cultivation recommendations.
* Briefing validity window and a reminder to check actual farm conditions.

#### Price Change

The worker checks the two most recent valid price sessions from SourceData and compares them against the subscriber's threshold.

An alert is sent only when the price actually crosses the threshold:

* ABOVE: Previous price was below the threshold, and the current price is at or above it.
* BELOW: Previous price was above the threshold, and the current price is at or below it.

For example, using a sample threshold of 100,000 VND/kg (a fictional number to illustrate crossing logic, not an actual market price), an ABOVE alert only fires when the price moves from below 100,000 VND/kg to 100,000 VND/kg or higher.

#### Correction

CORRECTION events update or retract a previously sent briefing.

The worker checks:

* The event has not expired.
* The analysis version matches.
* supersedesEventId identifies the original briefing to correct.
* The correction content is valid.

If data reliability drops to CONFLICT or UNAVAILABLE, the worker can send a retraction notice for earlier advice as long as the original briefing passes Outbox verification checks.

### 5.6.8. Data Freshness Validation

Before sending a notification, NotificationWorker re-validates the source data instead of trusting the SQS message payload alone.

| Condition | Requirement |
| --- | --- |
| Event expiration | Event has not expired |
| Insight version | Matches the latest RegionalInsights version |
| Current Weather | Within the 60-minute freshness limit |
| Forecast Weather | Last successful fetch within 4 hours and forecast still valid |
| Subscription | Active with user consent |
| Fixture | Matches the active sending mode |
| Price Change | Matches the two latest valid price sessions |

Re-checking data right before sending prevents using stale details that may have changed while the event was waiting in the queue.

For correction notices triggered by a drop in data reliability, separate rules apply so the retraction alert can still be delivered.

### 5.6.9. Configure Amazon SES

Amazon Simple Email Service (SES) sends emails to subscribed recipients.

#### Step 1. Verify the Sender Identity

1. Open the Amazon SES Console in the Singapore Region.
2. Go to Verified identities.
3. Click Create identity.
4. Choose to verify an email address or domain.
5. Complete the verification steps.

In SES Sandbox mode, use verified recipient addresses or the Amazon SES Mailbox Simulator for testing.

#### Step 2. Test with Mailbox Simulator

Amazon SES Mailbox Simulator provides a test address for successful delivery:

```text
success@simulator.amazonses.com
```

Configure the DEV environment with:

```text
Environment=dev
Phase=worker
UseFixtures=true
EnablePolling=true
SendMode=test
SesFrom=<Verified sender email>
SesIdentity=<Verified SES identity>
```

After deploying, run the matching test scenarios using scripts/lab.py.

#### Step 3. Enable INT Live Mode

After finishing tests and confirming recipient consent, update the INT stack with:

```text
Environment=int
Phase=worker
UseFixtures=false
EnablePolling=true
SendMode=live
```

Keep SourceTableName and InsightsName unchanged, and provide the verified SesFrom and SesIdentity values.

Before turning on Live Mode, check for any leftover messages in the queue so test or outdated events are not sent out.

![Amazon SES verified identities](/images/5-Workshop/5.6-Notification/ses-verified-identities.png "Amazon SES verified identities (Figure 5.26)")

### 5.6.10. Idempotency and Failure Handling

Amazon SQS Standard can deliver the same message more than once. To prevent duplicate sends, NotificationWorker tracks a Delivery record in DynamoDB.

The record key is built from:

```text
PK = EVENT#eventId
SK = DELIVERY#subscriptionId
```

Each event is tracked individually per subscription.

#### Conditional Write

The worker uses a DynamoDB conditional write so a delivery attempt is only claimed if no record exists yet or its state is RETRYABLE:

```python
ConditionExpression = (
    "attribute_not_exists(PK) OR #state = :retryable"
)
```

This matches the claim() logic in aws_store.py.

#### Delivery States

<!-- TODO: Add a diagram of the main delivery states (Figure 5.27) here -->

| State | Meaning |
| --- | --- |
| SENDING | Delivery is currently in progress |
| SENT | SES accepted the send request |
| RETRYABLE | Error that can be retried |
| FAILED | Send request was permanently rejected |
| UNKNOWN | Send outcome could not be confirmed |
| SKIPPED | Sending conditions are no longer met |

On timeouts or unknown errors, the worker does not immediately retry. This avoids sending duplicates when SES may have accepted the email even though the response was not recorded.

Delivery records are retained for 30 days after event expiration using TTL.

### 5.6.11. Monitoring and Error Recovery

This subsystem uses Amazon CloudWatch to monitor message processing and email delivery.

#### CloudWatch Monitoring

| Alarm | Alarm Condition |
| --- | --- |
| Worker DLQ Alarm | One or more messages in the Dead-letter Queue |
| Queue Age Alarm | Messages sitting in the queue over 300 seconds across two periods |
| Worker Error Alarm | Lambda errors or timeouts |
| Delivery Error Alarm | Delivery errors or unknown send states detected |

CloudWatch Logs are retained for 7 days.

When the OpsEmail parameter is provided, the SAM template creates an Amazon SNS Topic to forward operational alerts to the administrator's email.

#### Error Handling Mechanisms

* Transient errors: The worker returns a failure status so SQS redelivers the message.
* Data or schema errors: Messages move to the DLQ after reaching the retry limit.
* Unknown send errors: The state is preserved for manual review and status tracking.
* Expired events: Skipped without sending.
* DLQ Redrive: Performed after identifying and fixing the root cause.

### 5.6.12. Testing and Validation

The repository includes a script to run notification test scenarios in the DEV environment.

Test price alerts and duplicate events:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case price --repeat 2
```

Test daily digest:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case digest
```

Test correction notices:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case correction
```

Test Dead-letter Queue handling:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case dlq
```

The DLQ scenario can take around 15 minutes or more due to Visibility Timeout and redelivery cycles.

Run these commands only in the DEV environment. Do not inject fixture data into the live INT queue.

#### Test Scenarios

| Test case | Expected result |
| --- | --- |
| TC-TV4-01 | NotificationWorker receives events from SQS |
| TC-TV4-02 | Sends briefings to matching subscriptions |
| TC-TV4-03 | Sends alert when price crosses threshold |
| TC-TV4-04 | Does not send when price stays on the same side of threshold |
| TC-TV4-05 | Prevents duplicate sends for the same eventId |
| TC-TV4-06 | Skips expired events |
| TC-TV4-07 | Skips subscriptions without user consent |
| TC-TV4-08 | Sends valid correction notices |
| TC-TV4-09 | Failed messages move to the DLQ |
| TC-TV4-10 | SES accepts the send request and returns a Message ID |

Note: The SENT status and sesMessageId only confirm that SES accepted the request. Check the actual recipient inbox to verify final email delivery.
