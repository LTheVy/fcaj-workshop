---
title : "Deploy the Application Stack (HTTP API, Lambda, S3, CloudFront)"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---

#### Objective

Deploy `agripulse-int-application` (HTTP API, `BackendApiFunction` in `dynamo` mode reading TV2's tables, private S3 bucket, and CloudFront with OAC), and capture its stack outputs for the frontend build.

{{% notice note %}}
**Reload variables if you opened a new PowerShell window:**
```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
$ConfigTable   = Get-StackOutput agripulse-int-analytics ConfigurationTableName
$InsightsTable = Get-StackOutput agripulse-int-analytics RegionalInsightsTableName
```
{{% /notice %}}

#### 1. Validate and Build the SAM Template

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api\infrastructure
sam validate --lint --region ap-southeast-1
sam build
```

**Expected result:** `sam validate --lint` passes and `sam build` reports `Build Succeeded`.

#### 2. Deploy the INT Stack (`agripulse-int-application`)

Set `RepositoryMode=dynamo` and pass `$ConfigTable` and `$InsightsTable` from TV2:

```powershell
sam deploy `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --profile agripulse `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=int `
    RepositoryMode=dynamo `
    ConfigurationTableName=$ConfigTable `
    InsightsTableName=$InsightsTable
```

{{% notice note %}}
Creating a new **Amazon CloudFront Distribution** typically takes **3 to 5 minutes** before CloudFormation completes.
{{% /notice %}}

**Expected result:** `agripulse-int-application` reaches `CREATE_COMPLETE`. Open the [CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-application` → **Resources** tab to confirm 9 resources (`BackendApiFunction`, `CloudFrontOriginAccessControl`, `FrontendBucket`, `FrontendBucketPolicy`, `HttpApi`, `WebDistribution`, etc.).

![TV3 Stack Resources](/images/5-Workshop/5.5-Web-API/tv3-sam-deploy.png)

{{% notice warning %}}
**Troubleshooting:** If `BackendApiFunction` later returns HTTP `503`, confirm `$ConfigTable` and `$InsightsTable` match `agripulse-int-tv2-Configuration` and `agripulse-int-tv2-RegionalInsights` and that `RepositoryMode=dynamo` was set (not the default `fixture`).
{{% /notice %}}

#### 3. Read Outputs into Variables

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --profile agripulse `
  --query "Stacks[0].Outputs" `
  --output table

$ApiUrl         = Get-StackOutput agripulse-int-application ApiUrl
$WebUrl         = Get-StackOutput agripulse-int-application WebUrl
$BucketName     = Get-StackOutput agripulse-int-application BucketName
$DistributionId = Get-StackOutput agripulse-int-application DistributionId

Write-Output "ApiUrl=$ApiUrl"
Write-Output "WebUrl=$WebUrl"
Write-Output "BucketName=$BucketName"
Write-Output "DistributionId=$DistributionId"
```

**Expected result:** Outputs show `ApiUrl`, `BucketName`, `WebUrl`, and `DistributionId`.

![TV3 Stack Outputs](/images/5-Workshop/5.5-Web-API/tv3-stack-outputs.png)
