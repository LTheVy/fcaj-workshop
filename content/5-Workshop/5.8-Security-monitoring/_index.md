---
title: "Security & Monitoring"
date: 2026-12-19
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### 5.8.1. Overview

AgriPulse applies security and monitoring controls to manage access to AWS resources, protect data, and detect issues during operation.

These controls span all four subsystems and focus on:

* Managing access using the Least Privilege principle.
* Protecting data at rest and in transit.
* Separating DEV and INT environments.
* Monitoring Lambda, DynamoDB Streams, and SQS activity.
* Detecting errors and data collection interruptions.
* Recovering failed processing events.

<!-- TODO: Add the security and monitoring architecture diagram for AgriPulse (Figure 5.36 - draw.io) here -->

### 5.8.2. Identity and Access Management

AWS Identity and Access Management (IAM) controls access between system components.

Each Lambda function uses an Execution Role defined in its AWS SAM template. Permissions are scoped to the specific resources and actions needed by each subsystem, following the Least Privilege principle of the AWS Well-Architected Framework.

#### Permissions by Subsystem

| Subsystem | Accessed Resource | Main Permissions |
| --- | --- | --- |
| TV1 - Data Collection | SourceData | Read and write source data |
| TV1 - Data Collection | Collector Failure Queue | Send failed events |
| TV2 - Analytics | SourceData and Streams | Read data and stream events |
| TV2 - Analytics | Configuration | Read settings and stream events |
| TV2 - Analytics | RegionalInsights | Read and write analysis results |
| TV2 - Analytics | NotificationQueue | Send notification events |
| TV3 - Backend API | Configuration, RegionalInsights | Read only |
| TV4 - Notification | SourceData, RegionalInsights | Read only |
| TV4 - Notification | Notifications | Read and update delivery status |
| TV4 - Notification | Amazon SES | Send email from verified identity |

#### Access Control Matrix

Legend: R (Read), RW (Read/Write), Send (Send), Consume (Consume and process).

| Resource | TV1 | TV2 | TV3 | TV4 |
| --- | --- | --- | --- | --- |
| SourceData | RW | R | - | R |
| Configuration | - | R | R | - |
| RegionalInsights | - | RW | R | R |
| NotificationQueue | - | Send | - | Consume |
| Notifications | - | - | - | RW |
| Amazon SES | - | - | - | Send |

This matrix shows the main business-level permissions between Lambda functions and resources. It does not list every logging, DLQ, or deployment permission.

#### IAM Policy Example

Example DynamoDB read policy for BackendApi in the SAM template:

```yaml
Policies:
  - DynamoDBReadPolicy:
      TableName: !Ref ConfigurationTableName

  - DynamoDBReadPolicy:
      TableName: !Ref InsightsTableName
```

The backend only queries data produced by TV2 and never modifies analysis results.

#### Verify an IAM Role

1. Open the AWS Lambda Console.
2. Select the Lambda function to check.
3. Go to Configuration -> Permissions.
4. Open the Execution Role.
5. Review the attached IAM Policies and permitted Resource ARNs.

![IAM Policy configuration](/images/5-Workshop/5.2-Prerequisite/iam-policy.png "IAM Policy configuration (Figure 5.37)")

### 5.8.3. Data Protection

#### Protecting Data at Rest

Amazon DynamoDB encrypts stored data by default. Source records, analysis results, and subscriber details are protected through service-level encryption.

| Resource | Protection Mechanism |
| --- | --- |
| DynamoDB | Encryption at rest and IAM Access Control |
| SQS TV1, TV4 | SQS-managed Server-side Encryption |
| S3 Frontend | Block Public Access and Bucket Policy |
| CloudFront | HTTPS and Origin Access Control |
| API Gateway | HTTPS and CORS configuration |
| Amazon SES | Verified Identity and IAM Policy restricting sender address |

The current SAM templates do not define a custom KMS Customer-managed Key, so no custom key management setup is claimed.

#### Amazon S3 Security

The Frontend Bucket enables all four Block Public Access settings:

```yaml
PublicAccessBlockConfiguration:
  BlockPublicAcls: true
  BlockPublicPolicy: true
  IgnorePublicAcls: true
  RestrictPublicBuckets: true
```

CloudFront uses OAC and SigV4 to access the S3 Origin, keeping the bucket private instead of allowing public access.

#### API Gateway Security

API Gateway configures CORS so the frontend hosted on the CloudFront domain can query data using GET and OPTIONS requests.

