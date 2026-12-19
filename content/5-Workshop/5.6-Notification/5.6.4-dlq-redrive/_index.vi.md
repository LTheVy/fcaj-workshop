---
title : "Diễn tập lỗi DLQ, Redrive và cảnh báo SNS"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.6.4 </b> "
---

#### Mục tiêu

Hiểu máy trạng thái xử lý lỗi gửi SES, thực hành diễn tập đẩy message sai schema vào **Dead-Letter Queue (DLQ)** trên môi trường DEV, quan sát quy trình Redrive và cấu hình nhận cảnh báo CloudWatch Alarms qua Amazon SNS.

#### 1. Mô hình trạng thái gửi và xử lý lỗi trong `aws_store.py`

`NotificationWorker` tắt retry tự động của SDK SES (`retries={"total_max_attempts": 1}`) để tránh gửi lặp khi timeout mạng. Mọi lượt gọi SES được phân vào 4 trạng thái:

| Trạng thái | Nguyên nhân | Hành xử của Worker / SQS |
|---|---|---|
| `SENT` | SES chấp nhận yêu cầu và trả `MessageId` | Xóa message khỏi SQS, lưu `sesMessageId` |
| `RETRYABLE` | Lỗi throttle (`Throttling`, HTTP `429`) | Trả về `batchItemFailures` để SQS giao lại |
| `FAILED` | Lỗi từ chối vĩnh viễn (`4xx` trừ `408`) | Giữ bản ghi `FAILED`, không gửi lại |
| `UNKNOWN` | Timeout hoặc lỗi không rõ sau khi gọi SES | Giữ bản ghi `UNKNOWN` để chặn gửi trùng; cần đối soát thủ công |

#### 2. Diễn tập đẩy message lỗi vào Dead-Letter Queue (`smoke --case dlq`)

`NotificationQueue` cấu hình `VisibilityTimeout: 180` giây và `maxReceiveCount: 5`. Sau 5 lần nhận thất bại, SQS tự chuyển message sang `NotificationDLQ`.

1. Trên stack DEV `agripulse-dev-tv4`, gửi một message cố tình sai schema (`{"schemaVersion":999}`):

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
python scripts/lab.py --profile agripulse smoke --case dlq
```

2. Chờ khoảng 15 phút (5 lần nhận × visibility timeout 180 giây), sau đó mở [Amazon SQS Console → Queues](https://ap-southeast-1.console.aws.amazon.com/sqs/v3/home?region=ap-southeast-1#/queues) và lọc `agripulse`.
**Kết quả mong đợi:** Cột **Messages available** của DLQ (`agripulse-dev-tv4-NotificationDLQ-...` hoặc `agripulse-dev-scheduler-dlq`) tăng lên `1`, trong khi các hàng đợi vận hành bình thường hiển thị `0`.

![SQS Queues and DLQ Counts](/images/5-Workshop/5.6-Notification/sqs-dlq-messages.png)

#### 3. Kiểm tra giao diện DLQ Redrive

1. Nhấn vào tên queue DLQ (`agripulse-dev-tv4-NotificationDLQ-...`) trên SQS Console.
2. Quan sát nút **Start DLQ redrive** ở góc trên bên phải. (Chỉ nhấn **Start DLQ redrive** khi bạn đã đọc nguyên nhân lỗi và chắc chắn message có thể xử lý lại; với message cố tình sai schema `{"schemaVersion":999}`, worker sẽ từ chối và đưa quay lại DLQ sau 5 lần thử).

![SQS DLQ Redrive Console](/images/5-Workshop/5.6-Notification/sqs-dlq-redrive.png)

#### 4. Cấu hình CloudWatch Alarms và SNS (`OpsEmail`)

1. Mở [CloudWatch Console → Alarms](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#alarmsV2:) và lọc `agripulse-int-notification`.
**Kết quả mong đợi:** Hiển thị 4 alarm của TV4 (`QueueAgeAlarm`, `DeliveryErrorAlarm`, `WorkerErrorAlarm`, `WorkerDLQAlarm`). Nếu `EnablePolling=false` mà trong queue đang có message chờ lâu hơn 5 phút, `QueueAgeAlarm` chuyển sang **In alarm** đúng như thiết kế; cột **Actions** ghi `No actions` khi chưa truyền `OpsEmail`.

![TV4 Notification Alarms](/images/5-Workshop/5.6-Notification/sns-alarm-subscription.png)

2. Khi muốn nhận email cảnh báo qua SNS Topic `OpsTopic` và tạo Budget 10 USD/tháng, bổ sung `OpsEmail=<email-vận-hành> CreateAccountBudget=true` vào lệnh `sam deploy` của `agripulse-int-notification`, sau đó mở hộp thư và nhấn **Confirm subscription** trong email của AWS SNS.

{{% notice info %}}
Nếu một bản ghi bị kẹt ở trạng thái `SENDING` do Lambda timeout đột ngột, dừng polling, đối chiếu log SES và cập nhật **có điều kiện** `status = SENDING AND updatedAt = <giá-trị-đã-đọc>` sang `UNKNOWN` để chặn gửi lặp; tuyệt đối không đặt `SENDING` hay `UNKNOWN` quay lại `RETRYABLE`.
{{% /notice %}}
