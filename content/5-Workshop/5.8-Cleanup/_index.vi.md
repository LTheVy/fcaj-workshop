---
title : "Dọn dẹp tài nguyên"
date : 2024-01-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

#### Tổng kết bài thực hành

Xin chúc mừng bạn đã hoàn thành xong workshop xây dựng hệ thống **AgriPulse** trên AWS!
Trong workshop này, bạn đã cùng 4 phân hệ thực hành trọn vẹn một kiến trúc serverless hướng sự kiện (Event-Driven Serverless):

+ **TV1 (`DataCollector`):** Tự động thu thập dữ liệu thời tiết và giá cà phê theo lịch EventBridge Scheduler, chuẩn hóa và bảo vệ dữ liệu trên DynamoDB `SourceData` kèm Heartbeat Alarm.
+ **TV2 (`AnalysisEngine`):** Xử lý bất đồng bộ qua DynamoDB Streams, tính toán các chỉ số nông nghiệp kèm `Reliability Gate` và đẩy sự kiện qua Transactional Outbox.
+ **TV3 (`BackendApi` & React SPA):** Cung cấp API đọc hiệu năng cao qua API Gateway HTTP API + Lambda và phân phối giao diện web tĩnh an toàn qua S3 Private + CloudFront OAC.
+ **TV4 (`NotificationWorker`):** Xử lý thông báo qua SQS + DLQ, chống gửi trùng trên DynamoDB, gửi email qua Amazon SES và thiết lập cảnh báo SNS / AWS Budgets.

#### Thứ tự dọn dẹp tài nguyên an toàn

Để tránh lỗi phụ thuộc giữa các stack khi xóa và đảm bảo không phát sinh chi phí ngoài ý muốn, thực hiện đúng thứ tự ngược lại quá trình triển khai (**tắt lịch & polling → TV3 → TV4 → TV2 → TV1**).

{{% notice note %}}
**Nạp lại biến nếu bạn vừa mở cửa sổ PowerShell mới:**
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

#### 1. Tắt các lịch thu thập/phân tích và SQS polling

```powershell
# Tắt lịch TV1
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
sam deploy --stack-name agripulse-int-data --region ap-southeast-1 --profile agripulse --resolve-s3 --capabilities CAPABILITY_IAM --parameter-overrides Environment=int PriceCollectionEnabled=false EnableWeatherSchedules=false EnablePriceSchedule=false

# Tắt lịch TV2 (gõ y khi xác nhận changeset)
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
sam deploy --config-env int --profile agripulse --parameter-overrides "Environment=int ScheduleState=DISABLED ExternalSourceTableName=$SourceTableName ExternalSourceTableArn=$SourceTableArn ExternalSourceStreamArn=$SourceStreamArn ExternalQueueUrl=$QueueUrl ExternalQueueArn=$QueueArn"

# Tắt SQS polling TV4
cd D:\AWS\AgriPulse-team\tv4-notification\notification
sam deploy --resolve-s3 --capabilities CAPABILITY_IAM --region ap-southeast-1 --profile agripulse --stack-name agripulse-int-notification --parameter-overrides Environment=int Phase=worker UseFixtures=false EnablePolling=false SendMode=dry-run SourceTableName=$SourceTableName InsightsName=$InsightsTable
```

#### 2. Làm trống S3 Bucket Frontend và xóa Stack TV3 (`agripulse-int-application`)

CloudFormation không thể xóa S3 bucket khi bên trong còn tệp tin. Hãy làm trống `$BucketName` bằng CLI (hoặc mở [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/buckets?region=ap-southeast-1) lọc `agripulse`, chọn bucket frontend → **Empty** → gõ `permanently delete`), sau đó xóa stack TV3:

```powershell
aws s3 rm "s3://$BucketName" --recursive --region ap-southeast-1 --profile agripulse
sam delete --stack-name agripulse-int-application --region ap-southeast-1 --profile agripulse
```

**Kết quả mong đợi:** Lệnh `aws s3 rm` xóa toàn bộ object trong bucket frontend, sau đó `sam delete` gỡ sạch `agripulse-int-application` (bao gồm CloudFront Distribution).

![S3 Buckets List for Cleanup](/images/5-Workshop/5.8-Cleanup/empty-s3-frontend.png)

#### 3. Xóa lần lượt TV4 → TV2 → TV1

```powershell
# Xóa TV4 (INT và DEV nếu có)
sam delete --stack-name agripulse-int-notification --region ap-southeast-1 --profile agripulse
sam delete --stack-name agripulse-dev-tv4 --region ap-southeast-1 --profile agripulse

# Xóa TV2 (chỉ chạy sau khi TV3 và TV4 đã gỡ xong)
sam delete --stack-name agripulse-int-analytics --region ap-southeast-1 --profile agripulse

# Xóa TV1
sam delete --stack-name agripulse-int-data --region ap-southeast-1 --profile agripulse
```

#### 4. Xác minh trên CloudFormation Console và dọn tài nguyên ngoài stack

1. Mở [AWS CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) và lọc `agripulse`.
**Kết quả mong đợi:** Trước khi xóa, danh sách liệt kê các stack đang chạy (như hình minh họa bên dưới); sau khi chạy đủ các lệnh `sam delete` ở Bước 2–3 và nhấn nút làm mới, toàn bộ các stack `agripulse-*` sẽ biến mất khỏi danh sách Active (hoặc chuyển sang `DELETE_COMPLETE`).

![CloudFormation AgriPulse Stacks](/images/5-Workshop/5.8-Cleanup/cloudformation-stacks-deleted.png)

2. Kiểm tra thủ công các tài nguyên ngoài stack trên Console:
   + **Amazon SES:** Xóa email identity đã xác minh nếu không còn dùng.
   + **CloudWatch Log Groups:** Xóa log group còn sót nếu không cần lưu nhật ký đối soát.
   + **Amazon S3:** Chỉ xóa bucket `aws-sam-cli-managed-default-*` nếu tài khoản không còn dự án SAM nào khác dùng chung.
   + **AWS Budgets:** Kiểm tra và gỡ budget thử nghiệm nếu không còn nhu cầu.
