---
title: "Demo, Outcomes and Lessons Learned"
date: 2026-12-19
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

### 5.11.1. Overview

This section explains how AgriPulse is verified after integrating all four subsystems in the AWS INT environment in Singapore (ap-southeast-1).

The demo focuses on end-to-end operation across the whole platform, from data collection and analysis to Dashboard display and email notifications.

Verification goals include:

* Automatic data collection and updates.
* Smooth data exchange between subsystems.
* Data analysis and daily briefing generation.
* Information delivery through the Web Dashboard and HTTP API.
* Email notification delivery when event conditions are met.
* System monitoring and error detection during operation.

### 5.11.2. Product Demonstration

#### Access the AgriPulse Dashboard

Users can open the application through Amazon CloudFront without installing any extra software.

The Dashboard serves as the end-user interface, giving farmers access to coffee prices, weather conditions, and analytical insights.

Live Dashboard URL: [https://d2escos1j99vfn.cloudfront.net/](https://d2escos1j99vfn.cloudfront.net/)

Demo Video on YouTube: [https://www.youtube.com/watch?v=zPE-Jdbjm0k](https://www.youtube.com/watch?v=zPE-Jdbjm0k)

{{< youtube zPE-Jdbjm0k >}}

![AgriPulse Dashboard overview in INT](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png "AgriPulse Dashboard overview in INT (Figure 5.55)")

#### System Demo Flows

The demo is split into two main business flows:

* Flow 1 - From data sources to Dashboard: External data sources (coffee prices and weather) -> TV1 Data Collection & Storage (collect, normalize, and store) -> TV2 Analytics (analyze and write outputs) -> TV3 Web & API (query and serve data) -> AgriPulse Dashboard.
* Flow 2 - From eligible events to email: TV2 Analysis results (event meets notification criteria) -> TV4 Notification (consume and process send request) -> Amazon SES -> User inbox.

<!-- TODO: Add the AgriPulse demo business flow diagram (Figure 5.56) here -->

### 5.11.3. Subsystem Evidence

#### 1. TV1 - Data Collection & Storage

Check the collection jobs and inspect the stored items in Amazon DynamoDB.

Checks to verify:

* EventBridge Scheduler triggers jobs on schedule.
* AWS Lambda collects and normalizes data.
* Records are written to the SourceData table.
* Items contain all required fields under the Data Contract.
* CloudWatch Logs records execution details.

Expected result: Coffee price and weather data are updated automatically, providing clean inputs for Analytics.

![Collected data stored in SourceData table](/images/5-Workshop/5.3-Data-collection/dynamodb-source-items.png "Collected data stored in SourceData table (Figure 5.57)")

#### 2. TV2 - Analytics

Verify that Analytics receives data from TV1, runs analysis, and stores the outputs.

Checks to verify:

* DynamoDB Streams and Lambda Event Source Mapping work as configured.
* Lambda processes incoming records.
* Scheduled analytics jobs run on time.
* Analysis results are saved in DynamoDB.
* Outputs can be consumed by TV3 and TV4.

Expected result: Analytics produces results matching the source data and provides outputs for downstream subsystems.

![Analysis results stored in RegionalInsights](/images/5-Workshop/5.4-Analytics/regional-insights-items.png "Analysis results stored in RegionalInsights (Figure 5.58a)")

![Manual rebuild invocation output](/images/5-Workshop/5.4-Analytics/invoke-rebuild-output.png "Manual rebuild invocation output (Figure 5.58b)")

#### 3. TV3 - Web & API

Verify data retrieval through Amazon API Gateway and display on the Dashboard.

Checks to verify:

* HTTP API accepts requests from the frontend.
* Lambda fetches the matching data from DynamoDB.
* API returns data in the expected structure.
* Dashboard renders the received information properly.
* Amazon CloudFront serves frontend static assets.

Expected result: Users can open the Dashboard and view up-to-date insights from the data processing pipeline.

![HTTP API response](/images/5-Workshop/5.5-Web-API/api-curl-test.png "HTTP API response (Figure 5.59)")

![Data displayed on AgriPulse Dashboard - Weather and Advice](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-2.png "Data displayed on AgriPulse Dashboard - Weather and Advice (Figure 5.60a)")

![Data displayed on AgriPulse Dashboard - Cultivation View](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-3.png "Data displayed on AgriPulse Dashboard - Cultivation View (Figure 5.60b)")

#### 4. TV4 - Notification

Verify notification processing when an event meets business rules.

Checks to verify:

* The notification request is received from the queue.
* Lambda formats the content and checks recipient details.
* Amazon SES accepts the email send request.
* The recipient receives the matching email.
* Delivery status is recorded for tracking.

Expected result: Emails reach the right subscribers with content matching the processed event.

![Notification delivery records with SENT status and sesMessageId](/images/5-Workshop/5.6-Notification/smoke-dedup-sent.png "Notification delivery records with SENT status and sesMessageId (Figure 5.61)")

### 5.11.4. End-to-End Integration Verification

The test cases below verify how well the integrated system meets its requirements.

| ID | Test Scenario | Success Criteria |
| --- | --- | --- |
| E2E-01 | Coffee price collection | Data saved in the expected structure |
| E2E-02 | Weather data collection | Data updated successfully |
| E2E-03 | TV1 and TV2 integration | New data is received and processed |
| E2E-04 | Generate analysis results | Results saved in the output table |
| E2E-05 | Query data via API | Valid HTTP response and payload |
| E2E-06 | Display on Dashboard | Displayed info matches stored data |
| E2E-07 | Send notification | Recipient receives the email |
| E2E-08 | Duplicate event handling | No unintended duplicate side effects |
| E2E-09 | Failed task handling | Errors logged and handled as configured |
| E2E-10 | System monitoring | Processing steps can be traced |

Actual results for each scenario should be recorded after testing with matching screenshots, logs, or data records.

Do not mark a scenario as PASS based solely on a successful CloudFormation Stack deployment.

### 5.11.5. Outcomes Achieved

Within the scope of the integrated architecture and codebase, AgriPulse forms a four-subsystem platform with clear responsibilities, using managed AWS services to handle the full data pipeline.

| Area | Design and Implementation Outcome |
| --- | --- |
| Data Collection & Storage | Built scheduled data collection and storage workflows |
| Data Integration | Connected subsystems through data tables and events |
| Analytics | Built data analysis and daily briefing generation |
| Web & API | Delivered the Dashboard UI and HTTP API |
| Notification | Built email notification workflows |
| Infrastructure | Defined infrastructure using AWS SAM |
| Monitoring | Integrated logging and operational monitoring |
| Cost Control | Established cost estimation and budget tracking |

This architecture allows each subsystem to own a clear set of features while working together as a unified pipeline.

Actual operational outcomes should be backed by the evidence gathered in Sections 5.11.3 and 5.11.4.

### 5.11.6. Technical Challenges and Lessons Learned

#### 1. Aligning Data Contracts Across Subsystems

Developing four subsystems in parallel required strict agreement on data structure, field names, types, key formats, and update timestamps.

Lesson learned: Define the Data Contract before writing code to reduce team dependencies and avoid integration mismatches later.

#### 2. Managing Deployment Dependencies

Subsystems rely on resources and data created by other subsystems. Deploying out of order or passing wrong reference values can break the pipeline.

Lesson learned: Clearly document shared resources, input parameters, CloudFormation Outputs, and stack deployment order.

#### 3. Handling Asynchronous Events

In an event-driven architecture, the same event can be processed more than once due to retries or transient errors.

Lesson learned: Combine idempotency, retries, and Dead-letter Queues where needed to limit duplicate side effects and support recovery.

#### 4. Monitoring a Distributed System

A single Lambda function succeeding does not guarantee the whole business flow finished properly, because errors can still happen downstream.

Lesson learned: Monitor the system end-to-end using CloudWatch Logs, Metrics, and Alarms together rather than checking each resource in isolation.

#### 5. Managing Serverless Costs

Serverless does not automatically mean free. Execution frequency, API traffic, storage volume, and log retention all affect monthly costs.

Lesson learned: Estimate and track costs continuously across development, deployment, and testing.

### 5.11.7. Future Improvements

In the future, AgriPulse can be improved in three areas:

* Improve data quality: Strengthen completeness and consistency checks for external data sources.
* Improve operations: Expand end-to-end testing, automate integration tests, and improve cross-subsystem event tracing.
* Personalize information: Expand briefings and alerts based on each user's region, needs, and preferences.

These are future directions, not features claimed as completed in the current release.
