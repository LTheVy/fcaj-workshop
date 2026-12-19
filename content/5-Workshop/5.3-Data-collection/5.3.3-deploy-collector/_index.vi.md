---
title : "Triển khai DataCollector Stack lên AWS"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3.3 </b> "
---

#### Mục tiêu

Đóng gói mã nguồn Lambda của TV1, triển khai CloudFormation stack `agripulse-int-data` tại Region `ap-southeast-1` (giữ lịch thu thập tắt ở lần tạo đầu) và lưu các biến Outputs cho bước kế tiếp.

#### 1. Chuẩn bị thư mục `build/lambda/`

Trong `data-collection/template.yaml`, thuộc tính `CodeUri` trỏ tới `build/lambda/`. Chạy `prepare_lambda.py` để sao chép `src/` và `src/requirements.txt`:

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
.\.venv\Scripts\python.exe -m scripts.prepare_lambda
```

**Kết quả mong đợi:** Terminal hiển thị `Lambda source prepared successfully.` và đường dẫn tới `data-collection\build\lambda`.

#### 2. Kiểm tra cú pháp và build với AWS SAM

```powershell
sam validate --lint --region ap-southeast-1
sam build
```

**Kết quả mong đợi:** `sam validate --lint` báo template hợp lệ và `sam build` kết thúc với `Build Succeeded`.

#### 3. Triển khai Stack INT (`agripulse-int-data`)

Chạy lệnh `sam deploy` với `EnableWeatherSchedules=false` và `EnablePriceSchedule=false` để hoàn tất nạp dữ liệu lịch sử trước khi bật lịch chạy định kỳ:

```powershell
sam deploy `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --profile agripulse `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=int `
    PriceCollectionEnabled=false `
    EnableWeatherSchedules=false `
    EnablePriceSchedule=false
```

**Kết quả mong đợi:** SAM hiển thị bảng **CloudFormation changeset** và triển khai thành công (`Successfully created/updated stack - agripulse-int-data`). Mở [AWS CloudFormation Console](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) → chọn `agripulse-int-data` → tab **Events** để xem các tài nguyên đạt trạng thái `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE`.

![CloudFormation Stack Events TV1](/images/5-Workshop/5.3-Data-collection/sam-deploy-tv1.png)

{{% notice warning %}}
**Khắc phục sự cố khi deploy lỗi (`ROLLBACK_COMPLETE`):**
+ Mở stack `agripulse-int-data` trên CloudFormation Console → tab **Events**, tìm dòng màu đỏ đầu tiên (`CREATE_FAILED`) để xem nguyên nhân gốc.
+ Các lỗi phổ biến: thiếu `--capabilities CAPABILITY_IAM`, chưa chạy `prepare_lambda` trước `sam build` (khiến Lambda báo không tìm thấy `src.app`), hoặc bảng `agripulse-int-source-data` đã tồn tại từ một stack cũ khác. Nếu stack kẹt ở `ROLLBACK_COMPLETE`, chạy `sam delete --stack-name agripulse-int-data --region ap-southeast-1 --profile agripulse` rồi deploy lại.
{{% /notice %}}

#### 4. Đọc CloudFormation Outputs và lưu vào biến PowerShell

1. Kiểm tra toàn bộ Outputs của stack `agripulse-int-data`:

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --profile agripulse `
  --query "Stacks[0].Outputs" `
  --output table
```

**Kết quả mong đợi:** Bảng Outputs hiển thị đầy đủ 11 giá trị (`SourceTableName`, `SourceTableArn`, `SourceStreamArn`, `DataCollectorFunctionName`, `SchedulerGroupName`, `SchedulerDLQUrl`, `CollectorFailureQueueUrl`, ...).

![TV1 Stack Outputs](/images/5-Workshop/5.3-Data-collection/tv1-stack-outputs.png)

2. Lưu các biến cần thiết vào phiên PowerShell hiện tại bằng hàm `Get-StackOutput` đã tạo ở Bước 5.2:

```powershell
$SourceTableName = Get-StackOutput agripulse-int-data SourceTableName
$SourceTableArn  = Get-StackOutput agripulse-int-data SourceTableArn
$SourceStreamArn = Get-StackOutput agripulse-int-data SourceStreamArn

Write-Output "Table=$SourceTableName"
Write-Output "Stream=$SourceStreamArn"
```

Trong bước tiếp theo, bạn sẽ nạp dữ liệu lịch sử 60 ngày, bật EventBridge Scheduler và kiểm tra Heartbeat Alarms.
