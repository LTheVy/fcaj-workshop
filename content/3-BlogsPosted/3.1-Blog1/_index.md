---
title: "Blog 1"
date: 2026-12-19T16:41:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS Lambda Durable Functions – How can one API request start stopping 10,000 workflows?

## Publication Details

- **Author** · Nhất Kha
- **Published** · 19 December 2026, 16:41
- [View the original Facebook post](https://www.facebook.com/photo/?fbid=1686949159891030&set=gm.2375993919832233&idorvanity=660548818043427)

Imagine a shopping-cart workflow that waits 24 hours before sending a reminder and 48 more hours before offering a discount. A release accidentally sends a 50% discount instead of 5%. A fix is deployed, but 10,000 workflows from the previous version are still active. How can the team stop them before more customers receive the wrong offer?

On December 18, 2026, AWS announced Bulk Stop Executions for Lambda durable functions. One API call starts an asynchronous job that stops executions matching the requested filters.

## 1. What are Lambda durable functions? {#section-1}

A single Lambda invocation can run for up to 15 minutes. A durable workflow can span up to one year by saving completed work at checkpoints, retrying failed steps when configured, and waiting between steps without Lambda compute charges during the wait. This is useful for approvals, customer reminders, and external callbacks.

Add an item to the cart → Wait 24 hours → Check payment status → Send a reminder → Wait another 48 hours → Check payment status again → Send a discount code

The workflow exits early if either payment check finds that the order has been paid.

## 2. What happens when thousands of workflows are affected? {#section-2}

Suppose version 3 started the 10,000 executions, with 2,000 running and 8,000 paused. Deploying version 4 fixes new executions using that version, while existing version 3 executions can still continue.

Stopping them individually involves listing and filtering executions, handling pagination, and calling StopDurableExecution once per execution. The operator also needs to handle throttling and verify results. The example requires 10,000 individual stop requests plus any list and retry requests.

## 3. How does Bulk Stop help? {#section-3}

StopDurableExecutionsByFunction starts a background job and returns its ID. Qualifier selects a function version, ExecutionStatuses selects RUNNING and/or PAUSED, and StartedBefore sets the start-time cutoff. The cutoff defaults to the time Lambda receives the request.

Filtering for version 3 keeps version 4 outside the scope. In the diagram, one request starts the bulk job for the 10,000-workflow example. Progress checks use a separate API.

![Diagram comparing 10,000 individual stops with one request to start a bulk stop job scoped to version 3](../../images/3-BlogsPosted/lambda-durable-bulk-stop.png)

## 4. How do you check the scope first? {#section-4}

Use a dry run before stopping executions. The example previews only version 3 executions with RUNNING or PAUSED status.

```bash
aws lambda stop-durable-executions-by-function --function-name CartReminderWorkflow --qualifier 3 --execution-statuses RUNNING PAUSED --dry-run
```

Use the returned job ID with GetDurableExecutionJob and review ApproximateExecutionsToStopCount. Confirm the selected version and count before submitting the stop request without the dry-run flag.

## 5. What happens to work that already completed? {#section-5}

A stopped execution enters STOPPED and cannot resume. Completed actions remain in effect. If 3,000 discount emails already went out, stopping the other 7,000 in time limits the impact. The team can then revoke invalid codes, update DynamoDB records, or send a correction. These are examples of compensating actions.

## 6. Limits to keep in mind {#section-6}

- A stop job runs asynchronously for up to 12 hours. An execution can finish before the job reaches it.
- Executions in PAUSING are outside the supported statuses. Eventual consistency can also cause a recently started execution to be missed, so check for remaining executions after the job ends.
- CancelDurableExecutionJob cancels the bulk job. Executions already stopped remain stopped.

For a critical workflow, an AWS AppConfig feature flag can gate coupon delivery before the function calls Amazon SES. Operators can disable sending while they address the affected executions.

## 7. Takeaway {#section-7}

When a serverless architecture can start thousands of long-lived workflows, operational control deserves as much attention as scaling. If the system can start 100,000 tasks automatically, how quickly can the team isolate and stop the affected tasks after it detects a problem?

## References {#references}

1. [AWS Lambda durable functions now supports stopping executions in bulk (18/12/2026)](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/)
2. [AWS Lambda – Stopping executions in bulk](https://docs.aws.amazon.com/lambda/latest/dg/durable-execution-jobs-stop.html)
3. [AWS Lambda – StopDurableExecutionsByFunction API](https://docs.aws.amazon.com/lambda/latest/api/API_StopDurableExecutionsByFunction.html)
4. [AWS Lambda Durable Functions](https://aws.amazon.com/lambda/lambda-durable-functions/)
