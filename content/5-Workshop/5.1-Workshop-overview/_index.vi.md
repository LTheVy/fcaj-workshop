---
title : "Giới thiệu"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Bài toán và mục tiêu hệ thống

Tại Tây Nguyên, quyết định thu hoạch, phơi sấy, phun thuốc hoặc tưới bổ sung cho cây cà phê Robusta phụ thuộc đồng thời vào diễn biến thời tiết ngắn hạn, cân bằng ẩm dài ngày và biến động giá thu mua. Tuy nhiên, dữ liệu thời tiết miễn phí có độ trễ hoặc sai số theo mùa, còn giá thu mua lại phân tán theo từng tỉnh.

**AgriPulse** giải quyết bài toán này bằng kiến trúc **event-driven serverless** hoàn toàn trên AWS:

+ Tự động thu thập, chuẩn hóa và kiểm tra chất lượng dữ liệu đầu vào; không ghi đè dữ liệu mới bằng dữ liệu cũ và không tự nội suy khi thiếu phiên giá.
+ Chỉ hiển thị khuyến nghị canh tác khi dữ liệu vượt qua các ngưỡng kiểm tra độ mới (`FRESH`, `STALE`, `UNAVAILABLE`, `CONFLICT`) tại `Reliability Gate`.
+ Tách biệt hoàn toàn giữa môi trường phát triển cô lập (**DEV**) dùng fixture và môi trường tích hợp liên phân hệ (**INT**) dùng dữ liệu thực.

#### Kiến trúc tổng thể trên AWS

Toàn bộ hệ thống được triển khai bằng **AWS SAM (Serverless Application Model)** tại Region `ap-southeast-1` (Singapore):

![AgriPulse AWS Architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.jpg)

#### Luồng dữ liệu đầu – cuối (End-to-End Flow)

1. **Thu thập (Ingestion):** `EventBridge Scheduler` kích hoạt `DataCollector` Lambda theo lịch (30 phút cho thời tiết hiện tại, 3 giờ cho dự báo, 4 lần/ngày cho giá nếu bật, 1 lần/ngày cho dữ liệu lịch sử ERA5 và đối chiếu dự báo). Dữ liệu chuẩn hóa được ghi vào bảng DynamoDB `SourceData`.
2. **Phân tích (Stream & Tick):** `DynamoDB Streams` (`NEW_IMAGE`) từ `SourceData` và `Configuration` kích hoạt `AnalysisEngine` Lambda (có `FilterCriteria` bỏ qua bản ghi `HEALTH` và `SNAPSHOT#`). Engine tính toán các chỉ số, cập nhật bản ghi `BRIEFING#LATEST` trong bảng `RegionalInsights` và tạo sự kiện Outbox (`DIGEST`, `CORRECTION`, `PRICE_CHANGE`) đẩy vào `NotificationQueue` (SQS).
3. **Hiển thị (Web & API):** Người dùng truy cập `CloudFront` (HTTPS) để tải React SPA từ `S3` bucket riêng tư thông qua OAC. Trình duyệt gọi `API Gateway HTTP API` → `BackendApi` Lambda để đọc `Configuration` và `RegionalInsights` (với header `Cache-Control: no-store`).
4. **Thông báo (Async Worker):** `NotificationWorker` Lambda nhận từng message từ SQS (`BatchSize: 1`, `MaximumConcurrency: 2`), đối chiếu thuê bao trong bảng `Notifications`, xác minh lại nguồn giá/độ mới thời tiết trong `SourceData` và `RegionalInsights`, ghi nhận trạng thái chống gửi trùng (`EVENT#/DELIVERY#`) rồi gửi email qua `Amazon SES`. Các sự kiện lỗi vượt quá 5 lần thử sẽ chuyển sang `NotificationDLQ` để điều tra và redrive.

#### Phân công 4 thành viên trong nhóm

| Thành viên | Phụ trách | Phân hệ & Thư mục | Nhánh Git | Dịch vụ AWS chính |
|---|---|---|---|---|
| **TV1** – Triệu Phúc Hiếu | Thu thập & Lưu trữ dữ liệu | `data-collection/` | `feature/tv1-data-collection` | EventBridge Scheduler, Lambda, DynamoDB (`SourceData` + Stream), SQS DLQ, CloudWatch |
| **TV2** – `NguyenKhacd` | Phân tích & Outbox | `analytics/` | `feature/tv2-analytics` | DynamoDB Streams, Lambda (`AnalysisEngine`), DynamoDB (`Configuration`, `RegionalInsights` + GSI), EventBridge Scheduler, SQS DLQ |
| **TV3** – Lục Thế Vỹ | Web & Backend API | `web-api/` | `feature/tv3-web-api` | API Gateway HTTP API, Lambda (`BackendApi`), S3 Private, CloudFront (OAC), React/Vite |
| **TV4** – Phạm Võ Nhất Kha | Thông báo & Vận hành | `notification/` | `codex/tv4-notification` | SQS + DLQ, Lambda (`NotificationWorker`), DynamoDB (`Notifications`), Amazon SES, SNS, CloudWatch, AWS Budgets |

#### Danh mục khu vực triển khai

| `weatherRegionId` | Khu vực thời tiết | `marketRegionId` | Tỉnh thị trường giá | Tọa độ |
|---|---|---|---|---|
| `dl-bmt` | Buôn Ma Thuột | `dak-lak` | Đắk Lắk | 12.67, 108.04 |
| `dl-bh` | Buôn Hồ | `dak-lak` | Đắk Lắk | 12.92, 108.27 |
| `dn-gn` | Gia Nghĩa | `dak-nong` | Đắk Nông | 12.00, 107.69 |
| `ld-dl` | Di Linh | `lam-dong` | Lâm Đồng | 11.58, 108.08 |
| `gl-pl` | Pleiku | `gia-lai` | Gia Lai | 13.98, 108.00 |

#### Các môi trường và thứ tự triển khai tích hợp (INT)

Mỗi phân hệ đều có hai chế độ cấu hình trong template SAM: **DEV** (cô lập, dùng bảng/hàng đợi giả lập hoặc fixture riêng để mỗi thành viên kiểm thử độc lập) và **INT** (tích hợp chéo giữa 4 phân hệ).

| Thứ tự | Stack INT | Thành viên | Đầu ra bàn giao cho bước sau |
|---|---|---|---|
| **Bước 1** | `agripulse-int-data` | TV1 | `SourceTableName`, `SourceTableArn`, `SourceStreamArn` |
| **Bước 2** | `agripulse-int-notification` (`Phase=base`) | TV4 | `QueueUrl`, `QueueArn`, `NotificationsName` |
| **Bước 3** | `agripulse-int-analytics` | TV2 | `ConfigurationTableName/Arn`, `RegionalInsightsTableName/Arn` |
| **Bước 4** | `agripulse-int-application` | TV3 | `ApiUrl`, `WebUrl`, `BucketName`, `DistributionId` |
| **Bước 5** | `agripulse-int-notification` (`Phase=worker`) | TV4 | `WorkerName`, bật polling/chế độ gửi có kiểm soát |

{{% notice info %}}
Thứ tự **TV1 → TV4 (base) → TV2 → TV3 → TV4 (worker)** giải quyết triệt để phụ thuộc vòng: TV2 cần `SourceStreamArn` của TV1 và `QueueArn/QueueUrl` của TV4 ngay khi tạo stack, trong khi TV4 chỉ gắn `NotificationWorker` đọc bảng của TV1 và TV2 ở giai đoạn `Phase=worker`.
{{% /notice %}}
