---
title: "Demo, kết quả và bài học kinh nghiệm"
date: 2026-12-19
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

### 5.11.1. Tổng quan

Phần này trình bày cách kiểm chứng hoạt động của AgriPulse sau khi tích hợp bốn phân hệ trên môi trường AWS INT tại Singapore (ap-southeast-1).

Phần demo tập trung vào khả năng vận hành xuyên suốt của hệ thống, từ thu thập dữ liệu, phân tích, cung cấp thông tin trên Dashboard đến gửi thông báo qua email.

Các mục tiêu kiểm chứng bao gồm:

* Khả năng thu thập và cập nhật dữ liệu tự động.
* Khả năng trao đổi dữ liệu giữa các phân hệ.
* Khả năng phân tích dữ liệu và tạo bản tin.
* Khả năng cung cấp thông tin thông qua Web Dashboard và API.
* Khả năng gửi thông báo khi sự kiện đáp ứng điều kiện.
* Khả năng giám sát và phát hiện lỗi trong quá trình vận hành.

### 5.11.2. Demo sản phẩm

#### Truy cập AgriPulse Dashboard

Người dùng có thể truy cập ứng dụng thông qua Amazon CloudFront mà không cần cài đặt phần mềm bổ sung.

Dashboard đóng vai trò là giao diện cung cấp thông tin cho người dùng cuối, giúp người dùng tiếp cận dữ liệu giá cà phê, thời tiết và các kết quả phân tích của hệ thống.

