---
title: "Blog 2"
date: 2026-11-26T21:38:00+07:00
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Handling 1,000+ Requests per Second: A Q&A on Decoupling with SQS, DLQ, and EventBridge

### Publication Details

- **Author** · Khắc Dương
- **Published** · 26 November 2026, 21:38
- **Community** · AWS Study Group VN
- [View the original Facebook post](https://www.facebook.com/photo?fbid=1889135855852523&set=gm.2350425189055773&idorvanity=660548818043427)

## Core content

The post uses a flash sale or a widespread incident producing a burst of **1,000+ requests per second** to explain how to decouple request intake from processing.

### Q1. Why enqueue to SQS instead of invoking the processing Lambda directly?

API Gateway integrates with SQS SendMessage and returns **202 Accepted** only after enqueue succeeds. The **under-50-ms** Fast ACK is an illustrative target to validate under load. The example uses **FeedbackProcessingQueue**, a **30-second** visibility timeout, and **four-day** retention. In deployment, align visibility timeout with function duration and AWS guidance.

### Q2. How does batch processing protect downstream services?

The example configures an event source mapping with **BatchSize = 10**. Set an appropriate concurrency limit for the database or AI service. Batch size controls messages per invocation. **ReportBatchItemFailures** returns failed message IDs so those messages can be retried separately. The consumer still needs idempotency.

### Q3. How does a DLQ isolate poison messages?

The redrive policy sets **maxReceiveCount** to determine when individual messages move to **FeedbackProcessingDLQ**. Once the cause is fixed, operators can redrive retained messages to the source queue and track the result. This provides isolation and recovery within the retention period. Reliability also depends on successful enqueue, queue configuration, and duplicate handling.

### Q4. How are feedback and alerts delivered?

The consumer stores feedback in the DynamoDB **CustomerFeedback** table with a **180-day** TTL and publishes to **CustomerFeedbackBus**. The **CRITICAL_NEG** EventBridge rule routes alerts through SNS to email and SMS. Telegram requires an intermediary integration. Additional consumers can be added via rules. If every saved record must produce a matching event, account for partial failure between the database write and event publication, for example with a transactional outbox.

What BatchSize and maxReceiveCount have worked well for your workload?

## Architecture Diagram

![API Gateway, SQS, Lambda, DynamoDB, EventBridge, and DLQ architecture](../../images/3-BlogsPosted/sqs-dlq-eventbridge-decoupling.png)

## References

1. [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
2. [SQS DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues-redrive.html)
3. [Lambda Partial Batch Responses for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html#services-sqs-batchfailurereporting)
4. [Configuring an SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
5. [Amazon EventBridge Event Buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
6. [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
