---
title: "Solution Architecture"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 5.2.1. Overall Architecture

AgriPulse is built on a serverless, event-driven architecture on AWS in the Asia Pacific (Singapore) Region - ap-southeast-1.

The system is organized into four independent subsystems responsible for data collection, analysis, information delivery, and notifications. Each subsystem is deployed using AWS SAM and AWS CloudFormation, and they connect through DynamoDB tables, DynamoDB Streams, and Amazon SQS.

The architecture separates data collection and analysis from user-facing requests. Analytical results are calculated in advance and stored so the web application can fetch them directly without rerunning the entire processing pipeline on every request.

![AgriPulse Overall Architecture Diagram](/images/architecture/AgriPulse.png "AgriPulse Overall Architecture Diagram")

### 5.2.2. AWS Services and Responsibilities

| Service | Role and Reason for Selection |
| --- | --- |
| AWS Lambda | Runs data collection, analysis, API, and notification functions without managing servers. |
| Amazon DynamoDB | Stores source data, configurations, analysis results, and notification states. |
| DynamoDB Streams | Triggers analysis when relevant source records or configuration items change. |
| Amazon EventBridge Scheduler | Automatically runs scheduled tasks for data collection, freshness checks, and daily briefings. |
| Amazon API Gateway | Provides an HTTP API so the web application can retrieve analysis results. |
| Amazon S3 | Hosts static frontend files in a private bucket. |
| Amazon CloudFront | Delivers the frontend over HTTPS and accesses S3 securely using Origin Access Control. |
| Amazon SQS | Decouples event generation from email delivery, supporting message buffering and retries. |
| Amazon SES | Sends daily briefings and email alerts when live email sending is enabled. |
| Amazon CloudWatch | Monitors logs, execution errors, processing latency, and queue status. |
| AWS IAM | Controls access permissions between AWS services and subsystems. |
| AWS SAM and CloudFormation | Manages and deploys infrastructure using Infrastructure as Code. |
| Amazon SNS | Sends operational alerts when configured. |
| AWS Budgets | Tracks spending against budget thresholds when enabled. |

### 5.2.3. Data and Event Flows

#### A. Flow from Data Sources to the Dashboard

<!-- TODO: Add the data source to dashboard flow diagram here -->

Data collection is triggered automatically by EventBridge Scheduler. DataCollector pulls data from external sources, processes it, and writes it to the SourceData table.

DynamoDB Streams emits event records whenever data changes. AnalysisEngine picks up relevant events, reads the source data along with regional configurations, and runs price analysis, weather checks, cultivation guidance, and reliability scoring.

The results are saved in RegionalInsights. When a user opens the Dashboard, the browser loads the frontend through CloudFront and sends HTTP requests to API Gateway. The Backend API reads the saved results from DynamoDB and returns them to the user.

#### B. Flow from Eligible Events to Email

<!-- TODO: Add the eligible event to email flow diagram here -->

AnalysisEngine identifies business events from analysis results or scheduled briefing runs. The system supports three event types:

* DIGEST: Scheduled summary briefing.
* PRICE_CHANGE: Coffee price movement alert.
* CORRECTION: Update or correction to a previous recommendation.

Events are saved using the Outbox pattern before being sent to the Notification Queue. NotificationWorker reads messages from SQS and checks subscriber details, price thresholds, expiration times, data versions, and delivery status.

When business rules and email settings are met, the worker sends the email through Amazon SES. The processing status is recorded in DynamoDB to prevent duplicate sends and support status tracking.

### 5.2.4. Data Model and Integration

The system uses four main DynamoDB tables in the INT environment:

| Table | Managing Subsystem | Stored Data |
| --- | --- | --- |
| SourceData | TV1 | Coffee prices, weather data, historical records, and source status. |
| Configuration | TV2 | Regional settings and analysis rules. |
| RegionalInsights | TV2 | Analysis results, briefings, alerts, and Outbox records. |
| Notifications | TV4 | Email subscription details and notification delivery status. |

All tables use a partition key (PK) and sort key (SK) with PAY_PER_REQUEST billing mode.

The RegionalInsights table also includes a Global Secondary Index (GSI) named OutboxIndex to query events that need processing or recovery.

### 5.2.5. Deployment Environments and Stack Dependencies

AgriPulse is organized into two environments:

* DEV: Used for independent development and testing of each subsystem. Components can use fixtures or separate test resources.
* INT: Connects all four subsystems into an integrated environment using shared resources and outputs passed between stacks.

Dependencies are managed through CloudFormation Outputs and Parameters.

<!-- TODO: Add the stack dependency diagram here -->

Deploying the Notification Base stack before the Analytics Stack provides the SQS queue needed by TV2. Once TV1 and TV2 export their table details, the Notification Stack is updated to add the worker and required permissions, avoiding circular dependencies between stacks.

### 5.2.6. Architectural Design Decisions

| Design Decision | Reason |
| --- | --- |
| Serverless Architecture | Reduces server management overhead and fits scheduled workloads well. |
| Event-Driven Processing | Triggers analysis on data changes and avoids tight coupling between subsystems. |
| Prepared Analytics Results | Computes and stores results ahead of time to reduce work during user requests. |
| Asynchronous Notification | Separates email sending from the data analysis pipeline. |
| Outbox Pattern | Helps recover events that have not yet been pushed to the queue. |
| Retry, DLQ, and Idempotency | Handles delivery failures cleanly and prevents duplicate notifications. |
| Infrastructure as Code | Standardizes configuration and makes redeployments repeatable. |
| Least Privilege | Limits resource permissions to what each subsystem actually needs. |
