---
title: "Worklog Week 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Weekly Objectives

* Integrate TV3 with real AWS INT data and deploy it over HTTPS.
* Configure all five weather locations in DynamoDB across four provinces.
* Test the API, website and S3 security and prepare a demo-video script.

### Tasks

| Day | Task | Start Date | Completion Date | Resources |
| --- | --- | --- | --- | --- |
| 2 | - Confirm that AWS CLI uses a dedicated IAM user rather than root for deployment operations.<br>- Inspect INT stack status, Configuration/RegionalInsights tables and briefing data. | 14/12/2026 | 14/12/2026 | |
| 3 | - Update the adapter to read `REGIONS / REGION#<weatherRegionId>` configuration and `REGION#<weatherRegionId> / BRIEFING#LATEST` insights.<br>- Normalize price, weather, hourly forecast, advice, verification and water-balance fields.<br>- Add adapter tests and real-schema test coverage. | 15/12/2026 | 15/12/2026 | |
| 4 | - Deploy BackendApi to `agripulse-int-application` using two INT tables.<br>- Expand the region selector from representative locations to five locations: Buon Ma Thuot, Buon Ho, Gia Nghia, Di Linh and Pleiku.<br>- Build the frontend with `ApiUrl`, upload it to private S3 and invalidate CloudFront. | 16/12/2026 | 16/12/2026 | |
| 5 | - Call the API for all five locations and compare region names, prices, weather, `FRESH` status, verification and water balance.<br>- Verify HTTPS website access and confirm direct S3 access returns 403.<br>- Test region switching on the deployed website. | 17/12/2026 | 17/12/2026 | |
| 6 | - Limit API forecasts to six future entries with valid `validTime`, sort them by time and exclude past or invalid entries.<br>- Add unit tests and run backend tests, frontend lint/build and SAM validate/build.<br>- Deploy the Lambda update to INT and verify live responses for all five locations. | 18/12/2026 | 18/12/2026 | |
| 7 | - Compare Pleiku forecast values in the API and UI; confirm rain probability and precipitation values originate from Open-Meteo rather than frontend defaults.<br>- Prepare a short-video storyboard and clarify forecast-location limitations. | 19/12/2026 | 19/12/2026 | |

### Outcomes

* Integrated and deployed TV3 to INT with real DynamoDB data.
* Added all five weather locations across four provinces.
* Verified CloudFront HTTPS delivery and private S3 access.
* Limited forecasts to six future entries and eliminated expired forecast values.
* Completed the demo-video script and explained zero-valued measurements and forecast limitations.
