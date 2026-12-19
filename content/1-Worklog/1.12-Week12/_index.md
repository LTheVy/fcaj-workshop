---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Integrate TV3 with real AWS INT data and publish the application over HTTPS.
* Add all five weather stations configured in DynamoDB across four provinces.
* Test the API, interface, and S3 security, and prepare a video storyboard.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Confirm the AWS CLI uses a dedicated IAM user, not root, for deployment.<br>- Inspect INT stack status, Configuration/RegionalInsights table names, and the presence of briefing data. | 14/12/2026 | 14/12/2026 |  |
| 3 | - Update the adapter to read Configuration using `REGIONS / REGION#<weatherRegionId>` and RegionalInsights using `REGION#<weatherRegionId> / BRIEFING#LATEST`.<br>- Normalize price, weather, hourly forecast, advice, verification, and water-balance fields.<br>- Add tests for the adapter and real data schema. | 15/12/2026 | 15/12/2026 |  |
| 4 | - Deploy BackendApi to `agripulse-int-application` with the two INT tables.<br>- Expand the interface selector from two representative regions to five stations: Buôn Ma Thuột, Buôn Hồ, Gia Nghĩa, Di Linh, and Pleiku.<br>- Build the frontend with ApiUrl, upload it to private S3, and invalidate CloudFront. | 16/12/2026 | 16/12/2026 |  |
| 5 | - Call the API for all five stations and verify region names, prices, weather, FRESH status, verification, and water balance.<br>- Confirm the HTTPS website works and direct S3 access returns 403.<br>- Test changing weather stations in the deployed interface. | 17/12/2026 | 17/12/2026 |  |
| 6 | - Change the Backend API to return at most six forecast timestamps with future `validTime`, sorted ascending, excluding past/invalid timestamps.<br>- Add unit tests; run backend tests, frontend lint/build, and SAM validate/build.<br>- Deploy the Lambda update to INT and verify live responses for all five stations. | 18/12/2026 | 18/12/2026 |  |
| 7 | - Compare Pleiku forecast values from the API and interface; confirm zero precipitation/probability came from Open-Meteo values for the displayed timestamps, not frontend defaults.<br>- Draft a short video storyboard, noting representative-station forecast limitations and how to present live data accurately. | 19/12/2026 | 19/12/2026 |  |

### Week 12 Achievements:

* Integrated and deployed TV3 to INT; the API reads real DynamoDB data.
* Enabled selection of all five weather stations across four provinces; API responses match each station.
* Verified HTTPS delivery through CloudFront and blocked direct access to the S3 bucket.
* Updated forecast responses to include six upcoming timestamps; tests confirmed past forecast hours are excluded.
* Prepared video content/storyboard and clarified the meaning of zero-valued forecast data and its limitations.

