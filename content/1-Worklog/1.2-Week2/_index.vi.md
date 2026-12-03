---
title: "Worklog Tuần 2"
date: 05/10/2026
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 2:

* Hoàn thành workshop AWS IAM, tập trung vào IAM User, Group, Policy, Role và cơ chế Switch Role.
* Thực hành phân quyền để một IAM User có thể chuyển sang một IAM Role với quyền hạn khác.
* Tìm hiểu và chuẩn bị môi trường mạng AWS theo bài Amazon VPC.
* Tạo các thành phần mạng cơ bản, bao gồm VPC, Subnet, Internet Gateway, Route Table và Security Group.
* Bật VPC Flow Logs để phục vụ việc theo dõi và giám sát lưu lượng mạng.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu tổng quan AWS IAM.<br>- Nghiên cứu các thành phần IAM User, IAM Group, IAM Policy và IAM Role.<br>- **Thực hành**: Tạo Admin Group, Admin User và đăng nhập AWS Management Console bằng Admin User.                                                                                             | 05/10/2026   | 05/10/2026      | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 3   | **Thực hành**:<br>- Tạo IAM Role AdminRole và IAM User OperatorUser.<br>- Tìm hiểu sự khác nhau giữa quyền được gán trực tiếp cho IAM User và quyền được cấp thông qua IAM Role.                                           | 06/10/2026   | 06/10/2026      | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 4   | **Thực hành**:<br>- Sử dụng chức năng Switch Role: tạo Inline Policy AllowSwitchAdminPolicy cho OperatorUser, cấp quyền sts:AssumeRole đối với AdminRole.<br>- Đăng nhập AWS Console bằng OperatorUser, thực hiện Switch Role sang AdminRole, kiểm tra quyền AdministratorAccess và thực hành Switch back.  | 07/10/2026   | 07/10/2026      | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 5   | **Thực hành**: Bắt đầu phần Preparation của bài Amazon VPC:<br>- Tạo VPC với IPv4 CIDR 10.10.0.0/16, cấu hình DNS resolution và DNS hostnames.<br>- Tạo các Subnet Public và Private trên hai Availability Zone: ap-southeast-1a và ap-southeast-1b.                  | 08/10/2026   | 08/10/2026      | [Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/) |
| 6   | **Thực hành**: Tiếp tục hoàn thành VPC Preparation:<br>- Tạo và gắn Internet Gateway, cấu hình Route Table và liên kết Subnet, tạo Security Group với các quy tắc truy cập cần thiết, bật VPC Flow Logs để theo dõi lưu lượng mạng.<br>- Kiểm tra lại các thành phần trong VPC Resource Map.                                                                                        | 09/10/2026   | 09/10/2026      | [Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/) |


### Kết quả đạt được tuần 3:

* AWS IAM

  * Hoàn thành workshop AWS IAM và các bước tạo IAM Group, IAM User, IAM Role.
  * Tạo được mô hình phân quyền gồm AdminRole và OperatorUser.
  * Hiểu cách sử dụng Inline Policy để cấp quyền sts:AssumeRole cho IAM User.
  * Thực hiện quy trình đăng nhập AWS Console bằng OperatorUser và chuyển sang AdminRole.
  * Hiểu cơ chế cấp quyền tạm thời thông qua IAM Role và lợi ích bảo mật của Switch Role.
  * Nắm được cách chuyển trở lại quyền truy cập ban đầu sau khi hoàn thành công việc với Role được Assume.

* Amazon VPC – Preparation

  * Hoàn thành phần Preparation của workshop Amazon VPC.
  * Tạo VPC và cấu hình dải địa chỉ IPv4 CIDR.
  * Tạo cấu trúc Subnet gồm 2 public subnet và 2 private subnet.
  * Cấu hình Internet Gateway và Route Table để chuẩn bị kết nối mạng.
  * Tạo Security Group để kiểm soát lưu lượng truy cập vào và ra khỏi tài nguyên.
  * Bật VPC Flow Logs để hỗ trợ giám sát và phân tích lưu lượng mạng.
  * Nắm được cấu trúc mạng cơ bản và mối liên hệ giữa các thành phần trong Amazon VPC.

