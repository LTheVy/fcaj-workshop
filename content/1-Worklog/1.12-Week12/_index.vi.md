---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Tích hợp TV3 với dữ liệu AWS INT thật và đưa ứng dụng lên môi trường HTTPS.
* Bổ sung đủ năm điểm thời tiết cấu hình trong DynamoDB, thuộc bốn tỉnh.
* Kiểm thử API, giao diện, bảo mật S3 và chuẩn bị kịch bản quay video.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xác nhận AWS CLI đang dùng IAM user riêng, không dùng root cho thao tác triển khai.<br>- Kiểm tra trạng thái các stack INT, tên bảng Configuration/RegionalInsights và sự tồn tại của dữ liệu briefing. | 14/12/2026 | 14/12/2026 |  |
| 3 | - Sửa adapter để đọc Configuration theo `REGIONS / REGION#<weatherRegionId>` và RegionalInsights theo `REGION#<weatherRegionId> / BRIEFING#LATEST`.<br>- Chuẩn hóa các trường giá, thời tiết, forecast theo giờ, advice, verification và water balance.<br>- Thêm kiểm thử cho adapter và schema dữ liệu thật. | 15/12/2026 | 15/12/2026 |  |
| 4 | - Deploy BackendApi lên stack `agripulse-int-application` với hai bảng INT.<br>- Mở rộng bộ chọn trên giao diện từ hai vùng đại diện thành năm điểm: Buôn Ma Thuột, Buôn Hồ, Gia Nghĩa, Di Linh và Pleiku.<br>- Build frontend với ApiUrl, upload lên S3 private và invalidate CloudFront. | 16/12/2026 | 16/12/2026 |  |
| 5 | - Gọi API cho cả năm điểm và đối chiếu tên vùng, giá, thời tiết, trạng thái FRESH, verification và water balance.<br>- Xác minh website HTTPS hoạt động và truy cập trực tiếp S3 trả về 403.<br>- Thử đổi điểm thời tiết trên giao diện đã deploy. | 17/12/2026 | 17/12/2026 |  |
| 6 | - Điều chỉnh Backend API chỉ trả tối đa sáu mốc forecast có `validTime` trong tương lai, sắp xếp tăng dần và bỏ mốc quá khứ/không hợp lệ.<br>- Bổ sung unit test; chạy backend tests, frontend lint/build và SAM validate/build.<br>- Deploy bản cập nhật Lambda lên INT và kiểm tra response live cho cả năm điểm. | 18/12/2026 | 18/12/2026 |  |
| 7 | - Đối chiếu số liệu dự báo Pleiku trên API và giao diện; xác nhận lượng mưa/xác suất 0 xuất phát từ dữ liệu Open-Meteo tại các mốc đã xem, không phải giá trị frontend tự đặt.<br>- Soạn storyboard video ngắn, nêu giới hạn dự báo theo điểm đại diện và cách trình bày dữ liệu thực tế. | 19/12/2026 | 19/12/2026 |  |

### Kết quả đạt được tuần 12:

* Tích hợp và deploy TV3 lên INT; API hoạt động với dữ liệu thật từ DynamoDB.
* Website cho phép chọn đủ năm điểm thời tiết thuộc bốn tỉnh; API trả dữ liệu đúng theo từng điểm.
* Xác nhận CloudFront phục vụ HTTPS và bucket S3 không cho truy cập trực tiếp.
* API dự báo đã lọc sáu mốc tương lai; kiểm thử cho thấy không còn trả các giờ forecast đã qua.
* Hoàn thiện nội dung/kịch bản quay video, giải thích rõ số liệu 0 và giới hạn của dự báo.

