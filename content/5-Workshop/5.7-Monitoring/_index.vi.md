---
title : "Giám sát, chi phí và kiểm thử end-to-end (làm thêm)"
date : 2024-01-01
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

#### Mục tiêu

Theo dõi tập trung toàn bộ CloudWatch Alarms của 4 phân hệ, truy vấn nhật ký xuyên phân hệ bằng CloudWatch Logs Insights, thực hiện kiểm thử end-to-end toàn luồng và giám sát chi phí với AWS Budgets.

#### 1. Tổng hợp CloudWatch Alarms trên cả 4 Stack INT

1. Mở [CloudWatch Console → Alarms → All alarms](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#alarmsV2:) và gõ `agripulse` vào ô lọc.

| Phân hệ | Tên Alarm / Thành phần | Metric & Ngưỡng | Ý nghĩa vận hành |
|---|---|---|---|
| **TV1** | `agripulse-int-collector-errors`, `collector-throttles` | `AWS/Lambda` `Errors` / `Throttles` >= 1 | Cảnh báo lỗi hoặc nghẽn hàm `DataCollector` |
| **TV1** | `agripulse-int-scheduler-dlq`, `collector-failures` | `AWS/SQS` `ApproximateNumberOfMessagesVisible` >= 1 | Phát hiện lệnh gọi từ Scheduler hoặc Lambda thất bại |
| **TV1** | `agripulse-int-heartbeat-{current,forecast,historical,verification}` | `AgriPulse/int/DataCollector` < 1 (`TreatMissingData: breaching`) | Phát hiện job bị lỡ chu kỳ hoặc thiếu mục tiêu |
| **TV2** | `agripulse-int-tv2-AnalysisEngine-Errors` | `AWS/Lambda` `Errors` >= 1 | Phát hiện lỗi xử lý phân tích hoặc outbox |
| **TV2** | `agripulse-int-tv2-TechnicalDlq-Visible` | `AWS/SQS` `ApproximateNumberOfMessagesVisible` >= 1 | Cảnh báo sự kiện Stream/Scheduler rơi vào `AnalyticsTechnicalDlq` |
| **TV2** | `agripulse-int-tv2-Stream-IteratorAge` | `AWS/Lambda` `IteratorAge` >= 300.000 ms (5 phút) | Phát hiện xử lý DynamoDB Streams bị trễ |
| **TV4** | `WorkerDLQAlarm`, `QueueAgeAlarm` | SQS DLQ > 0; tuổi message queue > 300 giây | Phát hiện message lỗi hoặc queue ứ đọng |
| **TV4** | `WorkerErrorAlarm`, `DeliveryErrorAlarm` | Lambda `Errors` > 0; Metric Filter `AgriPulse/Notifications` > 0 | Cảnh báo lỗi gửi SES (`FAILED`/`UNKNOWN`) qua `OpsTopic` |

**Kết quả mong đợi:** Các alarm thuộc từng stack (như cụm `agripulse-int-notification` hoặc lọc chung `agripulse`) hiển thị rõ trạng thái `OK` / `In alarm` và điều kiện kích hoạt.

![CloudWatch Alarms Overview](/images/5-Workshop/5.7-Monitoring/cloudwatch-alarms-overview.png)

#### 2. Truy vấn CloudWatch Logs Insights xuyên phân hệ

1. Mở [CloudWatch Console → Logs Insights](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logs-insights:).
2. Ở mục **Select log group(s)**, chọn đồng thời cả 3 Log Group INT:
   + `/aws/lambda/agripulse-int-data-collector`
   + `/aws/lambda/agripulse-int-tv2-AnalysisEngine`
   + `/aws/lambda/agripulse-int-notification-worker`
3. Chọn khoảng thời gian **1w** (1 tuần), dán câu truy vấn sau và nhấn **Run query**:

```text
fields @timestamp, @logStream, @message
| filter @message like /ERROR|FAILED|UNKNOWN|notification_dry_run|HEARTBEAT|region_analysis/
| sort @timestamp desc
| limit 50
```

**Kết quả mong đợi:** Biểu đồ tần suất sự kiện và bảng kết quả bên dưới liệt kê đầy đủ các bản ghi khớp từ cả 3 Lambda (ví dụ `region_analysis`, `HEARTBEAT`, `notification_dry_run`).

![CloudWatch Logs Insights](/images/5-Workshop/5.7-Monitoring/logs-insights-query.png)

#### 3. Checklist kiểm thử End-to-End toàn hệ thống

1. **TV1:** `agripulse-int-data-collector` ghi bản ghi `CURRENT` và `PRICE` mới vào `agripulse-int-source-data` (`isFixture = false`).
2. **TV2:** DynamoDB Stream kích hoạt `agripulse-int-tv2-AnalysisEngine`, tăng `version` của `BRIEFING#LATEST` trong `agripulse-int-tv2-RegionalInsights` và đẩy sự kiện `QUEUED` sang `NotificationQueue`.
3. **TV3:** `GET $ApiUrl/regions/dl-bmt/briefing` trả về HTTP `200` với `version` mới nhất và header `Cache-Control: no-store`; trang CloudFront `$WebUrl` hiển thị đúng số liệu mới.
4. **TV4:** `agripulse-int-notification-worker` đọc SQS, tạo đúng 1 bản ghi `EVENT#<eventId>/DELIVERY#<subId>` trạng thái `SENT` và gửi email tới hộp thư đã xác minh.

#### 4. Quản lý chi phí với AWS Budgets và Pricing Calculator

1. Mở [AWS Billing and Cost Management → Budgets](https://console.aws.amazon.com/billing/home#/budgets).
2. Khi bạn triển khai stack `agripulse-int-notification` với `CreateAccountBudget=true` và `OpsEmail=<email>`, AWS Budgets sẽ tạo ngân sách **`agripulse-int-notification-lab`** giới hạn **10 USD/tháng** với 3 ngưỡng cảnh báo thực tế (**50%**, **80%**, **100%**). Trên tài khoản thử nghiệm chưa bật `CreateAccountBudget=true`, trang Budgets chỉ hiển thị ngân sách sẵn có của tài khoản (ví dụ `My-200$-budget`). Lưu ý Budget chỉ gửi email cảnh báo, không tự tắt dịch vụ.

![AWS Budgets Console](/images/5-Workshop/5.7-Monitoring/aws-budget-10usd.png)
