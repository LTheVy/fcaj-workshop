---
title : "Cơ chế Outbox, hợp đồng sự kiện SQS và lịch định kỳ"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4.4 </b> "
---

#### Mục tiêu

Hiểu cách TV2 đảm bảo không mất sự kiện bằng mẫu **Transactional Outbox** (`OutboxIndex`), kiểm tra các bản ghi `ALERT#`, bật 2 lịch định kỳ (`tick` và `digest`) khi sẵn sàng và chạy thử job `tick` thủ công.

#### 1. Kiểm tra các bản ghi Outbox (`ALERT#<eventId>`) trong `RegionalInsights`

Để tránh mất cảnh báo khi SQS lỗi tạm thời, TV2 lưu đồng thời `BRIEFING#LATEST` và bản ghi `ALERT#<eventId>` trong `RegionalInsights`. Bản ghi chưa gửi thành công mang `outboxStatus = "PENDING"` với `outboxPk = "PENDING"` trong GSI `OutboxIndex`; khi `sqs.send_message` thành công, trạng thái chuyển có điều kiện sang `QUEUED` và xóa khóa index.

1. Mở [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → chọn `agripulse-int-tv2-RegionalInsights`.
2. Trong **Filters**, đặt **Attribute name** = `SK`, **Condition** = `Begins with`, **Value** = `ALERT#` → nhấn **Run**.

**Kết quả mong đợi:** Hiển thị danh sách các bản ghi sự kiện `ALERT#<regionId>:<type>:...` kèm `attemptCount`, `createdAt`, `expiresAt` và `insightVersion`.

![Outbox Index Items](/images/5-Workshop/5.4-Analytics/outbox-index-items.png)

#### 2. Hợp đồng sự kiện SQS giữa TV2 và TV4

Ba loại sự kiện được định nghĩa trong `analytics/docs/analytics_contract_v1.md`:

+ **`DIGEST`:** `eventId = "<regionId>:DIGEST:<YYYY-MM-DD>"` (giờ VN), sinh lúc `06:30` sáng bởi `MorningDigestSchedule`.
+ **`CORRECTION`:** `eventId = "<regionId>:CORRECTION:<insightVersion>"`, gắn `supersedesEventId` trỏ tới `DIGEST` cùng ngày khi điều kiện thời tiết/trạng thái đổi chiều.
+ **`PRICE_CHANGE`:** `eventId = "<regionId>:PRICE_CHANGE:<seriesId>:<currentDate>"`, mang `previousPrice`, `currentPrice`, `previousDate`, `currentDate`, `currency`, `unit`.

```json
{
  "schemaVersion": 1,
  "isFixture": false,
  "eventId": "dl-bmt:DIGEST:2026-12-15",
  "regionId": "dl-bmt",
  "type": "DIGEST",
  "insightVersion": 101,
  "expiresAt": "2026-12-16T08:00:00Z",
  "supersedesEventId": null,
  "payload": {}
}
```

#### 3. Kiểm tra và bật EventBridge Scheduler cho TV2 (`ScheduleState=ENABLED`)

1. Mở [Amazon EventBridge Console → Scheduler → Schedules](https://ap-southeast-1.console.aws.amazon.com/scheduler/home?region=ap-southeast-1#schedules) và lọc `agripulse-int-tv2`.
**Kết quả mong đợi:** Mặc định khi mới triển khai với `ScheduleState=DISABLED`, hai lịch `agripulse-int-tv2-digest-0630` (`cron(30 6 * * ? *)`) và `agripulse-int-tv2-tick-15m` (`rate(15 minutes)`) hiển thị trạng thái **Disabled** như hình dưới.

![TV2 Schedules (Default Disabled)](/images/5-Workshop/5.4-Analytics/tv2-schedules-enabled.png)

2. Khi cả nhóm đã sẵn sàng bật chạy tự động trên INT, cập nhật stack `agripulse-int-analytics` với `ScheduleState=ENABLED` (gõ `y` khi SAM xác nhận changeset):

```powershell
sam deploy `
  --config-env int `
  --profile agripulse `
  --parameter-overrides `
    "Environment=int ScheduleState=ENABLED ExternalSourceTableName=$SourceTableName ExternalSourceTableArn=$SourceTableArn ExternalSourceStreamArn=$SourceStreamArn ExternalQueueUrl=$QueueUrl ExternalQueueArn=$QueueArn"
```

#### 4. Gọi thủ công job `tick` và kiểm tra log `tick_complete`

Dù lịch đang bật hay tắt, bạn có thể kích hoạt thủ công job `tick` (bằng tệp `payload-tick.json`) để kiểm tra 2 bước: rà soát thay đổi độ mới (`FRESH ↔ STALE ↔ UNAVAILABLE`) và phục hồi các mục `PENDING` trong `OutboxIndex`:

```powershell
'{"source":"scheduler","job":"tick"}' | Out-File -Encoding ascii payload-tick.json
aws lambda invoke `
  --function-name agripulse-int-tv2-AnalysisEngine `
  --payload fileb://payload-tick.json `
  out_tick.json `
  --region ap-southeast-1 `
  --profile agripulse
Get-Content out_tick.json
```

**Kết quả mong đợi:** `out_tick.json` trả về `step1Freshness` và `step2Recovery` không lỗi. Mở CloudWatch Log Analytics / Logs Insights tìm `tick_complete` để xác nhận log `"step": "tick_complete", "outcome": "DONE"` (ảnh minh họa dưới được chụp từ môi trường DEV `agripulse-dev-tv2` khi các lịch INT đang giữ ở trạng thái Disabled).

![Tick Complete Log Event](/images/5-Workshop/5.4-Analytics/manual-tick-invoke.png)

Phân hệ TV2 đã hoàn tất tính toán và phát sự kiện. Ở phần tiếp theo, bạn sẽ triển khai giao diện Web và HTTP API của phân hệ TV3.
