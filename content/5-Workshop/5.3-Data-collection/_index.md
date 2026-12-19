---
title : "Data Collection and Storage (TV1)"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

#### Introducing the TV1 Module (`DataCollector`)

The **Data Collection & Storage** module (branch `feature/tv1-data-collection`, directory `data-collection/`), built by TV1, collects scheduled weather feeds (current conditions, 7-day forecasts, ERA5 historical reanalysis, and 24/48/72-hour forecast verification pairs) from **Open-Meteo**, as well as domestic Robusta coffee prices from **Chocaphe.vn** (with verified CSV fallback import).

Every record is schema-validated, normalized to standard units, and persisted into the `SourceData` Amazon DynamoDB table (`agripulse-<env>-source-data`) using conditional writes that protect newer data from stale overwrites, track `HEALTH` metadata, and emit changes over **DynamoDB Streams (`NEW_IMAGE`)** for TV2.

#### Content

1. [SourceData Schema and Normalization](5.3.1-data-model/)
2. [Local Collector Runs and Unit Tests](5.3.2-local-test/)
3. [Deploy the DataCollector Stack to AWS](5.3.3-deploy-collector/)
4. [Enable Schedules and Heartbeat Monitoring](5.3.4-schedule-monitoring/)
