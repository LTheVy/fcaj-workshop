---
title : "Analytics and Briefing Engine (TV2)"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

#### Introducing the TV2 Module (`AnalysisEngine`)

The **Analytics & Outbox** module (branch `feature/tv2-analytics`, directory `analytics/`), implemented by TV2 (`NguyenKhacd`), is AgriPulse's analytical core. The `AnalysisEngine` Lambda reacts to **DynamoDB Streams** from both `SourceData` (TV1) and `Configuration` (TV2), plus two **EventBridge Scheduler** jobs (a 15-minute freshness & outbox recovery tick and a daily 06:30 Vietnam-time `DIGEST` generator).

Computed regional insights are stored in `RegionalInsights` (`BRIEFING#LATEST` plus 30-day TTL versioned snapshots `BRIEFING#<version:06d>`), alongside **Transactional Outbox** items (`ALERT#<eventId>`) indexed by `OutboxIndex` for reliable delivery to TV4's SQS queue.

#### Content

1. [Analysis Engines, Reliability Gate, and BRIEFING Schema](5.4.1-analysis-engines/)
2. [Deploy TV4 Base Queue and TV2 INT Stack](5.4.2-deploy-analysis/)
3. [Seed Region/Rule Configuration and Run Controlled Rebuild](5.4.3-seed-rebuild/)
4. [Outbox Pattern, SQS Event Contract, and Schedules](5.4.4-outbox/)