Keep in mind that CORS is a browser access control mechanism, not an identity authentication mechanism.

The current HTTP API serves public read data and does not yet use an API Authorizer or Amazon Cognito.

#### Credential Security

During development and deployment, engineers use an authorized AWS CLI Profile. No AWS Access Keys, Secret Access Keys, or credentials are stored in the repository.

![CloudFront OAC and private S3 bucket policy](/images/5-Workshop/5.5-Web-API/cloudfront-oac-policy.png "CloudFront OAC and private S3 bucket policy (Figure 5.38)")

### 5.8.4. Environment Isolation

AgriPulse separates the DEV and INT environments so development and testing do not affect integrated data.

| Aspect | DEV | INT |
| --- | --- | --- |
| Data | Test fixture data | Integrated data |
| Resources | Separate per subsystem | Connects all four subsystems |
| Testing scope | Feature and error-handling tests | End-to-end testing |
| Schedules | Off by default or local runs | Operational schedules enabled |
| Notifications | dry-run or test mode | Supports live notifications |

Resources are separated using Stack Names, Environment Parameters, and environment-specific settings.

This is resource-level and configuration-level isolation, not separate AWS Accounts or separate VPCs for DEV and INT.

### 5.8.5. Amazon CloudWatch Logs

Amazon CloudWatch Logs stores AWS Lambda execution logs to help track behavior and investigate errors.

#### Log Groups

| Subsystem | Log Group | Retention |
| --- | --- | --- |
| TV1 | /aws/lambda/agripulse-int-data-collector | 7 days |
| TV2 | /aws/lambda/agripulse-int-tv2-AnalysisEngine | 14 days |
| TV3 | /aws/lambda/agripulse-int-tv3-api | Not explicitly set in SAM |
| TV4 | /aws/lambda/agripulse-int-notification-worker | 7 days |

Retention periods help control storage size while keeping logs long enough for troubleshooting.

#### Check CloudWatch Logs

1. Open the Amazon CloudWatch Console.
2. Go to Logs -> Log groups.
3. Select the Lambda Log Group.
4. Inspect the Log Streams and execution messages.

You can also tail logs from the AWS CLI:

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-data-collector `
  --since 1h `
  --region ap-southeast-1
```

To stream new logs continuously:

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-tv2-AnalysisEngine `
  --follow `
  --region ap-southeast-1
```

#### CloudWatch Logs Insights

Run this query to search for errors and timeouts:

```text
fields @timestamp, @message
| filter @message like /ERROR|Exception|Task timed out/
| sort @timestamp desc
| limit 50
```

This helps pinpoint when an issue occurred and which task was affected.

![CloudWatch Logs Insights query results](/images/5-Workshop/5.7-Monitoring/logs-insights-query.png "CloudWatch Logs Insights query results (Figure 5.39)")

### 5.8.6. CloudWatch Metrics and Alarms

AgriPulse uses CloudWatch Metrics and Alarms to detect issues in data collection, analysis, and notifications.

#### TV1 - Data Collection Monitoring

| Monitoring Item | Purpose |
| --- | --- |
| Lambda Errors | Detect execution errors |
| Lambda Throttles | Detect concurrency throttling |
| SQS Visible Messages | Detect failed collection events |
| Current Heartbeat | Verify current weather collection |
| Forecast Heartbeat | Verify forecast collection |
| Historical Heartbeat | Verify historical data collection |
| Verification Heartbeat | Verify forecast verification jobs |

TV1 uses Heartbeat Metric Filters to record successful weather collection runs, for example:

```text
HEARTBEAT current SUCCESS
```

Heartbeats catch silent failures when a job stops running or fails to finish, even if no explicit Lambda error is raised.

The current setup does not include a separate Heartbeat Alarm for coffee price collection.

#### TV2 - Analytics Monitoring

| Metric | Threshold |
| --- | --- |
| Lambda Errors | 1 or more errors in 5 minutes |
| Technical DLQ Visible Messages | 1 or more messages in 5 minutes |
| Stream Iterator Age | 300 seconds or higher across two 5-minute periods |

Iterator Age helps spot delays in reading events from DynamoDB Streams.

#### TV3 - Web & API Monitoring

Available AWS metrics to monitor include:

* API Gateway request count.
* HTTP 4xx and 5xx responses.
* API latency.
* Lambda execution errors and duration.
* CloudFront requests and error rate.

The TV3 SAM template does not currently define custom CloudWatch Alarms or API Gateway Access Logs. These can be added later for more proactive monitoring.

