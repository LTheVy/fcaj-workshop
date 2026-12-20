---
title: "Introduction"
date: 2026-12-19
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 5.1.1. Project Overview

AgriPulse is an AWS-based platform for Robusta coffee market monitoring, weather analytics, and cultivation advisory, targeting coffee farmers in Vietnam's Central Highlands.

The platform is designed using a serverless event-driven architecture that integrates data collection, storage, analysis, and information delivery through a web application and an automated notification system.

This workshop provides practical guidance on deploying, integrating, testing, and operating AgriPulse components on AWS.

![AgriPulse Dashboard UI Overview](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png "AgriPulse Dashboard UI Overview")

### 5.1.2. Problem Statement

Coffee market prices, weather forecasts, and cultivation guidelines are available from multiple independent sources. Coffee farmers must collect, compare, and select information relevant to their production areas.

Additionally, missing, delayed, or interrupted data may affect the reliability of analytical results.

AgriPulse aims to address the following challenges:

* Centralizing coffee price and regional weather data.
* Automating data collection and processing.
* Providing analytical insights and rule-based cultivation guidance.
* Monitoring data freshness and detecting processing failures.
* Delivering information through a web application and automated notifications.

### 5.1.3. Objectives and Scope

This workshop focuses on building an AWS-based data processing system with the following objectives:

* Deploy a serverless event-driven architecture.
* Automate data collection, normalization, and storage.
* Analyze coffee market prices and weather conditions.
* Develop an API and web application to deliver analytical results.
* Integrate notification, monitoring, and error-handling mechanisms.
* Control operational costs and enable repeatable deployments through Infrastructure as Code (IaC).

The system is limited to regional market monitoring and cultivation decision support. AgriPulse does not perform machine learning-based coffee price forecasting, pest diagnosis, or replace professional on-farm assessments.

### 5.1.4. Proposed Solution and Key Features

AgriPulse organizes its processing workflow into four subsystems:

| Subsystem | Main responsibility |
| --- | --- |
| Data Collection & Storage | Collect, normalize, and store coffee price and weather data. |
| Analytics | Analyze price movements, weather conditions, and cultivation guidance. |
| Web & API | Provide APIs and visualize regional information. |
| Notification | Process daily briefings and alerts according to configured settings. |

These subsystems interact through AWS services to reduce direct dependencies between components, automate data processing, and support system monitoring.

### 5.1.5. Learning Outcomes

Upon completing this workshop, participants will be able to:

* Understand serverless event-driven architecture on AWS.
* Deploy infrastructure using AWS SAM and AWS CloudFormation.
* Build an automated data processing pipeline.
* Integrate AWS services for data storage, analysis, and delivery.
* Apply security, monitoring, and failure recovery mechanisms.
* Perform system testing, cost estimation, and AWS resource cleanup.
