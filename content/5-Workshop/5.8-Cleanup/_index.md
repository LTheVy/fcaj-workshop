---
title : "Clean up"
date : 2024-01-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

#### Workshop Summary

Congratulations on completing the **AgriPulse** serverless workshop on AWS!
Throughout this workshop, you built and integrated a complete event-driven serverless platform across 4 team modules:

+ **TV1 (`DataCollector`):** Automated scheduled ingestion of Open-Meteo weather and Robusta coffee prices into DynamoDB `SourceData` with write protection and CloudWatch heartbeat alarms.
+ **TV2 (`AnalysisEngine`):** Reacted to DynamoDB Streams and scheduled ticks to compute agricultural analytics behind a `Reliability Gate` and dispatch alerts via a Transactional Outbox.
+ **TV3 (`BackendApi` & React SPA):** Served public briefing endpoints through API Gateway HTTP API + Lambda and hosted a React SPA securely in private S3 behind CloudFront OAC.
+ **TV4 (`NotificationWorker`):** Processed SQS alerts with idempotent DynamoDB delivery tracking, SES email dispatch, DLQ redrive drills, SNS alerts, and AWS Budgets.

#### Safe Resource Deletion Order

To respect cross-stack dependencies and avoid lingering charges, delete resources in reverse deployment order (**disable schedules & polling → TV3 → TV4 → TV2 → TV1**).

{{% notice note %}}
**Reload variables if you opened a new PowerShell window:**
```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
$BucketName      = Get-StackOutput agripulse-int-application BucketName
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$SourceTableArn  = Get-StackOutput agripulse-int-data SourceTableArn
$SourceStreamArn = Get-StackOutput agripulse-int-data SourceStreamArn
$QueueUrl        = Get-StackOutput agripulse-int-notification QueueUrl
$QueueArn        = Get-StackOutput agripulse-int-notification QueueArn
$InsightsTable   = Get-StackOutput agripulse-int-analytics RegionalInsightsTableName
```
{{% /notice %}}

#### 1. Disable Schedules and SQS Polling

```powershell
# Disable TV1 schedules
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
sam deploy --stack-name agripulse-int-data --region ap-southeast-1 --profile agripulse --resolve-s3 --capabilities CAPABILITY_IAM --parameter-overrides Environment=int PriceCollectionEnabled=false EnableWeatherSchedules=false EnablePriceSchedule=false

# Disable TV2 schedules (type y to confirm changeset)
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
sam deploy --config-env int --profile agripulse --parameter-overrides "Environment=int ScheduleState=DISABLED ExternalSourceTableName=$SourceTableName ExternalSourceTableArn=$SourceTableArn ExternalSourceStreamArn=$SourceStreamArn ExternalQueueUrl=$QueueUrl ExternalQueueArn=$QueueArn"

# Disable TV4 SQS polling
cd D:\AWS\AgriPulse-team\tv4-notification\notification
sam deploy --resolve-s3 --capabilities CAPABILITY_IAM --region ap-southeast-1 --profile agripulse --stack-name agripulse-int-notification --parameter-overrides Environment=int Phase=worker UseFixtures=false EnablePolling=false SendMode=dry-run SourceTableName=$SourceTableName InsightsName=$InsightsTable
```

#### 2. Empty the Frontend S3 Bucket and Delete TV3 (`agripulse-int-application`)

CloudFormation cannot delete a non-empty S3 bucket. Empty `$BucketName` via CLI (or in [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/buckets?region=ap-southeast-1), filter `agripulse`, select the frontend bucket → **Empty** → type `permanently delete`), then delete TV3:

```powershell
aws s3 rm "s3://$BucketName" --recursive --region ap-southeast-1 --profile agripulse
sam delete --stack-name agripulse-int-application --region ap-southeast-1 --profile agripulse
```

**Expected result:** `aws s3 rm` clears all objects in the frontend bucket, and `sam delete` removes `agripulse-int-application` (including its CloudFront distribution).

![S3 Buckets List for Cleanup](/images/5-Workshop/5.8-Cleanup/empty-s3-frontend.png)

#### 3. Delete TV4 → TV2 → TV1 in Order

```powershell
# Delete TV4 (INT and DEV if created)
sam delete --stack-name agripulse-int-notification --region ap-southeast-1 --profile agripulse
sam delete --stack-name agripulse-dev-tv4 --region ap-southeast-1 --profile agripulse

# Delete TV2 (only after TV3 and TV4 are gone)
sam delete --stack-name agripulse-int-analytics --region ap-southeast-1 --profile agripulse

# Delete TV1
sam delete --stack-name agripulse-int-data --region ap-southeast-1 --profile agripulse
```

#### 4. Verify in CloudFormation Console and Remove Out-of-Band Resources

1. Open [AWS CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) and filter by `agripulse`.
**Expected result:** Before deletion, active `agripulse-*` stacks appear as shown below; after running all `sam delete` commands in Steps 2–3 and refreshing, zero active `agripulse-*` stacks remain.

![CloudFormation AgriPulse Stacks](/images/5-Workshop/5.8-Cleanup/cloudformation-stacks-deleted.png)

2. Inspect out-of-band resources in the Console:
   + **Amazon SES:** Remove verified email identities if no longer needed.
   + **CloudWatch Log Groups:** Delete leftover log groups if retention is not required.
   + **Amazon S3:** Only delete `aws-sam-cli-managed-default-*` if no other SAM projects share the account.
   + **AWS Budgets:** Remove any temporary lab budget if created.
