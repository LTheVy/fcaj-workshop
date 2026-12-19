---
title : "Nâng cấp stack lên Phase=worker ở chế độ dry-run"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.6.2 </b> "
---

#### Mục tiêu

Nâng cấp stack `agripulse-int-notification` (đã tạo ở Bước 5.4.2) từ `Phase=base` lên `Phase=worker` ở chế độ an toàn `SendMode=dry-run` để gắn `NotificationWorker` đọc bảng của TV1 và TV2, sau đó kiểm tra log `notification_dry_run` trên CloudWatch.

{{% notice note %}}
**Nạp lại biến nếu bạn vừa mở cửa sổ PowerShell mới:**
```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$InsightsTable   = Get-StackOutput agripulse-int-analytics RegionalInsightsTableName
```
{{% /notice %}}

#### 1. Cập nhật stack `agripulse-int-notification` sang `Phase=worker`

Chạy `sam validate`, `sam build` và `sam deploy` với `Phase=worker`, `SendMode=dry-run` và giữ `EnablePolling=false` để không tiêu thụ nhầm các message đang chờ trong `NotificationQueue` khi mới gắn worker:

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
sam validate --lint --region ap-southeast-1
sam build
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile agripulse `
  --stack-name agripulse-int-notification `
  --parameter-overrides `
    Environment=int `
    Phase=worker `
    UseFixtures=false `
    EnablePolling=false `
    SendMode=dry-run `
    SourceTableName=$SourceTableName `
    InsightsName=$InsightsTable
```

**Kết quả mong đợi:** Stack `agripulse-int-notification` chuyển sang `UPDATE_COMPLETE`. Mở [CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-notification` → tab **Parameters** để xác nhận đủ 11 tham số (`Phase=worker`, `SendMode=dry-run`, `EnablePolling=false`, `SourceTableName=agripulse-int-source-data`, `InsightsName=agripulse-int-tv2-RegionalInsights`).

![TV4 Worker Parameters](/images/5-Workshop/5.6-Notification/tv4-worker-deploy.png)

{{% notice warning %}}
**Lưu ý về CloudFormation Rules:** Template TV4 chặn các tổ hợp sai ngay ở tầng CloudFormation: `SendMode=test` chỉ dùng trên `dev` với `UseFixtures=true`, còn `int` chỉ chấp nhận `SendMode=dry-run` hoặc `SendMode=live` (khi đã điền `SesFrom` và `SesIdentity`).
{{% /notice %}}

#### 2. Kiểm tra log `notification_dry_run` trên CloudWatch

Ở chế độ `dry-run`, `NotificationWorker` đọc dữ liệu thực từ `SourceData`, `RegionalInsights` và `Notifications`, kiểm tra mọi điều kiện nghiệp vụ nhưng **không ghi bản ghi `DELIVERY#` và không gọi SES**, thay vào đó ghi log `notification_dry_run`.

Mở [CloudWatch Console → Log groups](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logsV2:log-groups) → `/aws/lambda/agripulse-int-notification-worker` → lọc `notification_dry_run`.
**Kết quả mong đợi:** Hiển thị các dòng log `notification_dry_run kind=PRICE_CHANGE` (hoặc `DIGEST` / `CORRECTION`) khi worker được kích hoạt thử nghiệm.

![Dry-Run CloudWatch Logs](/images/5-Workshop/5.6-Notification/dry-run-cloudwatch-logs.png)