#### TV4 - Notification Monitoring

| Metric/Alarm | Threshold |
| --- | --- |
| NotificationDLQ Visible Messages | Greater than 0 |
| Approximate Age of Oldest Message | Greater than 300 seconds across two 60-second periods |
| Worker Errors | Greater than 0 |
| Delivery Errors | Greater than 0 |

TV4 also uses a CloudWatch Metric Filter to catch FAILED and UNKNOWN delivery states as well as NotificationWorker processing errors.

#### Check Alarm States

* OK: The metric is within the allowed threshold.
* ALARM: The metric has breached the alarm condition.
* INSUFFICIENT_DATA: Not enough data yet to evaluate the state.

Open CloudWatch -> Alarms -> All alarms to check the status of all configured alarms.

![CloudWatch Alarms overview](/images/5-Workshop/5.7-Monitoring/cloudwatch-alarms-overview.png "CloudWatch Alarms overview (Figure 5.40)")

### 5.8.7. Retry and Dead-letter Queue

Collection, analysis, and notification jobs can fail due to external source outages, service connection errors, invalid payloads, or resource limits.

AgriPulse uses Retry policies and Dead-letter Queues to handle failed events safely.

#### Error Handling Summary

| Component | Mechanism | Limit |
| --- | --- | --- |
| TV1 Scheduler | Event delivery retry | 2 retries |
| TV1 Lambda | Asynchronous invocation retry | 1 retry |
| TV2 Streams | Event Source Mapping retry | 3 retries |
| TV2 Scheduler | Scheduler retry | 2 retries |
| TV2 Outbox | Retry with backoff and Tick recovery | Per business config |
| TV4 SQS | Redelivery and Redrive Policy | 5 receives |

#### Failure Queues

| Queue | Role |
| --- | --- |
| Scheduler DLQ | Stores Scheduler events that failed delivery in TV1 |
| Collector Failure Queue | Stores failed data collection events |
| Analytics Technical DLQ | Stores failed analytics events |
| Notification DLQ | Stores failed notification messages |

<!-- TODO: Add the failed event handling and recovery flow diagram (Figure 5.41) here -->

TV2 and TV4 enable ReportBatchItemFailures to report errors at the individual record level instead of retrying the entire batch. For SQS, this avoids reprocessing messages that already succeeded in the same batch.

### 5.8.8. Operational Notifications

Amazon SNS is used in TV4 to send operational alerts to administrators when a CloudWatch Alarm changes state (CloudWatch Alarm -> Amazon SNS -> Administrator).

This is enabled by passing the OpsEmail parameter during stack deployment.

#### Comparing the Two Notification Flows

| Aspect | Amazon SES | Amazon SNS |
| --- | --- | --- |
| Recipients | Subscribed users | Administrators |
| Content | Briefings, coffee prices, corrections | Operational alerts |
| Trigger source | NotificationWorker | TV4 CloudWatch Alarms |
| Purpose | Deliver business updates | Detect technical incidents |

SNS configuration is optional, and administrators must confirm the email subscription to receive alerts.

Based on the SAM templates, TV1 and TV2 alarms are not yet wired into a shared SNS topic.

![SNS Topic and alarm subscription](/images/5-Workshop/5.6-Notification/sns-alarm-subscription.png "SNS Topic and alarm subscription (Figure 5.42)")

### 5.8.9. Security and Monitoring Validation

Verify security and monitoring settings in the AWS INT environment.

| Test case | Item | Expected result |
| --- | --- | --- |
| TC-SEC-01 | IAM Execution Roles | Permissions match each subsystem's scope |
| TC-SEC-02 | S3 Public Access | Direct public access is blocked |
| TC-SEC-03 | CloudFront OAC | Website loads properly over HTTPS |
| TC-SEC-04 | API Access | Only designed read endpoints are exposed |
| TC-SEC-05 | DEV/INT Isolation | Fixture data never mixes with live INT data |
| TC-MON-01 | Lambda Logs | Execution logs appear in CloudWatch |
| TC-MON-02 | Collection Heartbeat | Successful collection runs are logged |
| TC-MON-03 | CloudWatch Alarms | Alarms reflect configured metric thresholds |
| TC-MON-04 | Retry and DLQ | Failed events land in the expected queues |
| TC-MON-05 | SNS Notification | Administrators receive alerts when enabled |

Fault-injection tests and DLQ scenarios should be run in DEV or an isolated test environment to avoid disrupting INT.
