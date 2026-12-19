---
title : "Triển khai Application Stack (HTTP API, Lambda, S3, CloudFront)"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---

#### Mục tiêu

Triển khai stack `agripulse-int-application` gồm HTTP API, Lambda `BackendApiFunction` (chế độ `dynamo` đọc bảng của TV2), S3 bucket riêng tư và CloudFront Distribution kèm Origin Access Control (OAC), rồi lưu các Outputs phục vụ bước build frontend.

{{% notice note %}}
**Nạp lại biến nếu bạn vừa mở cửa sổ PowerShell mới:**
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

#### 1. Kiểm tra template và đóng gói với AWS SAM

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api\infrastructure
sam validate --lint --region ap-southeast-1
sam build
```

**Kết quả mong đợi:** `sam validate --lint` hợp lệ và `sam build` hoàn tất `Build Succeeded`.

#### 2. Triển khai Stack INT (`agripulse-int-application`)

Truyền `RepositoryMode=dynamo` cùng tên bảng `$ConfigTable` và `$InsightsTable` từ TV2:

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
Quá trình tạo mới **Amazon CloudFront Distribution** thường mất từ **3 đến 5 phút** để chuyển sang trạng thái `CREATE_COMPLETE`.
{{% /notice %}}

**Kết quả mong đợi:** SAM hoàn tất triển khai stack `agripulse-int-application`. Mở [CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-application` → tab **Resources** để xác nhận đủ 9 tài nguyên (`BackendApiFunction`, `CloudFrontOriginAccessControl`, `FrontendBucket`, `FrontendBucketPolicy`, `HttpApi`, `WebDistribution`, ...).

![TV3 Stack Resources](/images/5-Workshop/5.5-Web-API/tv3-sam-deploy.png)

{{% notice warning %}}
**Khắc phục sự cố:** Nếu `BackendApiFunction` trả về HTTP `503` khi gọi sau này, kiểm tra biến `$ConfigTable` và `$InsightsTable` truyền lúc deploy phải khớp chính xác tên bảng `agripulse-int-tv2-Configuration` và `agripulse-int-tv2-RegionalInsights`, đồng thời phải đặt `RepositoryMode=dynamo` (không để mặc định `fixture`).
{{% /notice %}}

#### 3. Lấy Outputs và lưu biến cho bước Frontend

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

**Kết quả mong đợi:** Bảng Outputs hiển thị đủ 4 giá trị `ApiUrl`, `BucketName`, `WebUrl`, `DistributionId`.

![TV3 Stack Outputs](/images/5-Workshop/5.5-Web-API/tv3-stack-outputs.png)
