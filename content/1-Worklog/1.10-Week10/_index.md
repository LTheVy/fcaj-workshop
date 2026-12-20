---
title: "Worklog Week 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Weekly Objectives

* Participate in planning the AgriPulse project and clarify the needs of Robusta coffee growers.
* Define the MVP scope, target AWS architecture, team responsibilities and acceptance criteria.
* Confirm TV3 responsibility for the website, backend API and application infrastructure.

### Tasks

| Day | Task | Start Date | Completion Date | Resources |
| --- | --- | --- | --- | --- |
| 2 | - Discuss AgriPulse ideas and regional information requirements.<br>- Identify Robusta coffee growers as the target users and document the problem of collecting prices, weather and cultivation guidance from many sources. | 30/11/2026 | 30/11/2026 | |
| 3 | - Review and narrow the MVP scope.<br>- Confirm core features: regional selection, price/SMA, weather, cultivation windows, ET₀, forecast verification and sourced advice.<br>- Document excluded items such as IoT, AI-generated advice and public email subscriptions. | 01/12/2026 | 01/12/2026 | |
| 4 | - Draft an event-driven serverless AWS architecture.<br>- Identify the roles of Lambda, DynamoDB, EventBridge Scheduler, API Gateway, S3, CloudFront and SQS. | 02/12/2026 | 02/12/2026 | |
| 5 | - Divide TV1–TV4 responsibilities.<br>- Receive TV3 scope: BackendApi, HTTP API, website, private S3, CloudFront/OAC, freshness and local rain confirmation.<br>- Record required inputs and deliverables for integration. | 03/12/2026 | 03/12/2026 | |
| 6 | - Agree on a 15-day implementation plan with integration milestones and continue development using fixtures until INT resources are available.<br>- Define API-read requirements, missing/stale data behavior, CORS, S3 security and TV3 acceptance criteria. | 04/12/2026 | 04/12/2026 | |

### Outcomes

* Completed the initial AgriPulse planning stage and confirmed the MVP scope.
* Learned the overall architecture and dependencies between four subsystems.
* Defined TV3 responsibilities, integration inputs and deliverables.
* Established a foundation for API, fixture and UI development in the following week.
