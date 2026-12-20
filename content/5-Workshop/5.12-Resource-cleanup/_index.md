---
title: "Resource Cleanup"
date: 2026-12-19
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
---

### 5.12.1. Overview

After finishing the workshop, any unused AWS resources should be cleaned up to avoid ongoing charges and unnecessary components.

Because AgriPulse is deployed with AWS SAM and AWS CloudFormation, most resources can be removed by deleting their matching CloudFormation Stacks.

However, the four subsystems depend on each other, so cleanup must follow the right order to prevent errors and avoid disrupting shared resources.

Note: Only delete the INT environment after completing the demo, workshop evaluation, and saving all required evidence. If the Dashboard still needs to stay online for grading, keep INT running and only delete unused DEV resources.

### 5.12.2. Before You Clean Up

Before deleting any resources, make sure you complete these steps:

* Push your source code and config files to GitHub.
* Save screenshots of AWS resources and test results.
* Back up any needed data in DynamoDB and Amazon S3.
* Save your cost estimate and actual billing records.
* Check for shared resources used across environments.
* Confirm the AWS Account, Region, and Stacks to delete.

#### Check AWS Account

Run with the AWS CLI:

```powershell
aws sts get-caller-identity
```

Check your configured Region:

```powershell
aws configure get region
```

AgriPulse INT resources are deployed in Asia Pacific (Singapore) - ap-southeast-1.

#### List CloudFormation Stacks

```powershell
aws cloudformation describe-stacks --region ap-southeast-1 --query "Stacks[*].[StackName,StackStatus]" --output table
```

Verify the exact stacks belonging to the four AgriPulse subsystems before deleting anything.

![Active CloudFormation Stacks before cleanup](/images/5-Workshop/5.8-Cleanup/cloudformation-stacks-deleted.png "Active CloudFormation Stacks before cleanup (Figure 5.62)")

### 5.12.3. Cleanup Order

The recommended order deletes data-consuming subsystems first, followed by data-producing and storage subsystems.

<!-- TODO: Add the recommended AgriPulse resource cleanup order diagram (Figure 5.63) here -->

| Order | Subsystem | Purpose |
| --- | --- | --- |
| 1 | EventBridge Scheduler | Stop triggering new jobs |
| 2 | TV4 - Notification | Stop processing and sending notifications |
| 3 | TV3 - Web & API | Stop serving the web UI and API |
| 4 | TV2 - Analytics | Stop analyzing data and writing insights |
| 5 | TV1 - Data Collection | Remove data collection and storage resources |
| 6 | Remaining resources | Check and handle any retained resources |

Double-check this order against actual cross-stack references in your CloudFormation Stacks.

### 5.12.4. Clean Up Resources

#### Step 1. Disable Scheduled Tasks

1. Open the AWS Management Console.
2. Go to Amazon EventBridge.
3. Select Scheduler -> Schedules.
4. Find the schedules for the environment you want to clean up.
5. Set each schedule's state to Disabled.

After disabling the schedules, check running Lambda functions and SQS queues to make sure no active business tasks are still in progress.

Do not purge queues or Dead-letter Queues before saving any records needed for evidence.

#### Step 2. Check Cross-Stack Dependencies

List CloudFormation Exports:

```powershell
aws cloudformation list-exports --region ap-southeast-1
```

Check which stacks import a specific Export:

```powershell
aws cloudformation list-imports --export-name YOUR_EXPORT_NAME --region ap-southeast-1
```

Replace YOUR_EXPORT_NAME with the actual Export name.

CloudFormation will not delete an Export while another stack still imports it via Fn::ImportValue. Remove those dependencies before deleting the exporting stack.

#### Step 3. Delete AWS SAM Stacks

You can use the AWS SAM CLI to delete each subsystem:

```powershell
sam delete --stack-name YOUR_STACK_NAME --region ap-southeast-1
```

Replace YOUR_STACK_NAME with the actual stack name.

Delete the stacks in this order:

1. Notification Stack.
2. Web & API Stack.
3. Analytics Stack.
4. Data Collection Stack.

After each deletion, verify that the stack is removed before moving to the next one.

