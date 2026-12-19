---
title : "Kích hoạt lịch thu thập và giám sát Heartbeat"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.3.4 </b> "
---

#### Mục tiêu

Nạp dữ liệu khởi tạo (hiện tại, dự báo 7 ngày và cửa sổ lịch sử 60 ngày), kích hoạt các lịch EventBridge Scheduler của TV1, đối chiếu bản ghi trong DynamoDB và xác nhận Heartbeat Alarms đạt trạng thái `OK`.

#### 1. Gọi Lambda trực tiếp để nạp dữ liệu khởi tạo (Backfill 60 ngày)

{{% notice note %}}
Trên Windows PowerShell 5.1, truyền JSON trực tiếp kiểu `'{"job":"current"}'` dễ bị mất dấu ngoặc kép khi chuyển sang `aws.exe`. Luôn ghi payload ra tệp ASCII và truyền bằng `fileb://`, đồng thời đặt `--cli-read-timeout 150` vì Lambda DataCollector có `Timeout: 120` giây (lớn hơn ngưỡng mặc định 60 giây của AWS CLI).
{{% /notice %}}

Chạy các lệnh sau để gọi trực tiếp hàm `agripulse-int-data-collector` cho cả 4 job thời tiết:

```powershell
'{"job":"current"}' | Out-File -Encoding ascii payload-current.json
'{"job":"forecast"}' | Out-File -Encoding ascii payload-forecast.json
'{"job":"historical","days":60}' | Out-File -Encoding ascii payload-historical.json
'{"job":"verification","days":60}' | Out-File -Encoding ascii payload-verification.json

aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-current.json --cli-read-timeout 150 out_current.json --region ap-southeast-1 --profile agripulse
aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-forecast.json --cli-read-timeout 150 out_forecast.json --region ap-southeast-1 --profile agripulse
aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-historical.json --cli-read-timeout 150 out_hist.json --region ap-southeast-1 --profile agripulse
aws lambda invoke --function-name agripulse-int-data-collector --payload fileb://payload-verification.json --cli-read-timeout 150 out_verify.json --region ap-southeast-1 --profile agripulse

Get-Content out_current.json
```

**Kết quả mong đợi:** Cả 4 lệnh trả về `"StatusCode": 200` (không có `FunctionError`), và nội dung tệp JSON trả về có `"status": "SUCCESS"`, `"successfulTargets": 5`, `"failedTargets": 0`.

#### 2. Kích hoạt EventBridge Scheduler cho TV1

Cập nhật stack `agripulse-int-data` với `EnableWeatherSchedules=true` (chỉ đặt `PriceCollectionEnabled=true EnablePriceSchedule=true` khi nhóm đã xác nhận quyền thu thập từ nguồn giá):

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
    EnableWeatherSchedules=true `
    EnablePriceSchedule=false
```

Mở [Amazon EventBridge Console → Scheduler → Schedules](https://ap-southeast-1.console.aws.amazon.com/scheduler/home?region=ap-southeast-1#schedules) và lọc `agripulse-int`:

| Schedule | Tần suất / Cron (`Asia/Ho_Chi_Minh`) | Payload |
|---|---|---|
| `agripulse-int-current` | `rate(30 minutes)` | `{"job":"current"}` |
| `agripulse-int-forecast` | `rate(3 hours)` | `{"job":"forecast"}` |
| `agripulse-int-price` | `cron(0 6,10,14,18 * * ? *)` | `{"job":"price"}` |
| `agripulse-int-historical` | `cron(0 1 * * ? *)` | `{"job":"historical","days":7}` |
| `agripulse-int-verification` | `cron(0 2 * * ? *)` | `{"job":"verification","days":7}` |

**Kết quả mong đợi:** Các lịch thuộc nhóm `agripulse-int-data` hiển thị trạng thái **Enabled** với target `agripulse-int-data-collector` (nếu nhóm đã triển khai TV2 ở bước sau, màn hình cũng sẽ liệt kê 2 lịch của TV2).

![EventBridge Schedules](/images/5-Workshop/5.3-Data-collection/eventbridge-schedules.png)

#### 3. Kiểm tra bản ghi trong DynamoDB và chạy script nghiệm thu

1. Mở [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → chọn bảng `agripulse-int-source-data` → nhấn **Run** (Scan).
**Kết quả mong đợi:** Console trả về các bản ghi thực (`CURRENT`, `FORECAST`, `REANALYSIS`, `VERIFY#`, `HEALTH`, `SNAPSHOT#`) với `isFixture = false`.

![DynamoDB Source Items](/images/5-Workshop/5.3-Data-collection/dynamodb-source-items.png)

2. Chạy các script nghiệm thu của TV1 từ PowerShell (yêu cầu profile tên `agripulse` đã cấu hình ở Bước 5.2 và `botocore[crt]`):

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
.\.venv\Scripts\python.exe -m scripts.check_weather_aws --env int
.\.venv\Scripts\python.exe -m scripts.check_backfill --env int
.\.venv\Scripts\python.exe -m scripts.check_prices --env int
```

**Kết quả mong đợi:** `check_weather_aws` báo `Passed: 10/10` (`RESULT: PASS` cho `CURRENT` và `FORECAST` của 5 khu vực); `check_prices` hiển thị giá cà phê mới nhất cho 4 tỉnh (nếu đã nạp giá/bật thu thập giá).

![Check Scripts Output](/images/5-Workshop/5.3-Data-collection/check-scripts-output.png)

#### 4. Kiểm tra Heartbeat Metric Filters và CloudWatch Alarms

Mỗi khi toàn bộ mục tiêu của một job thành công (5/5 điểm thời tiết), hàm `emit_heartbeat` trong `src/services/monitoring.py` ghi chuỗi `HEARTBEAT <job> SUCCESS` vào `/aws/lambda/agripulse-int-data-collector`. Các **Metric Filters** chuyển đổi chuỗi này thành metric trong namespace `AgriPulse/int/DataCollector`.

Mở [CloudWatch Console → Alarms → All alarms](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#alarmsV2:) và lọc `agripulse-int-heartbeat`.
**Kết quả mong đợi:** Cả 4 alarm (`historical`, `verification`, `forecast`, `current`) hiển thị trạng thái **OK** (nếu mới bật lần đầu, đợi một chu kỳ chạy xong để alarm chuyển sang `OK`).

![CloudWatch Heartbeat Alarms](/images/5-Workshop/5.3-Data-collection/cloudwatch-heartbeat.png)

Bạn đã hoàn tất triển khai và xác minh phân hệ TV1 (`SourceData`). Ở phần tiếp theo, bạn sẽ dựng hạ tầng hàng đợi nền tảng của TV4 và triển khai phân hệ phân tích TV2.
