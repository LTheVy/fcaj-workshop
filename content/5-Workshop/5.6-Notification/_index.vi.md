---
title : "Gửi thông báo email và xử lý sự cố (TV4)"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

#### Giới thiệu phân hệ TV4 (`NotificationWorker`)

Phân hệ **Notifications & Operations** (nhánh `codex/tv4-notification`, thư mục `notification/`) do TV4 (Phạm Võ Nhất Kha) phát triển, chịu trách nhiệm tiếp nhận sự kiện từ **Amazon SQS**, kiểm chứng lại điều kiện giá và độ mới thời tiết trên DynamoDB (`SourceData`, `RegionalInsights`), chống gửi trùng ở cấp `(eventId, subscriptionId)` trong bảng `Notifications`, và gửi email cảnh báo qua **Amazon SES** tại Region `ap-southeast-1`.

Phân hệ thiết kế triển khai theo hai pha trên cùng một stack (`agripulse-int-notification`):

+ **`Phase=base`:** Đã tạo từ Bước 5.4.2 để cung cấp `NotificationQueue`, `NotificationDLQ` và bảng `Notifications` cho TV2.
+ **`Phase=worker`:** Cập nhật lại chính stack đó để gắn `NotificationWorker` Lambda, ánh xạ nguồn SQS (`BatchSize: 1`, `MaximumConcurrency: 2`, `ReportBatchItemFailures`), các cảnh báo CloudWatch → SNS và tùy chọn AWS Budgets.

#### Nội dung

1. [Cấu hình Amazon SES Sandbox và chạy Preflight](5.6.1-ses-setup/)
2. [Nâng cấp stack lên Phase=worker ở chế độ dry-run](5.6.2-deploy-worker/)
3. [Tạo thuê bao, kiểm thử chống gửi trùng và gửi email thật](5.6.3-subscription-test/)
4. [Diễn tập lỗi DLQ, Redrive và cảnh báo SNS](5.6.4-dlq-redrive/)
