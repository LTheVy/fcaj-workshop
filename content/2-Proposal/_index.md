---
title: "Proposal"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AgriPulse - A Serverless Platform for Robusta Coffee Market Monitoring, Agro-weather Analytics and Cultivation Advisory on AWS

* Program: First Cloud AI Journey
* Team size: 4 members
* Planned duration: 4 weeks
* Region: Asia Pacific (Singapore), ap-southeast-1
* Architecture: Serverless, event-driven
* Repository: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
* Dashboard: [AgriPulse](https://d2escos1j99vfn.cloudfront.net/)

### 1. Background and Motivation

#### 1.1. Project Overview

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
| Data Collection & Storage | data-collection/template.yaml | Scheduled Lambda data collection, normalization, and DynamoDB SourceData storage. |
| Analytics | analytics/template.yaml | DynamoDB Streams and scheduled Lambda analysis, Configuration and RegionalInsights storage, notification requests to SQS. |
| Web & API | web-api/infrastructure/template.yaml | HTTP API, read Lambda, and static frontend via S3 and CloudFront. |
| Notification | notification/template.yaml | SQS, DLQ, notification Lambda, Notifications table, and Amazon SES. |

Source data to dashboard: price and weather sources -> scheduled collector Lambda -> DynamoDB SourceData -> Streams and Analytics Lambda -> RegionalInsights. The user loads the frontend via CloudFront and S3. The frontend calls the HTTP API, whose Lambda reads authorized DynamoDB data and returns results prepared in advance, avoiding repeating the full analysis on each page request.

Eligible event to email: Analytics identifies an eligible notification event and records the result and processing state under the outbox design -> SQS Notification Queue -> Notification Lambda checks recipient eligibility, state, version, and duplicates -> Amazon SES. Retry, DLQ, and recovery mechanisms improve reliability and limit duplicate sends.

![AgriPulse Overall Architecture on AWS](/images/architecture/AgriPulse.png "AgriPulse Overall Architecture on AWS")

#### 2.2. AWS Service Selection

| AWS Service | Reason |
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
* Amazon RDS: Coffee prices, weather records, configurations, and insights prepared in advance are queried by PK/SK keys and tied directly to DynamoDB Streams, making DynamoDB On-demand a better fit without fixed relational database instance costs.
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
| Monitoring | CloudWatch Logs, Metrics, and Alarms for the pipeline and queues. |
| Performance and cost | Results prepared in advance, event-driven Lambda, usage monitoring, right-sizing, and cleanup. |

These choices address Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.

### 3. Activities and Outputs

#### 3.1. Four-Week Plan

| Phase | Main Activities | Expected Outputs |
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

The monthly INT workload covers a 30-day period in the Asia Pacific Singapore region with assumed traffic of 50,000 HTTP requests and 1,000 email recipients per month. The table below matches the AWS Pricing Calculator estimate dated December 20, 2026, before discounts and Free Tier credits.

| Item | Assumed Monthly Usage | Estimated Cost USD/month |
| --- | --- | ---: |
| Amazon CloudWatch | 15 standard alarms at $1.50, 20 custom metrics at $6.00, 1 GB log ingestion at $0.70, 0.5 GB-Mo log storage at $0.015 | 8.2150 |
| Amazon CloudFront | 100,000 HTTPS requests at $0.12, 5 GB outbound data transfer at $0.60 | 0.7200 |
| AWS Lambda | 65,750 requests at $0.0132, 25,478.125 GB-s compute at $0.4246 | 0.4378 |
| Amazon DynamoDB | 1.2M read units at $0.171, 0.2M write units at $0.142, 1 GB-Mo storage at $0.00 | 0.3130 |
| Amazon SQS | 300,000 requests including polling, retry, and DLQ | 0.1200 |
| Amazon SES | 1,000 email recipients | 0.1000 |
| Amazon API Gateway | 50,000 HTTP API requests | 0.0625 |
| Amazon S3 | 1 GB-Mo Standard at $0.025, 1,000 PUT at $0.005, 10,000 GET at $0.004 | 0.0340 |
| Amazon EventBridge Scheduler | 4,770 scheduled invocations | 0.0000 |
| Amazon SNS | 100 publishes and 100 email notifications | 0.0000 |
| Total estimated cost before discounts | 20 usage lines, $10.0023 exact | 10.00 |
| Historical cost in Calculator export | Historical usage shown in Calculator export, not verified billing | 0.00 |

Schedule baseline includes 1,440 current weather runs, 240 forecast runs, 120 price runs, 60 history and verification runs, 2,880 analytics ticks, and 30 daily digests, totaling 4,770 scheduled invocations, plus 9,480 assumed stream-triggered analytics invocations.

CloudWatch is the largest cost item at $8.22, around 82% of the total, because the estimate reserves room for 20 custom metrics alongside 15 standard alarms. The historical cost of $0.00 in the Calculator export does not confirm zero actual project charges, as no separate AWS Billing or Cost Explorer report for AgriPulse INT is attached. The estimate does not include DEV resources, taxes, or unexpected retry spikes.

### 5. Project Team

| Member | Subsystem | Main Responsibilities |
| --- | --- | --- |
| Member 1 | Data Collection & Storage | Data collection, normalization, DynamoDB SourceData, Scheduler, Data Contract, source monitoring, DEV and INT deployment. |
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

#### 6.2. Risks and Solutions

| Risk | Solution |
| --- | --- |
| Price page or usage terms change | Verify permission, validate records, and use permitted CSV fallback when applicable. |
| Missing or stale weather data | Bounded retries, retain last valid results, display freshness, and limit sensitive advice. |
| Insufficient historical data or farm-level mismatch | Suppress insufficient-sample statistics and disclose representative locations and reanalysis limitations. |
| Integration issues or duplicate events | Stable Data Contract, independent DEV, retry/idempotency tests, outbox, and DLQ controls. |
| Failed or duplicate email | Check recipient eligibility, quota, and send state, distinguishing SES acceptance from inbox receipt. |
| Unsupported cultivation rules | Use reviewed and referenced guidance, avoiding dosage or exact irrigation instructions. |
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
