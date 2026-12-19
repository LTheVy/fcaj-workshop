---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Turn TV3 requirements into an API contract, fixtures, and an independently developable interface.
* Build a read-only Backend API that handles missing/stale data and prevents response caching.
* Create a responsive website using fixtures before integrating with INT DynamoDB.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review the existing web-api source and identify that the Vite/React frontend is still a starter page.<br>- Define three GET routes: `/regions/{id}/briefing`, `/price`, and `/weather`; specify 200, 404, 405, and 503 responses. | 07/12/2026 | 07/12/2026 |  |
| 3 | - Complete the fixture-mode BackendApi and separate the DynamoDB repository for INT.<br>- Add JSON responses with `Cache-Control: no-store` and validate routes, regions, and methods.<br>- Add tests for routes and freshness behavior. | 08/12/2026 | 08/12/2026 |  |
| 4 | - Build the React interface for region selection, prices, SMA, weather, and advice.<br>- Add loading, error, and unavailable-data states; render `null` as missing data rather than replacing it with zero. | 09/12/2026 | 09/12/2026 |  |
| 5 | - Add display sections for forecasts, weather windows, water balance, and verification.<br>- Add a local rain-confirmation control stored only in the browser, with expiry and reset on region change.<br>- Add five-minute polling while the tab is open. | 10/12/2026 | 10/12/2026 |  |
| 6 | - Prepare SAM resources for BackendApi, HTTP API, private S3, and CloudFront/OAC.<br>- Configure CORS from the CloudFront DomainName, block public bucket access, and export resource URLs/IDs.<br>- Run backend tests, frontend lint/build, `sam validate --lint`, and `sam build`. | 11/12/2026 | 11/12/2026 |  |
| 7 | - Compare the handed-over INT schema with the adapter assumptions.<br>- Inspect region configuration keys and RegionalInsights `BRIEFING#LATEST` keys using read-only AWS CLI commands; record mismatches to fix before integration. | 12/12/2026 | 12/12/2026 |  |

### Week 11 Achievements:

* Completed an initial website and Backend API that run independently with fixtures.
* Added a SAM application template and successfully ran tests, lint, and builds.
* Found that the INT DynamoDB schema differs from the original assumptions; fixtures were not treated as proof of INT integration.
* Identified the next steps: map weather-region IDs, normalize real data, and test before deployment.

