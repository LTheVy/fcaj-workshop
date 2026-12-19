---
title: "Blog 1"
date: 2026-11-26T21:38:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Three AWS Serverless Cost Myths That Can Inflate Your Bill

### Publication Details

- **Author** · Khắc Dương
- **Published** · 26 November 2026, 21:38
- **Community** · AWS Study Group VN
- [View the original Facebook post](https://www.facebook.com/photo?fbid=1889135055852603&set=gm.2350424465722512&idorvanity=660548818043427)

## Core content

Serverless charges by usage. Default settings and intuition alone can still lead to a higher bill. The author examines compute, database, and storage costs.

### 1. Less Lambda memory always costs less

128 MB or 256 MB can look cheaper at first. Compute charges depend on allocated memory and billed duration, and Lambda allocates CPU in proportion to memory. Use AWS Lambda Power Tuning to compare latency and cost for the same workload.

The example runs in **1,800 ms at 256 MB** and **350 ms at 1,024 MB**, about **5.1× faster**. The original diagram reports 28% compute savings. Multiplying memory by duration for the two examples gives about **22.2% fewer GB-seconds**. Reconciling the 28% figure requires the underlying measurements and pricing assumptions.

### 2. Keep old records or delete them from a scheduled Lambda

A recurring Scan + Delete consumes read and write capacity and incurs Lambda charges. The example enables DynamoDB Time to Live with an **ExpireAt** Unix epoch timestamp in seconds and a **180-day** retention window. Deletion is asynchronous. Applications should filter expired items when their presence would affect results. A TTL deletion consumes no write throughput in the originating Region. Global Tables replicas can incur replicated write charges.

The post uses **USD 0.25 per GB-month** as an example and reports a **45%** decrease in stored data for the author's dataset. Rates depend on Region and table class.

### 3. Store every attachment in S3 Standard

The proposed S3 Lifecycle keeps attachments in Standard for the first 30 days, moves them to Standard-IA on day 30, moves them to Glacier Instant Retrieval on day 90, and expires them after day 365. The post uses **USD 0.025 per GB-month** for Standard and illustrates roughly **45%** and **80%** lower unit storage costs for the colder tiers.

Account for transition and retrieval charges, minimum billable size, and minimum storage durations. A versioned bucket needs separate rules to expire noncurrent versions. The author reports **52% lower S3 charges** and **38.5% lower total costs** for this example. Actual savings depend on the baseline and access pattern.

## Architecture Diagram

![Three-layer cost optimization diagram covering compute, database, and storage](../../images/3-BlogsPosted/serverless-cost-optimization.png)

## References

1. [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/)
2. [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning)
3. [DynamoDB Time to Live](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
4. [Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
