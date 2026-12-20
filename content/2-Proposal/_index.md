---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## AgriPulse - A Serverless Platform for Robusta Coffee Market Monitoring, Agro-weather Analytics and Cultivation Advisory on AWS

* Program: First Cloud AI Journey
* Team size: 4 members
* Planned duration: 4 weeks
* Region: Asia Pacific (Singapore), ap-southeast-1
* Architecture: Serverless, event-driven
* Repository: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
* Dashboard: [AgriPulse](https://d2escos1j99vfn.cloudfront.net/)

### 1. Background and Motivation

#### 1.1. Executive Overview

Robusta coffee growers in Vietnam's Central Highlands need market prices, weather updates, and cultivation information. These data are distributed across several sources, making regular collection and comparison inconvenient.

AgriPulse proposes a centralized platform that collects and processes domestic coffee prices, weather information, and curated cultivation knowledge. Regional results are delivered through a web dashboard, and eligible events can generate email notifications. A serverless, event-driven AWS design supports scheduled jobs and variable access patterns without continuously managed servers.

The platform is a proof of concept for information support, not a substitute for farm-level observation or professional agronomic advice.

#### 1.2. Problem and Objectives

* Market monitoring: prices vary by date and region, requiring consistent records, history, and change analysis.
* Weather information: hourly forecasts need to be summarized into useful time windows for cultivation activities.
* Cultivation knowledge: reference material needs to be organized by season and relevant conditions.
* Reliability and automation: missing, outdated, or unavailable source data can affect recommendations, so the pipeline needs validation, failure handling, and monitoring.

The objective is to integrate four automated subsystems on AWS so users can access regional information through a single dashboard. Pay-per-use, infrastructure as code, and event-driven execution support the intended trial scale.

#### 1.3. Features and Use Cases

| Capability | Intended Scope |
| --- | --- |
| Coffee prices | Domestic prices, history, changes, SMA7, and SMA30 where sufficient valid data exist. |
| Weather | Open-Meteo current, hourly forecast, and historical data, with update-time checks. |
| Analytics | Weather windows, rainfall and ET0 summaries, and source-referenced rule-based cultivation information. |
| Forecast evaluation | Historical forecasts compared against reference data, publishing metrics only when samples are sufficient. |
| Web and notification | Dashboard, HTTP API, briefings, and email notifications for valid configured recipients. |
| Operations | AWS SAM IaC, logging, monitoring, retry, DLQ, cost controls, and cleanup. |

Users select a region to review prices, changes, weather, and cultivation information. Eligible configured events can generate email notifications to valid recipients.

#### 1.4. Success Conditions

* Collect, validate, store, and process data consistently through all four subsystems.
* Display corresponding API information in the dashboard and deliver eligible notifications to valid recipients.
* Provide repeatable deployment, error visibility, and cost and resource controls.
* Deliver source code, architecture diagrams, evidence, and a bilingual reproducible workshop.

#### 1.5. Assumptions and Constraints

* Target users are Central Highlands Robusta growers, with 20 to 50 users and 4 to 10 email recipients as trial assumptions.
* INT uses Singapore, and source availability, usage permissions, and provider quotas constrain data collection.
* Regional information and metrics depend on coverage, sample counts, and freshness, and do not replace farm observations or professional agronomic advice.
* The account-level lab budget target is 10 USD per month.

### 2. Solution Architecture and Technical Plan

#### 2.1. System Architecture

Four SAM stacks separate operational responsibilities and integrate through data or event interfaces and configuration. DEV supports independent development, while INT uses Singapore.

| Subsystem | SAM template | Main responsibilities |
| --- | --- | --- |
| Data Collection & Storage | data-collection/template.yaml | Scheduled Lambda acquisition, normalization, and DynamoDB SourceData storage. |
| Analytics | analytics/template.yaml | DynamoDB Streams and scheduled Lambda analysis, Configuration and RegionalInsights storage, notification requests to SQS. |
| Web & API | web-api/infrastructure/template.yaml | HTTP API, read Lambda, and static frontend via S3 and CloudFront. |
| Notification | notification/template.yaml | SQS, DLQ, notification Lambda, Notifications table, and Amazon SES. |

Source data to dashboard: price and weather sources -> scheduled collector Lambda -> DynamoDB SourceData -> Streams and Analytics Lambda -> RegionalInsights. The user loads the frontend via CloudFront and S3. The frontend calls the HTTP API, whose Lambda reads authorized DynamoDB data and returns precomputed results, avoiding repeating the full analysis on each page request.

Eligible event to email: Analytics identifies an eligible notification event and records the result and processing state under the outbox design -> SQS Notification Queue -> Notification Lambda checks recipient eligibility, state, version, and duplicates -> Amazon SES. Retry, DLQ, and recovery mechanisms improve reliability and limit duplicate sends.

![AgriPulse Overall Architecture on AWS](/images/architecture/AgriPulse.png "AgriPulse Overall Architecture on AWS")

#### 2.2. AWS Service Selection

| AWS Service | Rationale |
| --- | --- |
| AWS Lambda | Event-driven and scheduled compute without continuous server maintenance. |
| Amazon EventBridge Scheduler | Periodic data collection, analytics, and briefing execution. |
| Amazon DynamoDB and Streams | Key-based data retrieval and change-triggered processing for source and configuration data. |
| Amazon SQS and DLQ | Decouple analysis from email processing and isolate failures under a redrive policy. |
| Amazon API Gateway | Expose HTTP endpoints backed by Lambda data retrieval. |
| Amazon S3 and CloudFront | Store and distribute static frontend over HTTPS using a private bucket and Origin Access Control. |
| Amazon SES | Send mail to eligible recipients. |
| AWS IAM | Limit permissions according to subsystem responsibilities. |
| Amazon CloudWatch | Operational logs, metrics, and alarms across the pipeline. |
| AWS SAM and CloudFormation | Repeatable infrastructure deployment and stack-based cleanup. |
| AWS Budgets and Amazon SNS | Configurable billing and operational alerts. |

The architecture intentionally avoids the following services because they do not fit the system's workload and actual scope:

* Amazon EC2: Collection runs on schedules and analytics runs on events with light traffic, so pay-per-execution AWS Lambda avoids paying for idle always-on servers and OS maintenance.
* Amazon RDS: Coffee prices, weather records, configurations, and precomputed insights are queried by PK/SK keys and tied directly to DynamoDB Streams, making DynamoDB On-demand a better fit without fixed relational database instance costs.
* Dedicated VPC and NAT Gateway: Lambda functions only call public HTTPS data APIs and managed AWS services via IAM without accessing private network resources, avoiding hourly NAT Gateway charges.
* Amazon Bedrock: Cultivation advice is generated deterministically by a Rule Engine using weather thresholds and reviewed agronomic rules, keeping outputs predictable without model inference costs.
* AWS IoT: Weather data is gathered from public regional APIs at pilot scale rather than from physical field sensors.

#### 2.3. Implementation Approach

AWS SAM defines separate stacks for the four subsystems. Members develop in parallel on DEV with agreed contracts and fixtures, then integrate using actual outputs and parameters in INT. Source and configuration are versioned in GitHub, and each subsystem is validated before running both end-to-end flows.

#### 2.4. Security, Reliability and Monitoring

| Area | Design Intent |
| --- | --- |
| Access | Least-privilege IAM, no hard-coded credentials, and no sensitive log content. |
| Infrastructure and data | HTTPS, private S3 with OAC, and service-level encryption at rest. |
| Reliability | Bounded retries, idempotency, outbox and DLQ controls, plus checks for stale data, duplicate messages, and source failures. |
| Observability | CloudWatch Logs, Metrics, and Alarms for the pipeline and queues. |
| Performance and cost | Precomputed results, event-driven Lambda, usage monitoring, right-sizing, and cleanup. |

These choices address Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.

### 3. Activities and Deliverables

#### 3.1. Four-Week Plan

| Phase | Main Activities | Expected Deliverables |
| --- | --- | --- |
| Week 1 - Discovery and design | Review sources, requirements, and workflows, agree on Data Contract, architecture, IAM, roles, and fixtures. | Proposal, preliminary diagram, contract, and project plan. |
| Week 2 - Development and DEV | Build four subsystems in parallel, create SAM templates, deploy independently, test, and share integration parameters. | Four DEV subsystems, sample data, and integration instructions. |
| Week 3 - INT integration | Deploy in dependency order, connect source-to-dashboard and event-to-email flows, validate errors, schedules, and freshness. | Integration branch, INT dashboard, and integration test records. |
| Week 4 - Testing and completion | E2E, IAM, retry/DLQ, performance, and cost validation, complete diagram, Calculator, bilingual workshop, demo, and cleanup after review. | Evidence pack, workshop, estimate, and completed product. |

#### 3.2. Out of Scope

* ML price or yield forecasts, GenAI or Bedrock, IoT, financial management, and pest diagnosis.
* Precise irrigation or soil moisture measurement, or replacement of agronomic advice.
* Cognito or public email self-registration.
* Large-scale production infrastructure or SLA commitments, as INT serves trial and assessment.

#### 3.3. Path to Trial Operation

1. Finalize the Data Contract and DEV infrastructure.
2. Deploy Notification Base and Data Collection, then hand outputs and parameters to Analytics.
3. Integrate Analytics, Web/API, and Notification Worker while respecting cross-stack dependencies.
4. Enable schedules and notifications in a controlled manner, then validate E2E and monitoring.
5. Publish the demo dashboard and preserve evidence before cleaning unused resources.

### 4. AWS Cost Breakdown

The monthly INT workload is a 30-day Singapore scenario with assumed traffic of 50,000 HTTP requests and 1,000 emails per month.

| Item | Assumed Monthly Usage | Reference Estimate in USD |
| --- | --- | --- |
| EventBridge Scheduler | 4,770 invocations | 0 if free allowance remains |
| Lambda Data Collection | 1,860 requests, 4,650 GB-s | 0.0779 |
| Lambda Analytics | 12,390 requests, 18,585 GB-s | 0.3122 |
| Lambda Web & API | 50,000 requests, 1,875 GB-s | 0.0413 |
| Lambda Notification | 1,500 requests, 375 GB-s | 0.0066 |
| HTTP API | 50,000 requests | 0.0625 |
| SES Essentials | 1,000 emails | 0.1600 |
| DynamoDB and Streams | Read/write units, storage, and billable stream reads | To be measured |
| SQS and DLQ | Requests, polling, and retries | To be measured |
| S3 and CloudFront | Storage, requests, and transfer | To be measured |
| CloudWatch and SNS | Log ingestion, retention, alarms, metrics, and notifications | To be measured |
| DEV and other items | Separate DEV usage and account charges | To be measured |

Schedule baseline: current weather 1,440, forecast 240, price 120, history and verification 60, analytics tick 2,880, and daily digest 30, along with stream-triggered analytics invocations.

Total Lambda workload is 65,750 requests and 25,485 GB-s. Using Singapore reference rates for x86 Lambda, HTTP API, and Amazon SES Essentials, the partial estimate is roughly 0.66 USD per month before Lambda and API free allowances, excluding unmeasured items, data transfer, surcharges, and tax.

### 5. Project Team

| Member | Subsystem | Main Responsibilities |
| --- | --- | --- |
| Member 1 | Data Collection & Storage | Acquisition, normalization, DynamoDB SourceData, Scheduler, Data Contract, source monitoring, DEV and INT deployment. |
| Member 2 | Analytics | Analytics, Configuration and RegionalInsights, outputs, events/outbox, and integration. |
| Member 3 | Web & API | HTTP API, backend Lambda, Dashboard, S3 and CloudFront, retrieval validation. |
| Member 4 | Notification | Queue/DLQ, worker, SES, failure and duplicate handling, and cost coordination. |

The four members work independently and coordinate contracts, configuration, and integration tests.

### 6. Resources, Budget and Risks

#### 6.1. Resources and Cost Control

| Resource | Plan |
| --- | --- |
| Team | Four student members over four weeks. |
| Infrastructure | Authorized AWS account, DEV and INT in Singapore, GitHub, SAM CLI, and AWS CLI. |
| Budget | Account target 10 USD/month with alerts at 50%, 80%, and 100%. |
| Controls | Serverless and on-demand billing, avoid redundant requests, TTL and retention review, disable unused DEV, and retain INT through assessment. |

AWS Budgets provides monitoring alerts rather than an automatic spending ceiling.

#### 6.2. Risk and Mitigation

| Risk | Mitigation |
| --- | --- |
| Price page or usage terms change | Verify permission, validate records, and use permitted CSV fallback when applicable. |
| Missing or stale weather data | Bounded retries, retain last valid results, display freshness, and limit sensitive advice. |
| Insufficient historical data or farm-level mismatch | Suppress insufficient-sample statistics and disclose representative locations and reanalysis limitations. |
| Integration issues or duplicate events | Stable Data Contract, independent DEV, retry/idempotency tests, outbox, and DLQ controls. |
| Failed or duplicate email | Check recipient eligibility, quota, and send state, distinguishing SES acceptance from inbox receipt. |
| Unsupported cultivation rules | Use reviewed and referenced guidance, avoiding dosage or precise irrigation prescriptions. |
| Excess cost or limited AWS access | Budget alerts, usage measurement, IAM review, and cleanup. |

### 7. Overall Verification

#### 7.1. Verification Criteria

| Criterion | Pass Condition |
| --- | --- |
| Collection | Valid records stored according to the Data Contract with source and update timestamps. |
| Analytics | Data processed into corresponding outputs, ensuring insufficient samples do not yield misleading metrics. |
| Web and API | Valid API responses and corresponding dashboard content. |
| Notification | Eligible events reach valid recipients, with inbox receipt verified beyond SES acceptance. |
| Reliability and security | Verify failures, duplicates, DLQ, logs, permissions, and access control. |
| Workshop | Repeatable deployment, evidence, Pricing Calculator, and cleanup. |

#### 7.2. Verification Process

* Each member tests on DEV and shares templates, configuration, data, or interfaces with the team.
* The team tests on INT against test cases, cross-checking source outputs, API/dashboard content, and actual email receipt.
* Review AWS evidence, logs, IAM, cost estimate, and diagram, fixing defects and retesting failed scenarios.
* Finalize source code, bilingual workshop docs, diagrams, and demo, keeping INT running through evaluation.

### References

1. [AgriPulse integration repository](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
2. [Chocaphe.vn - Domestic Coffee Prices](https://chocaphe.vn/)
3. [Open-Meteo Forecast](https://open-meteo.com/en/docs), [Historical Weather](https://open-meteo.com/en/docs/historical-weather-api), [Previous Runs](https://open-meteo.com/en/docs/previous-runs-api)
4. [WASI - Integrated Crop Management for Robusta Coffee](https://wasi.org.vn/quy-trinh-quan-ly-cay-trong-tong-hop-icm-cho-ca-phe-voi-giai-doan-kinh-doanh/)
5. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
6. [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/)
7. [AWS Pricing Calculator](https://calculator.aws/), [Lambda pricing](https://aws.amazon.com/lambda/pricing/), [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/), [SES pricing](https://aws.amazon.com/ses/pricing/), [EventBridge pricing](https://aws.amazon.com/eventbridge/pricing/)
