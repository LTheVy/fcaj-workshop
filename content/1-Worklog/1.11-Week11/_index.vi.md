---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Chuyển yêu cầu TV3 thành contract API, fixture và giao diện có thể phát triển độc lập.
* Xây Backend API đọc dữ liệu, xử lý trạng thái thiếu/cũ và đảm bảo response không cache.
* Tạo website responsive dùng fixture trước khi tích hợp DynamoDB INT.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát cấu trúc mã nguồn web-api hiện có và nhận diện phần frontend Vite/React còn là trang mẫu.<br>- Chốt ba route GET: `/regions/{id}/briefing`, `/price`, `/weather`; xác định các mã trạng thái 200, 404, 405 và 503. | 07/12/2026 | 07/12/2026 |  |
| 3 | - Hoàn thiện BackendApi cho chế độ fixture và tách repository DynamoDB cho INT.<br>- Thêm response JSON có `Cache-Control: no-store` và kiểm tra route/vùng/method.<br>- Viết kiểm thử cho các route và điều kiện freshness. | 08/12/2026 | 08/12/2026 |  |
| 4 | - Xây giao diện React cho chọn khu vực, giá, SMA, thời tiết và lời khuyên.<br>- Bổ sung trạng thái tải, lỗi và dữ liệu không sẵn có; hiển thị `null` là thiếu dữ liệu thay vì tự thay bằng 0. | 09/12/2026 | 09/12/2026 |  |
| 5 | - Bổ sung các khối hiển thị dự báo, weather window, cân bằng nước và verification.<br>- Thêm nút xác nhận đang mưa chỉ lưu cục bộ trên trình duyệt, có thời hạn và reset khi đổi vùng.<br>- Thêm polling 5 phút khi tab đang mở. | 10/12/2026 | 10/12/2026 |  |
| 6 | - Chuẩn bị SAM cho BackendApi, HTTP API, S3 private và CloudFront/OAC.<br>- Cấu hình CORS theo CloudFront DomainName, bucket chặn public và output URL/tài nguyên.<br>- Chạy backend tests, frontend lint/build, `sam validate --lint` và `sam build`. | 11/12/2026 | 11/12/2026 |  |
| 7 | - Đối chiếu schema INT được bàn giao với giả định của adapter.<br>- Kiểm tra khóa cấu hình vùng và khóa `BRIEFING#LATEST` của RegionalInsights bằng lệnh AWS chỉ đọc; ghi nhận điểm không khớp cần sửa trước khi tích hợp. | 12/12/2026 | 12/12/2026 |  |

### Kết quả đạt được tuần 11:

* Hoàn thành bản đầu của website và Backend API, có thể chạy độc lập bằng fixture.
* Có SAM template cho ứng dụng và kiểm tra thành công các bước test, lint, build.
* Xác định schema DynamoDB INT khác giả định ban đầu; chưa dùng fixture để kết luận dữ liệu INT đã tích hợp.
* Chốt việc cần làm tiếp: ánh xạ mã vùng thời tiết, chuẩn hóa dữ liệu thật và kiểm thử trước khi deploy.

