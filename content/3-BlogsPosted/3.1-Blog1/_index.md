---
title: "Blog 1"
date: 2026-12-19T16:41:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS Lambda Durable Functions – How do you stop 10,000 workflows with one API request?

## Post Information

- **Author** · Nhat Kha
- **Published** · December 19, 2026, 16:41
- [View the original post on Facebook](https://www.facebook.com/photo/?fbid=1686949159891030&set=gm.2375993919832233&idorvanity=660548818043427)

Imagine building an e-commerce system on AWS. When a customer adds a product to the cart without completing checkout, the system waits 24 hours to send a reminder email, then waits another 48 hours to send a discount code if checkout is still incomplete.

Everything works until a new application version is deployed with a logic error that could send a 50% discount instead of 5%.

You quickly fix the code and deploy version 4. However, 10,000 workflows created from the previous version are still waiting for their next step.

How can those workflows be stopped before they continue?

On December 18, 2026, AWS announced Bulk Stop Executions for AWS Lambda Durable Functions, allowing a background job to stop many executions through one API request.

After reviewing AWS documentation, I found this feature useful for operating serverless applications with long-running workflows.

## 1. What are AWS Lambda Durable Functions? {#section-1}

With AWS Lambda, many developers are familiar with the 15-minute maximum execution time.

In practice, business workflows may need to run for hours, days or even months. Examples include:

- Waiting for an order to be confirmed.
- Waiting for management approval.
- Sending staged customer-care emails.
- Waiting for results from an external system.

Lambda Durable Functions supports workflows lasting up to one year through:

**Checkpointing**

Durable Functions persist completed steps and their results. When a workflow resumes, it can reuse saved progress instead of repeating work.

**Automatic Retry**

Temporary failures can be retried according to configured retry behavior.

**Durable Wait**

A workflow can pause for a configured period without incurring Lambda compute charges while waiting.

For the cart example, a workflow can be described as:

🛒 Customer adds a product → ⏳ Wait 24 hours → 🔍 Check payment status → 📧 Send reminder → ⏳ Wait another 48 hours → 🔍 Check payment status again → 🎁 Send discount code

If payment is completed, the workflow ends early. The source code can describe this full sequence without a custom state store or independent scheduler for every step.

## 2. What happens when thousands of workflows fail together? {#section-2}

Assume the system has 10,000 executions created from Lambda version 3, a version containing a discount-calculation defect:

- 2,000 executions are running (`RUNNING`).
- 8,000 executions are paused (`PAUSED`).

After identifying the issue, you deploy version 4 to fix it.

One important point is easy to overlook: deploying a new version does not replace the logic of durable executions already running from an older version.

Those 10,000 workflows may continue with the old behavior and send incorrect discount codes.

Before Bulk Stop Executions, stopping all affected workflows required a script that would:

- List executions through `ListDurableExecutionsByFunction`.
- Filter by function version and status.
- Process pagination.
- Call `StopDurableExecution` for every execution.
- Handle throttling, retries and result verification.

For 10,000 executions, this could require 10,000 stop API requests in addition to list requests and error handling.

That is a significant operation to perform during an incident.

## 3. How does Bulk Stop Executions solve the problem? {#section-3}

AWS introduced a new API named:

👉 `StopDurableExecutionsByFunction`

One API request creates a background job that finds and stops executions matching the supplied criteria.

The feature supports three main filters:

- **Qualifier** – Lambda version or alias.
- **ExecutionStatuses** – `RUNNING` or `PAUSED`.
- **StartedBefore** – execution start time; defaults to the request time.

For this example, only executions belonging to version 3 in `RUNNING` or `PAUSED` state need to stop:

🔴 Version 3 – stop affected executions.

🟢 Version 4 – continue operating normally.

The diagram below compares the old and new approaches.

![Comparison of 10,000 individual stop requests with one Bulk Stop job request for version 3](/images/3-BlogsPosted/lambda-durable-bulk-stop.png)

Previously, the application had to issue 10,000 individual stop requests. With Bulk Stop Executions, one request starts a background batch job, and Lambda processes matching executions. The number 10,000 is only the example scale; one API call starts the job, and a separate API is used to check job progress.

This feature is valuable because it limits incident impact and reduces custom operational code.

## 4. How do you avoid stopping the wrong executions? {#section-4}

Suppose you intend to stop version 3 executions but omit the version qualifier. Executions from version 4 may also be affected.

AWS provides Dry Run to estimate the affected execution count before stopping anything.

Example with AWS CLI:

```bash
aws lambda stop-durable-executions-by-function --function-name CartReminderWorkflow --qualifier 3 --execution-statuses RUNNING PAUSED --dry-run
```

With `--dry-run`, AWS validates and counts matching executions without stopping them.

Use `GetDurableExecutionJob` with the returned Job ID to inspect the result.

The `ApproximateExecutionsToStopCount` field shows an estimate of executions that would be stopped.

After confirming the intended scope, remove `--dry-run` to start the real stop operation.

For production systems with thousands or millions of workflows, this check is particularly useful for preventing operational mistakes.

## 5. Does stopping an execution undo everything? {#section-5}

No.

When an execution is stopped, its state becomes `STOPPED` and it cannot resume. Completed actions are not automatically reversed.

In the previous example:

- 3,000 workflows may already have sent incorrect discount codes.
- 7,000 workflows may still be waiting.

Bulk Stop can prevent the remaining workflows from sending incorrect codes if they are stopped in time. The 3,000 emails already sent cannot be recalled automatically.

Additional handling is required, such as:

- Invalidating incorrect discount codes.
- Updating state in DynamoDB.
- Sending corrective emails.

In distributed systems, this is often called a Compensating Transaction: perform another action to compensate for one that already succeeded.

This should be considered during long-running workflow design.

## 6. Limitations to consider {#section-6}

**Bulk Stop does not stop every execution immediately.**

Processing is asynchronous. An execution may finish before the background job reaches it. A stop job can run for up to 12 hours.

**Executions in `PAUSING` are not necessarily eligible.**

The API supports filtering by `RUNNING` and `PAUSED`. Executions that are transitioning states may not be processed in a given run.

**Execution listings are eventually consistent.**

A newly created execution may not appear immediately. AWS recommends checking for remaining executions after the job completes.

**Canceling the background job does not restore stopped executions.**

`CancelDurableExecutionJob` can cancel bulk processing, but executions already changed to `STOPPED` remain stopped.

For business-critical systems, consider adding an AWS AppConfig Feature Flag. Before Lambda calls Amazon SES to send a discount code, the application can verify whether discount delivery is enabled.

When an incident occurs, the operations team can disable the feature while processing affected workflows.

## 7. Takeaways {#section-7}

When learning about serverless systems, I usually focus on auto scaling, cost optimization and reducing server management.

However, when a system can create thousands of workflows that exist for up to one year, controlling active workflows is equally important.

Lambda Durable Functions make long-running workflows easier to build. Bulk Stop Executions gives operations teams a way to act quickly when those workflows behave unexpectedly.

Architects should ask:

“If the system can automatically execute 100,000 tasks, how quickly can we inspect and stop those tasks after discovering an error?”

How does your team handle similar situations in serverless applications? Please share your approach.

## References {#references}

1. [AWS Lambda durable functions now supports stopping executions in bulk](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/)
2. [AWS Lambda – Stopping executions in bulk](https://docs.aws.amazon.com/lambda/latest/dg/durable-execution-jobs-stop.html)
3. [AWS Lambda – StopDurableExecutionsByFunction API](https://docs.aws.amazon.com/lambda/latest/api/API_StopDurableExecutionsByFunction.html)
4. [AWS Lambda Durable Functions](https://aws.amazon.com/lambda/lambda-durable-functions/)

#AWS #AWSVietnam #FirstCloudJourney #FCJ #AWSLambda #Serverless #DurableFunctions #CloudArchitecture #CloudComputing
