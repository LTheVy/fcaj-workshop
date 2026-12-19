---
title : "Thu thập và lưu trữ dữ liệu (TV1)"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

#### Giới thiệu phân hệ TV1 (`DataCollector`)

Phân hệ **Data Collection & Storage** (nhánh `feature/tv1-data-collection`, thư mục `data-collection/`) do TV1 phát triển, chịu trách nhiệm thu thập định kỳ dữ liệu thời tiết (hiện tại, dự báo 7 ngày, lịch sử tái phân tích ERA5 và dữ liệu đối chiếu dự báo 24/48/72 giờ) từ **Open-Meteo** cũng như giá cà phê Robusta nội địa từ **Chocaphe.vn** (hoặc nhập từ tệp CSV đã kiểm chứng).

Tất cả bản ghi được kiểm tra cấu trúc, chuẩn hóa đơn vị đo và lưu vào bảng Amazon DynamoDB `SourceData` (`agripulse-<env>-source-data`) với cơ chế chống ghi đè dữ liệu mới bằng dữ liệu cũ, ghi nhận trạng thái `HEALTH` và phát sự kiện thay đổi qua **DynamoDB Streams (`NEW_IMAGE`)** cho phân hệ TV2.

#### Nội dung

1. [Mô hình dữ liệu SourceData và chuẩn hóa](5.3.1-data-model/)
2. [Chạy thử và kiểm thử cục bộ](5.3.2-local-test/)
3. [Triển khai DataCollector Stack lên AWS](5.3.3-deploy-collector/)
4. [Kích hoạt lịch thu thập và giám sát Heartbeat](5.3.4-schedule-monitoring/)
