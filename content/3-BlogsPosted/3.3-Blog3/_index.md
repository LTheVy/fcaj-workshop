---
title: "Blog 3"
date: 2026-11-27T14:37:00+07:00
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Designing a Serverless Batch Pipeline with EventBridge Scheduler and DynamoDB GSI

### Publication Details

- **Author** · Triệu Phúc Hiếu
- **Published** · 27 November 2026, 14:37
- **Community** · AWS Study Group VN
- [View the original Facebook post](https://www.facebook.com/photo?fbid=2408790806615152&set=gm.2351171968981095&idorvanity=660548818043427)

## Core content

Every morning, the batch lists subscribers, fetches weather by district, and sends notices. The path is **EventBridge Scheduler → Lambda → district query on a DynamoDB GSI → one Weather API call per district → notifications**.

### 1. EventBridge Scheduler or Step Functions?

The batch lists subscribers, fetches weather, and sends notifications. The author chose **EventBridge Scheduler + Lambda** at **06:30 Vietnam time** using cron(30 6 * * ? *), timezone **Asia/Ho_Chi_Minh**, and Flexible Time Window **OFF**.

The post cites **US East (N. Virginia) pricing in November 2026**: Standard at **USD 25 per million transitions** with 4,000 free transitions per month, Express at **USD 1 per million requests** plus duration and memory, and **14 million free Scheduler invocations per month**. At roughly 30 runs per month, workflow complexity drove the choice. Step Functions is useful for workflows requiring fan-out/fan-in, branching, state tracking, or step-specific retries.

### 2. Two retry layers and idempotency

Scheduler retries **delivering** an event to the target. Lambda asynchronous invocation retries **processing** after acceptance. The experiment sets a **1,800-second** maximum event age for both layers, **two retries** at Scheduler with an SQS Standard DLQ, and **one retry** at Lambda with an on-failure destination.

Each notification record uses **(date, recipient)** as its key. A conditional write using **attribute_not_exists** allows one invocation to claim it. A crash after claiming and before sending can skip a notification. The proposed improvement claims the record with **PROCESSING** and **lease_expires_at**, records **SENT** on success, and allows a claim after lease expiry. A crash after the send and before the SENT update can still yield a duplicate. The author prefers fewer missed weather notices. AWS Lambda Powertools offers a utility worth evaluating, while send-side effects still need an explicit policy.

### 3. A sparse GSI keyed by district

Using status = ACTIVE as the partition key concentrates activity on very few values and requires grouping in the application. The revised design uses **active_district** as the partition key, **user_id** as the sort key, and an **INCLUDE** projection for necessary fields. U001, U002, and U004 map to CU_MGAR, KRONG_PAC, and BUON_MA_THUOT, respectively. Inactive U003 has no active_district and stays out of the sparse index.

The batch needs a list of supported districts. Remove active_district in the same UpdateItem that marks a subscriber inactive. GSI reads are eventually consistent. If an unsubscribe must take effect immediately, recheck the base-table item before sending. A disproportionately busy district can be split into shards such as BUON_MA_THUOT#0..N.

### 4. One Weather API call per district

Query subscribers by district, fetch weather once, reuse the response, and create one notification per recipient. With **25 subscribers** in **Cư M’gar, Krông Pắc, and Buôn Ma Thuột**, the example cuts API calls from **25 to 3** by grouping work and reusing data.

### 5. When to change the design

Distributed Map is a fit for larger datasets, such as files read from S3 via ItemReader. This design does not query DynamoDB directly through ItemReader. A Query using the SDK integration can feed a Map, subject to the **256 KiB** state payload limit. As the batch grows, an intermediate option is to enqueue districts on SQS and let Lambda process districts concurrently. Lambda's **15-minute** maximum timeout is another trigger for reassessing the single-function approach.

### 6. Takeaways

Choose orchestration based on the workflow, make retries idempotent in the application, design keys for access patterns, and group recipients around shared data. These decisions matter even for a small batch.

## Architecture Diagram

![EventBridge Scheduler, Lambda, DynamoDB sparse GSI, and Weather API workflow](../../images/3-BlogsPosted/serverless-weather-batch-pipeline.png)

## References

1. [AWS Step Functions Pricing](https://aws.amazon.com/step-functions/pricing/)
2. [Amazon EventBridge Pricing](https://aws.amazon.com/eventbridge/pricing/)
3. [Distributed Map ItemReader](https://docs.aws.amazon.com/step-functions/latest/dg/input-output-itemreader.html)
4. [EventBridge Scheduler for Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)
5. [EventBridge Scheduler Schedule Types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
6. [Configuring a Schedule's Dead-Letter Queue](https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html)
7. [DynamoDB design paper, USENIX ATC 2022](https://www.usenix.org/conference/atc22/presentation/elhemali)
8. [DynamoDB GSI Write Throttling and Back Pressure](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html)