Đường dẫn Dashboard trực tuyến: [https://d2escos1j99vfn.cloudfront.net/](https://d2escos1j99vfn.cloudfront.net/)

Video Demo trên YouTube: [https://www.youtube.com/watch?v=zPE-Jdbjm0k](https://www.youtube.com/watch?v=zPE-Jdbjm0k)

{{< youtube zPE-Jdbjm0k >}}

![Giao diện tổng quan AgriPulse Dashboard trên môi trường INT](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png "Giao diện tổng quan AgriPulse Dashboard trên môi trường INT (Hình 5.55)")

#### Luồng demo hệ thống

Quá trình Demo được chia thành hai luồng nghiệp vụ chính:

* Luồng 1 - Từ nguồn dữ liệu đến Dashboard: Nguồn dữ liệu bên ngoài (giá cà phê và thời tiết) -> TV1 Data Collection & Storage (thu thập, chuẩn hóa và lưu trữ) -> TV2 Analytics (phân tích và tạo dữ liệu đầu ra) -> TV3 Web & API (truy xuất và cung cấp dữ liệu) -> AgriPulse Dashboard.
* Luồng 2 - Từ sự kiện đủ điều kiện đến email: TV2 Kết quả phân tích (sự kiện đáp ứng điều kiện thông báo) -> TV4 Notification (tiếp nhận và xử lý yêu cầu gửi) -> Amazon SES -> Email người dùng.

<!-- TODO: Thêm sơ đồ luồng nghiệp vụ trình diễn hệ thống AgriPulse (Hình 5.56) tại đây -->

### 5.11.3. Minh chứng hoạt động của từng phân hệ

#### 1. TV1 - Data Collection & Storage

Thực hiện kiểm tra các tác vụ thu thập dữ liệu và đối chiếu kết quả được lưu trữ trong Amazon DynamoDB.

Các nội dung kiểm chứng:

* EventBridge Scheduler kích hoạt tác vụ theo lịch.
* AWS Lambda thực hiện thu thập và chuẩn hóa dữ liệu.
* Dữ liệu được ghi vào bảng SourceData.
* Các bản ghi chứa đầy đủ thông tin theo Data Contract.
* CloudWatch Logs ghi nhận quá trình xử lý.

Kết quả mong đợi: Dữ liệu giá cà phê và thời tiết được cập nhật tự động, đáp ứng đầu vào cho phân hệ Analytics.

![Dữ liệu thu thập được lưu trong bảng SourceData](/images/5-Workshop/5.3-Data-collection/dynamodb-source-items.png "Dữ liệu thu thập được lưu trong bảng SourceData (Hình 5.57)")

#### 2. TV2 - Analytics

Kiểm tra khả năng tiếp nhận dữ liệu từ TV1, thực hiện phân tích và lưu trữ kết quả đầu ra.

Các nội dung kiểm chứng:

* DynamoDB Streams và Lambda Event Source Mapping hoạt động.
* Lambda xử lý dữ liệu đầu vào.
* Các tác vụ phân tích định kỳ được kích hoạt.
* Kết quả phân tích được lưu trữ trong DynamoDB.
* Dữ liệu đầu ra có thể được sử dụng bởi TV3 và TV4.

Kết quả mong đợi: Phân hệ Analytics tạo được kết quả phân tích phù hợp với dữ liệu nguồn và cung cấp đầu ra cho các phân hệ liên quan.

![Kết quả phân tích lưu trong bảng RegionalInsights](/images/5-Workshop/5.4-Analytics/regional-insights-items.png "Kết quả phân tích lưu trong bảng RegionalInsights (Hình 5.58a)")

![Kết quả gọi rebuild phân tích thủ công](/images/5-Workshop/5.4-Analytics/invoke-rebuild-output.png "Kết quả gọi rebuild phân tích thủ công (Hình 5.58b)")

#### 3. TV3 - Web & API

Kiểm tra khả năng truy xuất dữ liệu thông qua Amazon API Gateway và hiển thị thông tin trên Dashboard.

Các nội dung kiểm chứng:

* HTTP API tiếp nhận yêu cầu từ ứng dụng.
* Lambda truy xuất dữ liệu tương ứng từ DynamoDB.
* API trả về dữ liệu với cấu trúc phù hợp.
* Dashboard hiển thị thông tin nhận được.
* Amazon CloudFront phân phối tài nguyên giao diện.

Kết quả mong đợi: Người dùng có thể truy cập Dashboard và xem thông tin được cung cấp từ các phân hệ xử lý dữ liệu.

![Kết quả phản hồi HTTP API](/images/5-Workshop/5.5-Web-API/api-curl-test.png "Kết quả phản hồi HTTP API (Hình 5.59)")

![Dữ liệu hiển thị trên AgriPulse Dashboard - Thời tiết và Khuyến nghị](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-2.png "Dữ liệu hiển thị trên AgriPulse Dashboard - Thời tiết và Khuyến nghị (Hình 5.60a)")

![Dữ liệu hiển thị trên AgriPulse Dashboard - Chi tiết Canh tác](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-3.png "Dữ liệu hiển thị trên AgriPulse Dashboard - Chi tiết Canh tác (Hình 5.60b)")

#### 4. TV4 - Notification

Kiểm tra quá trình xử lý yêu cầu gửi thông báo khi sự kiện đáp ứng điều kiện nghiệp vụ.

Các nội dung kiểm chứng:

* Yêu cầu gửi thông báo được tiếp nhận.
* Lambda xử lý nội dung và thông tin người nhận.
* Amazon SES tiếp nhận yêu cầu gửi email.
* Người nhận nhận được email tương ứng.
* Trạng thái xử lý được ghi nhận phục vụ theo dõi.

Kết quả mong đợi: Email được gửi đến đối tượng nhận phù hợp, với nội dung tương ứng với sự kiện được xử lý.

![Bản ghi gửi thông báo trạng thái SENT kèm sesMessageId](/images/5-Workshop/5.6-Notification/smoke-dedup-sent.png "Bản ghi gửi thông báo trạng thái SENT kèm sesMessageId (Hình 5.61)")

### 5.11.4. Kiểm chứng hoạt động tích hợp End-to-End

Các kịch bản kiểm thử sau được sử dụng để đánh giá mức độ đáp ứng yêu cầu của hệ thống sau khi tích hợp.

| ID | Kịch bản kiểm thử | Tiêu chí thành công |
| --- | --- | --- |
| E2E-01 | Thu thập dữ liệu giá cà phê | Dữ liệu được lưu đúng cấu trúc |
| E2E-02 | Thu thập dữ liệu thời tiết | Dữ liệu được cập nhật thành công |
| E2E-03 | Tích hợp TV1 và TV2 | Dữ liệu mới được tiếp nhận và xử lý |
| E2E-04 | Tạo kết quả phân tích | Kết quả được lưu vào bảng đầu ra |
| E2E-05 | Truy xuất dữ liệu qua API | HTTP response và dữ liệu hợp lệ |
| E2E-06 | Hiển thị Dashboard | Thông tin phù hợp với dữ liệu lưu trữ |
| E2E-07 | Gửi thông báo | Người nhận nhận được email |
| E2E-08 | Kiểm tra dữ liệu trùng lặp | Không tạo tác động nghiệp vụ ngoài dự kiến |
| E2E-09 | Xử lý tác vụ thất bại | Lỗi được ghi nhận và xử lý theo cấu hình |
| E2E-10 | Giám sát hệ thống | Có thể truy vết quá trình xử lý |

Kết quả thực tế của từng kịch bản cần được ghi nhận sau quá trình kiểm thử, kèm theo ảnh chụp, nhật ký hoặc dữ liệu đối chứng tương ứng.

Không đánh dấu PASS chỉ dựa trên việc CloudFormation Stack đã được triển khai thành công.

### 5.11.5. Kết quả đạt được

Trong phạm vi kiến trúc và mã nguồn tích hợp, AgriPulse hình thành một hệ thống gồm bốn phân hệ có trách nhiệm rõ ràng, sử dụng các dịch vụ AWS được quản lý để hỗ trợ toàn bộ quá trình xử lý dữ liệu.

| Khía cạnh | Kết quả về thiết kế và triển khai mã nguồn |
| --- | --- |
| Data Collection & Storage | Xây dựng quy trình thu thập và lưu trữ dữ liệu theo lịch |
| Data Integration | Kết nối các phân hệ thông qua dữ liệu và sự kiện |
| Analytics | Xây dựng quy trình phân tích và tạo bản tin |
| Web & API | Cung cấp giao diện Dashboard và HTTP API |
| Notification | Xây dựng quy trình gửi thông báo qua email |
| Infrastructure | Khai báo hạ tầng bằng AWS SAM |
| Monitoring | Tích hợp cơ chế ghi nhật ký và giám sát |
| Cost Control | Xây dựng cơ sở dự toán và kiểm soát chi phí |

Kiến trúc này cho phép từng phân hệ đảm nhiệm một nhóm chức năng độc lập, đồng thời hỗ trợ tích hợp thành quy trình xử lý thống nhất.

Các kết quả vận hành thực tế cần được đối chiếu với minh chứng ở mục 5.11.3 và 5.11.4.

### 5.11.6. Thách thức kỹ thuật và bài học kinh nghiệm

#### 1. Thống nhất hợp đồng dữ liệu giữa các phân hệ

Việc phát triển song song bốn phân hệ đòi hỏi thống nhất cấu trúc dữ liệu, tên các thuộc tính, kiểu dữ liệu, khóa định danh và thời điểm cập nhật.

Bài học: Data Contract cần được xác định trước khi phát triển để giảm sự phụ thuộc giữa các thành viên và hạn chế sai lệch khi tích hợp.

#### 2. Quản lý phụ thuộc khi triển khai

Các phân hệ sử dụng tài nguyên hoặc dữ liệu do phân hệ khác cung cấp. Việc triển khai không đúng thứ tự hoặc cấu hình sai thông tin tham chiếu có thể làm gián đoạn quá trình xử lý.

Bài học: Cần xác định rõ tài nguyên dùng chung, thông số đầu vào, CloudFormation Outputs và thứ tự triển khai giữa các stack.

#### 3. Xử lý sự kiện bất đồng bộ

Trong kiến trúc hướng sự kiện, một sự kiện có thể được xử lý lại trong một số trường hợp, chẳng hạn như retry hoặc lỗi tạm thời.

Bài học: Cần kết hợp idempotency, retry và Dead-letter Queue tại những thành phần phù hợp để hạn chế tác động của sự kiện trùng lặp và hỗ trợ khôi phục khi có lỗi.

#### 4. Giám sát hệ thống phân tán

Việc một Lambda thực thi thành công không đảm bảo toàn bộ luồng nghiệp vụ đã hoàn thành. Lỗi có thể xuất hiện tại một thành phần phía sau.

Bài học: Cần theo dõi hệ thống theo luồng End-to-End, kết hợp CloudWatch Logs, Metrics và Alarms thay vì chỉ kiểm tra trạng thái của từng tài nguyên độc lập.

#### 5. Quản lý chi phí Serverless

Kiến trúc serverless không đồng nghĩa với việc hệ thống luôn miễn phí. Tần suất xử lý, số lượt truy cập, lượng dữ liệu và nhật ký đều ảnh hưởng đến chi phí vận hành.

Bài học: Việc dự toán và theo dõi chi phí cần được thực hiện xuyên suốt quá trình phát triển, triển khai và kiểm thử.

### 5.11.7. Hướng phát triển

Trong tương lai, AgriPulse có thể được hoàn thiện theo ba hướng:

* Nâng cao chất lượng dữ liệu: Hoàn thiện cơ chế đánh giá độ đầy đủ và tính nhất quán của dữ liệu từ các nguồn bên ngoài.
* Cải thiện khả năng vận hành: Mở rộng kiểm thử End-to-End, tự động hóa kiểm thử tích hợp và tăng khả năng truy vết sự kiện giữa các phân hệ.
* Cá nhân hóa thông tin: Mở rộng khả năng cung cấp bản tin và thông báo theo khu vực, nhu cầu và tùy chọn của người dùng.

Các nội dung trên là định hướng phát triển, không phải những tính năng được xác nhận đã hoàn thành.
