---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tham gia lập kế hoạch đề tài AgriPulse, làm rõ vấn đề người trồng cà phê Robusta cần hỗ trợ.
* Xác định phạm vi MVP, kiến trúc AWS dự kiến, phân công bốn thành viên và tiêu chí nghiệm thu.
* Thống nhất TV3 phụ trách website, Backend API và hạ tầng ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tham gia trao đổi ý tưởng AgriPulse và nhu cầu tra cứu thông tin theo khu vực.<br>- Xác định nhóm người dùng mục tiêu là người trồng cà phê Robusta; ghi nhận vấn đề khi phải tra cứu giá, thời tiết và hướng dẫn từ nhiều nguồn riêng lẻ. | 30/11/2026 | 30/11/2026 |  |
| 3 | - Rà soát và thu hẹp phạm vi MVP.<br>- Thống nhất các chức năng trọng tâm: chọn khu vực, xem giá/SMA, thời tiết, khung canh tác, ET₀, đánh giá dự báo và lời khuyên có nguồn.<br>- Ghi rõ các hạng mục chưa làm như IoT, AI sinh lời khuyên và đăng ký email công khai. | 01/12/2026 | 01/12/2026 |  |
| 4 | - Phác thảo kiến trúc serverless hướng sự kiện trên AWS.<br>- Xác định vai trò của Lambda, DynamoDB, EventBridge Scheduler, API Gateway, S3, CloudFront và SQS trong các luồng dữ liệu. | 02/12/2026 | 02/12/2026 |  |
| 5 | - Tham gia phân chia trách nhiệm TV1–TV4.<br>- Nhận phạm vi TV3: BackendApi, HTTP API, website, S3 private, CloudFront/OAC, freshness và xác nhận mưa cục bộ.<br>- Ghi nhận các đầu vào cần nhận từ TV1/TV2 và output cần bàn giao cho nhóm. | 03/12/2026 | 03/12/2026 |  |
| 6 | - Thống nhất kế hoạch triển khai 15 ngày, tích hợp theo từng mốc và tiếp tục phát triển bằng fixture khi chờ tài nguyên INT.<br>- Xác định yêu cầu API đọc, dữ liệu thiếu/cũ, CORS, bảo mật S3 và tiêu chí nghiệm thu của TV3. | 04/12/2026 | 04/12/2026 |  |

### Kết quả đạt được tuần 10:

* Hoàn thành giai đoạn lập kế hoạch ban đầu cho AgriPulse và thống nhất phạm vi MVP.
* Nắm được kiến trúc tổng thể và các phụ thuộc giữa bốn phân hệ.
* Xác định rõ trách nhiệm TV3, các đầu vào cần phối hợp và các sản phẩm cần bàn giao.
* Có cơ sở để bắt đầu thiết kế API, fixture và giao diện TV3 trong tuần tiếp theo.

