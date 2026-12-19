---
title: "Blog 2"
date: 2026-11-26T21:38:00+07:00
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Hệ thống hứng 1,000+ request/giây cùng lúc: Hỏi - Đáp nhanh về kiến trúc tách tải với SQS, DLQ và EventBridge

### Thông tin đăng bài

- **Tác giả** · Khắc Dương
- **Ngày đăng** · 26/11/2026, 21:38
- **Cộng đồng** · AWS Study Group VN
- [Xem bài gốc trên Facebook](https://www.facebook.com/photo?fbid=1889135855852523&set=gm.2350425189055773&idorvanity=660548818043427)

## Nội dung chính

Bài viết dùng tình huống flash sale hoặc sự cố diện rộng có thể tạo đợt tăng lên **1.000+ request/giây** để giải thích cách tách đường nhận yêu cầu khỏi đường xử lý.

### Q1. Vì sao đưa SQS vào giữa API Gateway và Lambda?

API Gateway tích hợp SQS SendMessage và chỉ trả **202 Accepted** sau khi yêu cầu enqueue thành công. **Dưới 50 ms** là mục tiêu minh họa của Fast ACK, cần kiểm chứng bằng tải thực tế. Queue ví dụ là **FeedbackProcessingQueue**, visibility timeout **30 giây**, retention **4 ngày**. Visibility timeout cần phù hợp với thời gian chạy hàm và được cấu hình theo hướng dẫn AWS.

### Q2. Lambda xử lý theo lô như thế nào?

Event source mapping ví dụ nhận **BatchSize = 10**. Để bảo vệ cơ sở dữ liệu hoặc AI service, cần cấu hình giới hạn concurrency phù hợp vì kích thước lô chỉ quyết định số tin mỗi lần gọi. **ReportBatchItemFailures** trả về ID của các message lỗi để retry riêng, giảm xử lý lại các message đã thành công. Consumer vẫn cần idempotency.

### Q3. Xử lý poison message bằng DLQ như thế nào?

Redrive policy dùng **maxReceiveCount** để quy định giới hạn số lần nhận trước khi chuyển message sang **FeedbackProcessingDLQ**. Khi đã sửa nguyên nhân, người vận hành có thể redrive các message còn hạn về queue nguồn và theo dõi kết quả. Cơ chế này hỗ trợ cách ly và phục hồi trong thời hạn lưu. Độ tin cậy còn phụ thuộc vào enqueue, retention, cấu hình và việc xử lý bản tin lặp.

### Q4. Ghi phản hồi và phát cảnh báo ra sao?

Consumer ghi vào bảng **CustomerFeedback** trên DynamoDB với TTL **180 ngày** và phát sự kiện lên **CustomerFeedbackBus**. Rule **CRITICAL_NEG** đưa cảnh báo qua SNS tới email và SMS. Telegram cần một tích hợp trung gian. Có thể thêm đích tiêu thụ qua rule mới. Nếu nghiệp vụ yêu cầu mỗi phản hồi đã ghi phải có sự kiện tương ứng, cần xử lý tình huống một trong hai thao tác thành công riêng lẻ, chẳng hạn dùng transactional outbox.

Bạn thường chọn BatchSize và maxReceiveCount thế nào cho workload thực tế?

## Sơ đồ minh họa

![Sơ đồ API Gateway, SQS, Lambda, DynamoDB, EventBridge và DLQ](../../../images/3-BlogsPosted/sqs-dlq-eventbridge-decoupling.png)

## Tài liệu tham khảo

1. [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
2. [SQS DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues-redrive.html)
3. [Lambda Partial Batch Responses for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html#services-sqs-batchfailurereporting)
4. [Configuring an SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
5. [Amazon EventBridge Event Buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
6. [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
