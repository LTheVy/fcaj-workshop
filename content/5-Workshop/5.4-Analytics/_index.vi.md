---
title : "Phân tích và sinh bản tin (TV2)"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

#### Giới thiệu phân hệ TV2 (`AnalysisEngine`)

Phân hệ **Analytics & Outbox** (nhánh `feature/tv2-analytics`, thư mục `analytics/`) do TV2 (`NguyenKhacd`) phát triển, đóng vai trò bộ não xử lý trung tâm của AgriPulse. Hàm Lambda `AnalysisEngine` nhận sự kiện theo thời gian thực từ **DynamoDB Streams** (`SourceData` của TV1 và `Configuration` của TV2) cũng như hai lịch chạy từ **EventBridge Scheduler** (15 phút/lần kiểm tra độ mới + phục hồi Outbox, và 06:30 sáng giờ Việt Nam tạo bản tin `DIGEST`).

Kết quả phân tích cho từng điểm thời tiết được lưu tại bảng `RegionalInsights` (khóa `BRIEFING#LATEST` và lịch sử `BRIEFING#<version:06d>` có TTL 30 ngày), đồng thời tạo các sự kiện `ALERT#<eventId>` theo mẫu **Transactional Outbox** kèm GSI `OutboxIndex` để đẩy sang hàng đợi SQS của TV4.

#### Nội dung

1. [Các động cơ phân tích, cổng tin cậy và cấu trúc BRIEFING](5.4.1-analysis-engines/)
2. [Triển khai nền tảng SQS (TV4 base) và AnalysisEngine (TV2 INT)](5.4.2-deploy-analysis/)
3. [Nạp cấu hình vùng, quy tắc Robusta và chạy Rebuild](5.4.3-seed-rebuild/)
4. [Cơ chế Outbox, hợp đồng sự kiện SQS và lịch định kỳ](5.4.4-outbox/)
