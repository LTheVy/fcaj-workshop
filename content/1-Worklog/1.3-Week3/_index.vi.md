---
title: "Worklog Tuần 3"
date: 12/10/2026
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Hoàn thành workshop Networking Essentials with Amazon Virtual Private Cloud.
* Hiểu cách triển khai và quản lý hạ tầng mạng trên AWS.
* Thực hành cấu hình định tuyến, kết nối Internet và kiểm soát lưu lượng mạng.
* Kiểm tra khả năng kết nối giữa các thành phần trong VPC.
* Tìm hiểu nội dung Firewall in VPC trong workshop Compute Essentials with Amazon EC2.
* Nghiên cứu các thành phần bảo mật mạng liên quan đến EC2 và cách kiểm soát lưu lượng truy cập.
* Đọc và tìm hiểu các kiến thức nền tảng về Amazon EC2 để chuẩn bị cho workshop tiếp theo.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Ôn tập cấu trúc VPC đã tạo trong tuần 2.<br>- Kiểm tra VPC, Public Subnet, Private Subnet, Availability Zone, Internet Gateway, Route Table và Security Group.<br>- Tìm hiểu cơ chế định tuyến giữa các thành phần mạng.                                                                                             | 12/10/2026   | 12/10/2026      |  |
| 3   | Tiếp tục workshop Amazon VPC:<br>- Thực hành cấu hình kết nối Internet cho Public Subnet và tìm hiểu cơ chế truy cập Internet từ Private Subnet thông qua NAT Gateway.<br>- Kiểm tra các Route Table và quy tắc định tuyến liên quan.                                            | 13/10/2026   | 13/10/2026      |  |
| 4   | - Thực hiện các nội dung tiếp theo của workshop VPC liên quan đến kết nối mạng và VPN.<br>- Tìm hiểu cách thiết lập kết nối giữa các mạng, kiểm tra luồng truy cập và sử dụng VPC Flow Logs để hỗ trợ phân tích, xử lý sự cố mạng. | 14/10/2026   | 14/10/2026      |  |
| 5   | - Hoàn thành workshop Amazon VPC.<br>- Kiểm tra lại các thành phần mạng, cấu hình định tuyến, Security Group và khả năng kết nối.<br>- Tổng hợp kiến thức về VPC, Subnet, Internet Gateway, NAT Gateway và các thành phần liên quan.                  | 15/10/2026   | 15/10/2026      |  |
| 6   | - Tìm hiểu workshop Compute Essentials with Amazon EC2.<br>- Tập trung tìm hiểu cơ chế kiểm soát lưu lượng mạng, Security Group, Network ACL và mối quan hệ giữa các thành phần bảo mật mạng trong VPC.<br>- Tìm hiểu tài liệu và nghiên cứu các kiến thức nền tảng về Amazon EC2: EC2 Instance, AMI, Instance Type, EBS, Key Pair, phương thức kết nối SSH/RDP.<br>- Tìm hiểu các bước cơ bản khi triển khai máy chủ EC2 để chuẩn bị cho workshop tiếp theo.                                                                                        | 16/10/2026   | 16/10/2026      |  |


### Kết quả đạt được tuần 3:

* Amazon VPC

  * Hoàn thành workshop Networking Essentials with Amazon Virtual Private Cloud (VPC).
  * Hiểu cấu trúc và vai trò của VPC trong kiến trúc mạng AWS.
  * Nắm được cách tổ chức Public Subnet và Private Subnet trên nhiều Availability Zone.
  * Hiểu cách sử dụng Internet Gateway để cung cấp kết nối Internet cho Public Subnet.
  * Tìm hiểu và thực hành cấu hình NAT Gateway để hỗ trợ tài nguyên trong Private Subnet truy cập Internet theo chiều outbound.
  * Hiểu vai trò của Route Table trong việc điều hướng lưu lượng mạng.
  * Nắm được cách sử dụng Security Group để kiểm soát lưu lượng truy cập đến tài nguyên.
  * Tìm hiểu cơ chế kết nối VPN và vai trò của VPC Flow Logs trong giám sát, phân tích lưu lượng mạng.

* Amazon EC2

  * Đọc và tìm hiểu Firewall in VPC trong workshop Compute Essentials with Amazon EC2.
  * Hiểu vai trò của Security Group trong việc kiểm soát lưu lượng Inbound và Outbound của EC2 Instance.
  * Tìm hiểu Network ACL và cách sử dụng Network ACL để kiểm soát lưu lượng ở cấp độ Subnet.
  * Phân biệt cơ chế hoạt động giữa Security Group và Network ACL, bao gồm trạng thái Stateful và Stateless, cùng với cách áp dụng các quy tắc Allow/Deny.
  * Tìm hiểu cách các quy tắc firewall ảnh hưởng đến khả năng kết nối và truy cập EC2 Instance.
  * Nghiên cứu các giao thức và cổng mạng thường sử dụng khi kết nối đến máy chủ: SSH (TCP/22) cho Linux và RDP (TCP/3389) cho Windows.
  * Đọc trước kiến thức về Amazon EC2, bao gồm Instance, AMI, Instance Type, EBS Volume và Key Pair.
  * Tìm hiểu các phương thức kết nối và quản trị EC2 Instance thông qua SSH và RDP.

