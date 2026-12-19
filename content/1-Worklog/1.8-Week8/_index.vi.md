---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu cơ chế mở rộng và thu hẹp tài nguyên tính toán trên AWS.
* Nắm được vai trò của EC2 Launch Template và Auto Scaling Group.
* Thực hành cấu hình EC2 Auto Scaling để quản lý số lượng EC2 Instance tự động.
* Tìm hiểu cách tích hợp Application Load Balancer với EC2 Auto Scaling.
* Kiểm tra khả năng tự động mở rộng và thu hẹp hệ thống dựa trên chính sách Scaling và CloudWatch Metrics.
* Hiểu cách xây dựng kiến trúc ứng dụng có khả năng đáp ứng sự thay đổi về tải truy cập.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Bắt đầu workshop Scaling Applications with EC2 Auto Scaling.<br>- Tìm hiểu tổng quan EC2 Auto Scaling, các thành phần Launch Template, Auto Scaling Group và Scaling Policy.<br>- Ôn tập kiến thức EC2, AMI, Instance Type, Security Group và các thành phần mạng trong VPC. | 16/11/2026   | 16/11/2026      | [Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 3   | - Thực hành tạo Launch Template để định nghĩa cấu hình EC2 Instance.<br>- Tìm hiểu cách lựa chọn AMI, Instance Type, Key Pair, Security Group và User Data.<br>- Tạo Auto Scaling Group, cấu hình VPC, Subnet, Desired Capacity, Minimum Capacity và Maximum Capacity. | 17/11/2026   | 17/11/2026      | [Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4   | - Tiếp tục cấu hình Auto Scaling Group.<br>- Tìm hiểu cách tích hợp Application Load Balancer (ALB), Target Group và Health Check.<br>- Kiểm tra quá trình đăng ký EC2 Instance vào Target Group và phân phối lưu lượng truy cập đến các Instance đang hoạt động. | 18/11/2026   | 18/11/2026      | [Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 5   | - Thực hành cấu hình Scaling Policy dựa trên CloudWatch Metrics.<br>- Tìm hiểu Target Tracking Scaling Policy và các thông số như Average CPU Utilization, Desired Capacity, Cooldown và Instance Warmup.<br>- Kiểm tra khả năng tự động tăng số lượng EC2 Instance khi tải hệ thống tăng. | 19/11/2026   | 19/11/2026      | [Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 6   | - Tiếp tục kiểm tra hoạt động của EC2 Auto Scaling.<br>- Theo dõi CloudWatch Metrics, kiểm tra quá trình tự động thu hẹp số lượng Instance khi tải giảm và trạng thái của Auto Scaling Group.<br>- Tổng hợp kiến thức về High Availability, Elasticity và thực hiện Clean Up Resources theo hướng dẫn workshop. | 20/11/2026   | 20/11/2026      | [Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com/) |


### Kết quả đạt được tuần 8:

* Hoàn thành workshop Scaling Applications with EC2 Auto Scaling.
* Hiểu vai trò của Launch Template và Auto Scaling Group trong quản lý EC2 Instance.
* Biết cách cấu hình Desired, Minimum và Maximum Capacity.
* Nắm được cách tích hợp Application Load Balancer với Auto Scaling Group.
* Hiểu và thực hành Scaling Policy dựa trên CloudWatch Metrics.
* Nắm được cơ chế tự động mở rộng, thu hẹp tài nguyên nhằm đáp ứng tải truy cập của ứng dụng.


