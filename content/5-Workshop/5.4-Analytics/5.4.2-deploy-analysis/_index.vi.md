---
title : "Triển khai nền tảng SQS (TV4 base) và AnalysisEngine (TV2 INT)"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.4.2 </b> "
---

#### Mục tiêu

Tạo trước hàng đợi SQS và bảng `Notifications` của TV4 (`Phase=base`) để lấy `QueueUrl` và `QueueArn`, sau đó triển khai stack `agripulse-int-analytics` kết nối với `SourceData` của TV1 và xác nhận 2 DynamoDB Stream Triggers đang hoạt động.

{{% notice note %}}
**Nạp lại biến nếu bạn vừa mở cửa sổ PowerShell mới:**
```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$SourceTableArn  = Get-StackOutput agripulse-int-data SourceTableArn
$SourceStreamArn = Get-StackOutput agripulse-int-data SourceStreamArn
```
{{% /notice %}}

#### 1. Triển khai Stack nền tảng của TV4 (`Phase=base`)

Vì `agripulse-int-analytics` yêu cầu `ExternalQueueUrl` và `ExternalQueueArn` ngay khi khởi tạo, hãy triển khai `agripulse-int-notification` với `Phase=base` trước (chỉ tạo bảng `Notifications`, `NotificationQueue` và `NotificationDLQ`):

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
  --parameter-overrides Environment=int Phase=base
```

Đọc và lưu Outputs của `agripulse-int-notification`:

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-notification `
  --region ap-southeast-1 `
  --profile agripulse `
  --query "Stacks[0].Outputs" `
  --output table

$QueueUrl = Get-StackOutput agripulse-int-notification QueueUrl
$QueueArn = Get-StackOutput agripulse-int-notification QueueArn
Write-Output "QueueUrl=$QueueUrl"
```

**Kết quả mong đợi:** Bảng Outputs hiển thị `QueueUrl`, `QueueArn`, `DLQUrl`, `DLQArn`, `NotificationsName`, `NotificationsArn` (cột `WorkerName` chỉ xuất hiện sau khi nâng cấp lên `Phase=worker` ở Bước 5.6.2).

![TV4 Base Outputs](/images/5-Workshop/5.4-Analytics/tv4-base-outputs.png)

#### 2. Triển khai TV2 Stack INT (`agripulse-int-analytics`)

1. Di chuyển sang `analytics/`, kiểm tra và đóng gói:

```powershell
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
sam validate --lint --region ap-southeast-1
sam build
```

2. Triển khai với `--config-env int` (cấu hình trong `samconfig.toml`) và truyền 5 biến tích hợp vừa lấy từ TV1 và TV4, giữ `ScheduleState=DISABLED`:

```powershell
sam deploy `
  --config-env int `
  --profile agripulse `
  --parameter-overrides `
    "Environment=int ScheduleState=DISABLED ExternalSourceTableName=$SourceTableName ExternalSourceTableArn=$SourceTableArn ExternalSourceStreamArn=$SourceStreamArn ExternalQueueUrl=$QueueUrl ExternalQueueArn=$QueueArn"
```

{{% notice note %}}
Trong `analytics/samconfig.toml`, cấu hình `[int.deploy.parameters]` đặt `confirm_changeset = true`. Khi SAM CLI dừng lại hỏi `Deploy this changeset? [y/N]:`, gõ **`y`** và nhấn Enter để tiến hành tạo stack.
{{% /notice %}}

**Kết quả mong đợi:** CloudFormation hoàn tất `CREATE_COMPLETE`. Mở [CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → `agripulse-int-analytics` → tab **Resources** để kiểm tra đủ 14 tài nguyên (`AnalysisEngineFunction`, `ConfigurationTable`, `RegionalInsightsTable`, `SourceDataStreamMapping`, `ConfigurationStreamMapping`, `AnalyticsTechnicalDlq`, ...).

![TV2 Stack Resources](/images/5-Workshop/5.4-Analytics/tv2-deploy-int.png)

{{% notice warning %}}
**Khắc phục sự cố:** Nếu `SourceDataStreamMapping` báo lỗi khi deploy, kiểm tra lại biến `$SourceStreamArn` không bị rỗng (`Write-Output $SourceStreamArn`) và đảm bảo bạn đã giữ `CAPABILITY_NAMED_IAM` (tự động đọc từ `samconfig.toml`) vì template tạo IAM Role đặt tên tường minh `agripulse-int-tv2-AnalysisEngineRole`.
{{% /notice %}}

#### 3. Kiểm tra Event Source Mappings trên Lambda `AnalysisEngine`

1. Mở [AWS Lambda Console → Functions](https://ap-southeast-1.console.aws.amazon.com/lambda/home?region=ap-southeast-1#/functions) → chọn **`agripulse-int-tv2-AnalysisEngine`**.
2. Chọn tab **Configuration** → mục **Triggers** ở menu trái.

**Kết quả mong đợi:** Danh sách hiển thị **Triggers (4)** gồm:
+ 2 DynamoDB Stream Triggers (`agripulse-int-source-data` và `agripulse-int-tv2-Configuration`) ở trạng thái **Enabled** (đã gắn `FilterCriteria` bỏ qua `HEALTH` và `SNAPSHOT#`).
+ 2 EventBridge Scheduler Triggers (`agripulse-int-tv2-digest-0630` và `agripulse-int-tv2-tick-15m`) ở trạng thái **DISABLED**.

![Stream Event Mappings](/images/5-Workshop/5.4-Analytics/stream-event-mappings.png)
