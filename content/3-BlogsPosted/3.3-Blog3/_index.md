---
title: "Blog 3"
date: 2026-11-27T14:37:00+07:00
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Designing a serverless batch pipeline with EventBridge Scheduler and DynamoDB GSI: architectural decisions from implementation

### Post Information

- **Author** · Triệu Phúc Hiếu
- **Published** · November 27, 2026, 14:37
- **Community** · AWS Study Group VN
- [View the original post on Facebook](https://www.facebook.com/photo?fbid=2408790806615152&set=gm.2351171968981095&idorvanity=660548818043427)

## Main Content

Every morning, the system retrieves subscribers, fetches weather by district and sends notifications. The flow is **EventBridge Scheduler → Lambda → DynamoDB GSI query by district → one Weather API call per district → notification delivery**.

### 1. EventBridge Scheduler or Step Functions?

The batch currently performs three activities: reads subscribers, fetches weather and creates and sends notifications. The author chose **EventBridge Scheduler + Lambda**, running at **06:30 Vietnam time** using `cron(30 6 * * ? *)`, timezone `Asia/Ho_Chi_Minh` and Flexible Time Window `OFF`.

Reference prices cited for **US East (N. Virginia), November 2026** include Standard **$25 per million transitions**, 4,000 free transitions per month, Express **$1 per million requests** plus duration and memory, and Scheduler's free tier of 14 million invocations per month. With roughly 30 runs per month, implementation complexity is the dominant factor. Step Functions is preferable when fan-out/fan-in, branching, state management or per-step retry behavior is needed.

### 2. Two retry layers and idempotency

Scheduler retries event delivery to the target. Lambda asynchronously retries event processing after Lambda receives the event. The test configuration used a maximum event age of **1,800 seconds** for both layers, **2 Scheduler retries** with an SQS Standard DLQ and **1 Lambda retry** with an on-failure destination.

The notification record key is `(day, recipient)`. A conditional write with `attribute_not_exists` helps only one invocation claim a record. If the function stops after claiming it and before sending, a notification can be lost. A stronger design uses `PROCESSING` plus `lease_expires_at`, updates `SENT` after delivery and claims again only after lease expiration. If delivery succeeds but `SENT` is not updated, another invocation may send a duplicate.

AWS Lambda Powertools Idempotency is an option to evaluate, but the implementation must also define how the application handles side effects.

### 3. A sparse GSI by district

Using `status = ACTIVE` as the partition key concentrates traffic in a few values and forces application-side grouping. Instead, `active_district` is a more useful partition key, `user_id` is the sort key and the INCLUDE projection contains only needed attributes. Examples: U001 → CU_MGAR, U002 → KRONG_PAC, U004 → BUON_MA_THUOT. U003 is INACTIVE and therefore has no `active_district`, so it is absent from the sparse index.

The application needs a list of supported districts and must remove `active_district` in the same UpdateItem operation when a subscriber becomes INACTIVE. GSIs provide eventual consistency. For immediate unsubscription, read the base table item before sending. A hot district can be sharded, for example `BUON_MA_THUOT#0..N`.

### 4. Call the Weather API once per district

Query subscribers district by district, fetch weather once and reuse the result to generate messages for every recipient. With **25 subscribers** in **Cư M'gar, Krông Pắc and Buôn Ma Thuột**, calls decrease from **25 to 3**. This reduction comes from grouping and data reuse.

### 5. When should the architecture change?

Distributed Map is useful for large datasets, such as reading files through an ItemReader on S3. This design does not use ItemReader to query DynamoDB directly. SDK integration can perform a Query and place the result into Map, but State payloads are limited to **256 KiB**. For larger batches, an intermediate step can place each district into SQS for parallel Lambda processing. Lambda's **15-minute timeout** is another trigger to reconsider a monolithic function.

### 6. Takeaways

Choose orchestration according to the workflow, implement application-level idempotency, select keys based on access patterns and group recipients by shared data. These decisions add value even for a small batch.

## Diagram

![EventBridge Scheduler, Lambda, DynamoDB sparse GSI and Weather API flow](/images/3-BlogsPosted/serverless-weather-batch-pipeline.png)

## References

1. [AWS Step Functions Pricing](https://aws.amazon.com/step-functions/pricing/)
2. [Amazon EventBridge Pricing](https://aws.amazon.com/eventbridge/pricing/)
3. [Distributed Map ItemReader](https://docs.aws.amazon.com/step-functions/latest/dg/input-output-itemreader.html)
4. [EventBridge Scheduler for Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)
5. [EventBridge Scheduler Schedule Types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
6. [Configuring a Schedule's Dead-Letter Queue](https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html)
7. [DynamoDB design paper, USENIX ATC 2022](https://www.usenix.org/conference/atc22/presentation/elhemali)
8. [DynamoDB GSI Write Throttling and Back Pressure](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html)