The sam delete command removes the CloudFormation Stack and related deployment artifacts. Review confirmation prompts carefully so you do not remove shared resources by mistake.

#### Delete via the AWS Management Console

If you are not using the SAM CLI:

1. Open AWS CloudFormation.
2. Select the ap-southeast-1 Region.
3. Choose the stack to delete.
4. Review the Resources and Outputs tabs.
5. Click Delete.
6. Confirm and wait for deletion to finish.

Resources configured with a retention policy such as DeletionPolicy: Retain may still remain after the stack is deleted.

![Emptying S3 frontend bucket before stack deletion](/images/5-Workshop/5.8-Cleanup/empty-s3-frontend.png "Emptying S3 frontend bucket before stack deletion (Figure 5.64)")

### 5.12.5. Check for Remaining Resources

After deleting the stacks, check for resources that were retained or created outside CloudFormation.

| Service | Items to Check |
| --- | --- |
| AWS Lambda | Functions and Event Source Mappings |
| Amazon DynamoDB | Tables, items, and backups |
| Amazon S3 | Buckets, objects, and object versions |
| Amazon CloudFront | Distributions |
| Amazon API Gateway | HTTP APIs |
| Amazon EventBridge | Schedules and Rules |
| Amazon SQS | Queues and Dead-letter Queues |
| Amazon SES | Project-specific Identities and Configuration Sets, if any |
| Amazon SNS | Topics and Subscriptions |
| Amazon CloudWatch | Log Groups, Alarms, and Dashboards |
| AWS IAM | Project-specific Roles and Policies |

#### Handling Special Cases

Amazon S3: Non-empty buckets may fail to delete automatically. Back up any needed files and check object versions if Versioning is enabled.

Amazon CloudFront: If a Distribution is not deleted by CloudFormation, disable it first and wait for the update to finish before deleting it.

Amazon DynamoDB: Check for tables kept due to retention policies or deletion protection. Only delete tables after confirming no subsystem uses them and backups are saved.

Amazon CloudWatch: Check Log Groups created automatically during Lambda runs, as they can keep using log storage after the Lambda function is removed.

Shared resources: Do not delete SES Identities, IAM Roles, S3 Buckets, AWS Budgets, or other resources that still serve active applications or environments.

### 5.12.6. Verify Cleanup Results

Re-check CloudFormation Stacks:

```powershell
aws cloudformation describe-stacks --region ap-southeast-1 --query "Stacks[*].[StackName,StackStatus]" --output table
```

Check AWS Lambda:

```powershell
aws lambda list-functions --region ap-southeast-1 --query "Functions[*].FunctionName" --output table
```

Check Amazon DynamoDB:

```powershell
aws dynamodb list-tables --region ap-southeast-1
```

Check Amazon SQS:

```powershell
aws sqs list-queues --region ap-southeast-1
```

Check Amazon CloudFront:

```powershell
aws cloudfront list-distributions --query "DistributionList.Items[*].[Id,DomainName,Enabled]" --output table
```

Compare these outputs with your pre-cleanup resource list. Resources belonging to other projects or intentionally kept are not cleanup errors.

#### Resource Cleanup Checklist

* [ ] Saved source code and workshop evidence
* [ ] Backed up required data
* [ ] Confirmed the target AWS Account and environment
* [ ] Disabled unused schedules
* [ ] Deleted the Notification Stack
* [ ] Deleted the Web & API Stack
* [ ] Deleted the Analytics Stack
* [ ] Deleted the Data Collection Stack
* [ ] Checked for any retained resources
* [ ] Checked spending in AWS Billing

### 5.12.7. Monitor Costs After Cleanup

After completing cleanup:

1. Open AWS Billing and Cost Management.
2. Open Cost Explorer.
3. Review costs by service.
4. Monitor daily charges over the next few days.
5. Investigate if new usage still appears for resources that should have been removed.

Billing data can have a reporting delay, so do not assume all charges have stopped immediately after deleting the stacks.

<!-- TODO: Add a screenshot of post-cleanup resource and cost verification (Figure 5.65) here -->
