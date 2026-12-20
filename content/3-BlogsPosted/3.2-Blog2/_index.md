---
title: "Blog 2"
date: 2026-11-26T21:38:00+07:00
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Handling 1,000+ concurrent requests: Load isolation with SQS, DLQ and EventBridge

### Post Information

- **Author** · Khắc Dương
- **Published** · November 26, 2026, 21:38
- **Community** · AWS Study Group VN
- [View the original post on Facebook](https://www.facebook.com/photo?fbid=1889135855852523&set=gm.2350425189055773&idorvanity=660548818043427)

## Main Content

This article uses a flash sale or large-scale incident as an example that can generate **1,000+ requests per second**, explaining how to separate request intake from request processing.

### Q1. Why place SQS between API Gateway and Lambda?

API Gateway sends the request directly to SQS with `SendMessage` and returns **202 Accepted** after successful enqueueing. The **under 50 ms** value is an illustrative Fast ACK target that should be verified with real load testing. The example queue is `FeedbackProcessingQueue`, with a visibility timeout of **30 seconds** and a retention period of **4 days**. The timeout should match Lambda execution time and follow AWS guidance.

### Q2. How does Lambda process messages in batches?

The example event source mapping uses **BatchSize = 10**. A concurrency limit is also needed to protect databases or AI services because batch size determines messages per invocation, not total concurrency. **ReportBatchItemFailures** returns only the IDs of failed messages so successful messages do not need reprocessing. Consumers must still implement idempotency.

### Q3. How should poison messages be handled with DLQ?

A redrive policy uses **maxReceiveCount** to define when a message moves to **FeedbackProcessingDLQ**. After the cause is fixed, operators can redrive valid messages to the source queue and monitor the result. This supports isolation and recovery within the configured retention period. Reliability also depends on enqueue behavior, retention, visibility timeout and duplicate-message handling.

### Q4. How should feedback be stored and alerts published?

The consumer stores a record in the DynamoDB table **CustomerFeedback** with a **180-day TTL** and publishes an event to **CustomerFeedbackBus**. A **CRITICAL_NEG** rule sends notifications through SNS to email and SMS. Telegram requires an intermediary integration, and new targets can be added through additional rules. If every persisted response must have a corresponding event, partial success must be addressed, for example with a transactional outbox.

How would you choose `BatchSize` and `maxReceiveCount` for a real workload?

## Diagram

![API Gateway, SQS, Lambda, DynamoDB, EventBridge and DLQ architecture](/images/3-BlogsPosted/sqs-dlq-eventbridge-decoupling.png)

## References

1. [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
2. [SQS DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues-redrive.html)
3. [Lambda Partial Batch Responses for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html#services-sqs-batchfailurereporting)
4. [Configuring an SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
5. [Amazon EventBridge Event Buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
6. [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
