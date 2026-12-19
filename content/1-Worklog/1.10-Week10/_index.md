---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Participate in planning AgriPulse and clarify the needs of Robusta coffee growers.
* Define the MVP scope, proposed AWS architecture, team responsibilities, and acceptance criteria.
* Confirm TV3 ownership of the website, Backend API, and application infrastructure.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Discuss the AgriPulse idea and the need to access information by region.<br>- Identify Robusta growers as the target users and record the difficulty of consulting prices, weather, and cultivation guidance from separate sources. | 30/11/2026 | 30/11/2026 |  |
| 3 | - Review and narrow the MVP scope.<br>- Agree on core features: region selection, price/SMA, weather, cultivation windows, ET₀, forecast verification, and sourced advice.<br>- Record out-of-scope items such as IoT, AI-generated advice, and public email registration. | 01/12/2026 | 01/12/2026 |  |
| 4 | - Draft the AWS serverless event-driven architecture.<br>- Identify the roles of Lambda, DynamoDB, EventBridge Scheduler, API Gateway, S3, CloudFront, and SQS in the data flows. | 02/12/2026 | 02/12/2026 |  |
| 5 | - Participate in dividing responsibilities among TV1–TV4.<br>- Take ownership of TV3: BackendApi, HTTP API, website, private S3, CloudFront/OAC, freshness, and local rain confirmation.<br>- Record dependencies on TV1/TV2 and outputs to hand over to the team. | 03/12/2026 | 03/12/2026 |  |
| 6 | - Agree on a 15-day implementation plan, staged integration, and continued fixture-based development while INT resources are pending.<br>- Identify TV3 requirements for read APIs, missing/stale data, CORS, S3 security, and acceptance testing. | 04/12/2026 | 04/12/2026 |  |

### Week 10 Achievements:

* Completed the initial AgriPulse planning phase and agreed on the MVP scope.
* Understood the overall architecture and dependencies among the four workstreams.
* Clarified TV3 responsibilities, required inputs, and handover deliverables.
* Established a basis for designing the TV3 API, fixtures, and interface in the following week.

