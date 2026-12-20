---
title: "Worklog Week 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Weekly Objectives

* Convert TV3 requirements into an API contract, fixtures and a standalone UI.
* Build a backend API that reads data and handles missing or stale values.
* Create a responsive website that uses fixtures before INT DynamoDB integration.

### Tasks

| Day | Task | Start Date | Completion Date | Resources |
| --- | --- | --- | --- | --- |
| 2 | - Review the existing web API source and identify the remaining Vite/React sample UI.<br>- Finalize three GET routes: `/regions/{id}/briefing`, `/price` and `/weather`; define 200, 404, 405 and 503 responses. | 07/12/2026 | 07/12/2026 | |
| 3 | - Complete fixture-based BackendApi and separate the DynamoDB repository for INT.<br>- Add `Cache-Control: no-store` JSON responses and validate routes, regions and methods.<br>- Write route and freshness tests. | 08/12/2026 | 08/12/2026 | |
| 4 | - Build the React UI for regional selection, price, SMA, weather and advice.<br>- Add loading, error and unavailable states; display `null` for missing data instead of substituting zero. | 09/12/2026 | 09/12/2026 | |
| 5 | - Add forecast, weather-window, water-balance and verification sections.<br>- Add a rain-confirmation control that stores a temporary browser-local value and resets when the region changes.<br>- Add five-minute polling while the tab is active. | 10/12/2026 | 10/12/2026 | |
| 6 | - Prepare SAM resources for BackendApi, HTTP API, private S3 and CloudFront/OAC.<br>- Configure CORS with the CloudFront domain, block public S3 access and define stack outputs.<br>- Run backend tests, frontend lint/build, `sam validate --lint` and `sam build`. | 11/12/2026 | 11/12/2026 | |
| 7 | - Compare the provided INT schema with the adapter assumptions.<br>- Inspect regional configuration and `BRIEFING#LATEST` keys using read-only AWS commands.<br>- Record mismatches that must be corrected before integration. | 12/12/2026 | 12/12/2026 | |

### Outcomes

* Completed an initial website and backend API that run independently with fixtures.
* Added a SAM template and passed test, lint and build checks.
* Identified DynamoDB INT schema differences and avoided drawing integration conclusions from fixtures alone.
* Defined the remaining work: weather-region mapping, real-data normalization and pre-deployment tests.
