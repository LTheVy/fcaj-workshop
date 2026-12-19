---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu tổng quan Amazon Relational Database Service (RDS) và vai trò của dịch vụ cơ sở dữ liệu quan hệ trên AWS.
* Thực hành chuẩn bị hạ tầng mạng và bảo mật để triển khai RDS trong Amazon VPC.
* Tạo và cấu hình RDS Database Instance sử dụng MySQL.
* Kết nối Amazon EC2 với RDS để truy vấn và quản lý dữ liệu.
* Triển khai ứng dụng Web sử dụng RDS làm hệ quản trị cơ sở dữ liệu.
* Tìm hiểu và thực hành Backup, Snapshot và Restore Database.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Bắt đầu workshop Database Essentials with Amazon RDS.<br>- Tìm hiểu tổng quan Amazon RDS, các Database Engine được hỗ trợ và lợi ích của dịch vụ Managed Database.<br>- Thực hiện phần Prerequisite: tạo VPC với Public Subnet và Private Subnet trên hai Availability Zone. | 02/11/2026   | 02/11/2026      | [Database Essentials with Amazon Relational Database Service (RDS)](https://000005.awsfcaj.com/) |
| 3   | - Tiếp tục chuẩn bị môi trường triển khai RDS.<br>- Tạo Security Group cho EC2 và RDS, cấu hình quy tắc truy cập giữa hai thành phần.<br>- Tạo DB Subnet Group, lựa chọn các Private Subnet thuộc hai Availability Zone để triển khai cơ sở dữ liệu. | 03/11/2026   | 03/11/2026      | [Database Essentials with Amazon Relational Database Service (RDS)](https://000005.awsfcaj.com/) |
| 4   | - Thực hành tạo Amazon RDS Database Instance sử dụng MySQL.<br>- Tìm hiểu các thông số cấu hình như Database Engine, DB Instance Class, Storage, VPC, DB Subnet Group và Security Group.<br>- Kiểm tra trạng thái Database Instance, Endpoint, Port và các thông tin kết nối. | 04/11/2026   | 04/11/2026      | [Database Essentials with Amazon Relational Database Service (RDS)](https://000005.awsfcaj.com/) |
| 5   | - Khởi chạy Amazon EC2 Instance sử dụng Amazon Linux 2023 trong Public Subnet.<br>- Kết nối EC2 thông qua SSH, cài đặt Git và MySQL Client.<br>- Kết nối từ EC2 đến RDS bằng Endpoint, thực hành các câu lệnh SQL để tạo Database, Table, thêm dữ liệu và truy vấn dữ liệu.<br>- Tiếp tục triển khai ứng dụng Web Node.js kết nối với RDS. | 05/11/2026   | 05/11/2026      | [Database Essentials with Amazon Relational Database Service (RDS)](https://000005.awsfcaj.com/) |
| 6   | - Thực hành quản lý dữ liệu và bảo vệ Database.<br>- Tìm hiểu Automated Backup, Manual Snapshot và thực hiện Restore Database từ Snapshot sang một DB Instance mới.<br>- Kiểm tra trạng thái Database sau khi khôi phục, tổng hợp kiến thức và thực hiện Clean Up Resources theo hướng dẫn workshop. | 06/11/2026   | 06/11/2026      | [Database Essentials with Amazon Relational Database Service (RDS)](https://000005.awsfcaj.com/) |


### Kết quả đạt được tuần 6:

* Hoàn thành workshop Database Essentials with Amazon RDS.
* Hiểu cách triển khai RDS trong VPC với DB Subnet Group và Security Group.
* Biết cách tạo, cấu hình và kết nối MySQL Database Instance.
* Thực hành kết nối EC2 với RDS, thao tác dữ liệu bằng SQL và triển khai ứng dụng Web sử dụng RDS.
* Nắm được cơ chế Backup, Snapshot và Restore để bảo vệ, khôi phục dữ liệu.


