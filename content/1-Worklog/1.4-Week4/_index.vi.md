---
title: "Worklog Tuần 4"
date: 19/10/2026
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Hoàn thành workshop Compute Essentials with Amazon Elastic Compute Cloud (EC2).
* Thực hành khởi chạy, cấu hình và kết nối đến EC2 Instance trên hai hệ điều hành Windows và Linux.
* Tìm hiểu các thao tác quản trị EC2 cơ bản như thay đổi Instance Type, quản lý EBS Snapshot và tạo Custom AMI.
* Tìm hiểu cách triển khai ứng dụng Web trên EC2 Linux và Windows.
* Hoàn thành workshop Instance Profiling with IAM Roles for EC2.
* Hiểu cách cấp quyền cho ứng dụng chạy trên EC2 truy cập các dịch vụ AWS thông qua IAM Role.
* Phân biệt phương pháp sử dụng Access Key/Secret Access Key với phương pháp sử dụng IAM Role.
* Thực hành cấp quyền cho EC2 Instance truy cập Amazon S3 bằng IAM Role và kiểm tra cơ chế cấp thông tin xác thực tạm thời. 

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Thực hành khởi chạy Microsoft Windows Server 2025 Instance trên Amazon EC2.<br>-  Tìm hiểu cách lựa chọn AMI, Instance Type.<br>- Tạo Key Pair và cấu hình Network Settings, Security Group.<br>-  Kết nối đến Windows Instance bằng Remote Desktop Protocol (RDP).<br>-  Tìm hiểu cách lấy và giải mã Administrator Password bằng Key Pair.                                                                                             | 19/10/2026   | 19/10/2026      | [Compute Essentials with Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/) |
| 3   |  - Thực hành khởi chạy Amazon Linux 2023 Instance.<br>-  Cấu hình Instance, Key Pair và Security Group.<br>-  Tìm hiểu cách kết nối từ máy tính cá nhân đến Linux Instance bằng SSH thông qua MobaXterm hoặc PuTTY.<br>-  Tìm hiểu cách sử dụng Public IPv4 và tài khoản mặc định ec2-user khi kết nối.                                           | 20/10/2026   | 20/10/2026      | [Compute Essentials with Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/) |
| 4   | Tìm hiểu và thực hành các thao tác quản trị Amazon EC2 cơ bản:<br>- Thay đổi Instance Type<br>-  Tạo và quản lý EBS Snapshot.<br>- Tạo Custom AMI và khởi chạy Instance từ Custom AMI.<br>Tìm hiểu các phương pháp khôi phục quyền truy cập khi gặp sự cố với Key Pair trên Windows và Linux Instance. | 21/10/2026   | 21/10/2026      | [Compute Essentials with Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/) |
| 5   | - Tìm hiểu quy trình triển khai ứng dụng AWS User Management trên EC2.<br>- Nghiên cứu môi trường Linux với LAMP, MySQL, phpMyAdmin và Node.js. <br>- Tìm hiểu môi trường Windows với XAMPP và Node.js.<br>- Tìm hiểu các bước cài đặt môi trường chạy ứng dụng, cấu hình cơ sở dữ liệu và triển khai ứng dụng Node.js trên EC2. | 22/10/2026   | 22/10/2026      | [Compute Essentials with Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/) |
| 6   | - Thực hiện workshop Instance Profiling with IAM Roles for EC2.<br>- Chuẩn bị EC2 Instance và S3 Bucket.<br>- Tìm hiểu cách tạo IAM User và Access Key để ứng dụng truy cập S3.<br>- Tạo IAM Role EC2RoleS3Upload, gán policy cho phép truy cập S3, liên kết Role với EC2 Instance và kiểm tra khả năng upload file lên S3 bằng Python Boto3.<br>- So sánh hai phương pháp xác thực và tìm hiểu cơ chế cấp Temporary Security Credentials thông qua AWS STS. | 23/10/2026   | 23/10/2026      | [Instance Profiling with IAM Roles for EC2](https://000048.awsfcaj.com/) |


### Kết quả đạt được tuần 4:

* Amazon EC2:

  * Hoàn thành workshop Compute Essentials with Amazon EC2.
  * Nắm được quy trình khởi chạy và kết nối EC2 Instance trên Windows Server 2025 và Amazon Linux 2023 thông qua RDP và SSH.
  * Tìm hiểu các thao tác quản trị EC2: thay đổi Instance Type, quản lý EBS Snapshot và tạo Custom AMI.
  * Nắm được kiến thức cơ bản về triển khai ứng dụng Web trên EC2 Linux và Windows.

* IAM Roles for EC2:

  * Hoàn thành workshop Instance Profiling with IAM Roles for EC2.
  * Hiểu cách sử dụng IAM User và Access Key để ứng dụng truy cập Amazon S3.
  * Thực hành cấp quyền cho EC2 Instance thông qua IAM Role và upload file lên S3 bằng Python Boto3.
  * Hiểu cơ chế Temporary Security Credentials thông qua EC2 Instance Profile và AWS STS.
  * Nắm được lợi ích bảo mật của IAM Role so với việc lưu Access Key và Secret Access Key trực tiếp trong mã nguồn.

