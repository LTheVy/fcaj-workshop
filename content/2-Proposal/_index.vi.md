---
title: "Proposal"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AgriPulse - Hệ thống theo dõi giá cà phê, phân tích thời tiết và hỗ trợ canh tác Robusta trên nền tảng AWS

* Chương trình: First Cloud AI Journey
* Quy mô nhóm: 4 thành viên
* Thời gian kế hoạch: 4 tuần
* Region: Asia Pacific (Singapore), ap-southeast-1
* Kiến trúc: Serverless, hướng sự kiện
* Repository: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
* Dashboard: [AgriPulse](https://d2escos1j99vfn.cloudfront.net/)

### 1. Bối cảnh và động lực

#### 1.1. Tổng quan dự án

Người trồng cà phê Robusta tại Tây Nguyên cần theo dõi giá thu mua, điều kiện thời tiết và thông tin chăm sóc cây theo thời điểm canh tác. Những thông tin này phân bố ở nhiều nguồn, khiến việc tra cứu, tổng hợp và theo dõi biến động đòi hỏi nhiều thao tác.

AgriPulse đề xuất một hệ thống tập trung thu thập và xử lý dữ liệu giá cà phê nội địa, dữ liệu khí tượng và kiến thức canh tác đã tuyển chọn. Hệ thống phân tích dữ liệu theo khu vực, cung cấp kết quả qua Web Dashboard và gửi email khi có sự kiện đáp ứng điều kiện cấu hình. Kiến trúc serverless hướng sự kiện trên AWS phù hợp với các tác vụ định kỳ và lưu lượng truy cập không liên tục, đồng thời giảm nhu cầu quản lý máy chủ.

Đây là sản phẩm thử nghiệm hỗ trợ tham khảo, không thay thế quan trắc tại vườn hoặc tư vấn chuyên gia nông học.

#### 1.2. Bài toán và mục tiêu

* Giá cà phê: thông tin giá thay đổi theo ngày và khu vực, cần chuẩn hóa, lưu lịch sử và xác định biến động.
* Thời tiết: dự báo theo giờ cần được tổng hợp thành thông tin thuận tiện cho việc lựa chọn thời điểm canh tác.
* Kiến thức chăm sóc: nội dung chuyên ngành cần được tổ chức theo mùa vụ và điều kiện phù hợp.
* Độ tin cậy và tự động hóa: dữ liệu thiếu, cũ hoặc lỗi nguồn có thể dẫn đến thông tin không phù hợp, nên quy trình cần có kiểm tra chất lượng, xử lý lỗi và giám sát.

Mục tiêu là tích hợp bốn phân hệ tự động trên AWS, giúp người trồng tra cứu thông tin theo khu vực từ một Dashboard thay vì phải tự tổng hợp nhiều nguồn. Hệ thống sử dụng mô hình trả phí theo mức sử dụng, hạ tầng dưới dạng mã và xử lý theo sự kiện để phù hợp quy mô thử nghiệm.

#### 1.3. Chức năng và tình huống sử dụng

| Nhóm nghiệp vụ | Phạm vi mục tiêu |
| --- | --- |
| Giá cà phê | Thu thập giá nội địa, lưu lịch sử, biến động, SMA7 và SMA30 khi đủ dữ liệu hợp lệ. |
| Thời tiết | Thu thập dữ liệu hiện tại, dự báo theo giờ và dữ liệu lịch sử từ Open-Meteo, kiểm soát thời điểm cập nhật. |
| Phân tích | Khung thời tiết phù hợp, tổng hợp mưa và ET0, nội dung chăm sóc theo quy tắc có nguồn tham chiếu. |
| Đánh giá dự báo | So sánh dự báo lịch sử với dữ liệu tham chiếu và công bố chỉ số khi đủ mẫu kiểm chứng. |
| Web và thông báo | Dashboard, HTTP API, bản tin và thông báo email theo cấu hình người nhận hợp lệ. |
| Vận hành | Triển khai bằng AWS SAM, logging, monitoring, retry, DLQ, kiểm soát chi phí và dọn dẹp tài nguyên. |

Người dùng chọn khu vực để xem giá, biến động, thông tin thời tiết và nội dung canh tác tham khảo. Khi một sự kiện đáp ứng điều kiện được cấu hình, hệ thống tạo yêu cầu thông báo email đến người nhận hợp lệ.

#### 1.4. Điều kiện thành công

* Dữ liệu nguồn được thu thập, chuẩn hóa, ghi nhận và xử lý xuyên suốt giữa bốn phân hệ.
* Dashboard truy xuất và hiển thị đúng dữ liệu API, thông báo tới đúng người nhận đủ điều kiện.
* Có thể triển khai lại dễ dàng, theo dõi lỗi và kiểm soát tài nguyên cùng chi phí.
* Mã nguồn, sơ đồ, minh chứng và tài liệu Workshop song ngữ đầy đủ để người khác hiểu và thực hành.

#### 1.5. Giả định và ràng buộc

* Người dùng mục tiêu là người trồng Robusta ở Tây Nguyên, với kịch bản thử nghiệm từ 20 đến 50 người dùng và 4 đến 10 người nhận email.
* Môi trường tích hợp triển khai tại Singapore, nguồn giá và thời tiết phụ thuộc kết nối, điều khoản khai thác và hạn mức nhà cung cấp.
* Dữ liệu và phân tích có giới hạn theo vùng, số mẫu và độ mới, không thay thế quan trắc tại vườn hoặc chuyên gia nông học.
* Ngân sách mục tiêu là 10 USD mỗi tháng ở cấp tài khoản.

### 2. Kiến trúc giải pháp và kế hoạch kỹ thuật

#### 2.1. Kiến trúc tổng thể

Bốn phân hệ được tổ chức thành các SAM stack có trách nhiệm riêng, tích hợp qua cấu hình và các giao diện dữ liệu, sự kiện. Môi trường tích hợp sử dụng Region Singapore, còn môi trường phát triển phục vụ thử nghiệm độc lập.

| Phân hệ | SAM template | Tài nguyên và trách nhiệm chính |
| --- | --- | --- |
| Thu thập và lưu trữ dữ liệu | data-collection/template.yaml | EventBridge Scheduler kích hoạt Lambda thu thập dữ liệu, chuẩn hóa và lưu SourceData trên DynamoDB. |
| Phân tích dữ liệu | analytics/template.yaml | Lambda xử lý sự kiện từ DynamoDB Streams và lịch phân tích, lưu cấu hình và kết quả vào Configuration, RegionalInsights, phát yêu cầu thông báo qua SQS. |
| Web và API | web-api/infrastructure/template.yaml | HTTP API, Lambda đọc dữ liệu, cùng S3 và CloudFront phân phối giao diện web. |
| Hệ thống thông báo | notification/template.yaml | SQS, Dead-letter Queue, Lambda gửi email, bảng Notifications và Amazon SES. |

Luồng dữ liệu đến Dashboard: nguồn giá và thời tiết -> Lambda thu thập được kích hoạt theo lịch -> DynamoDB SourceData -> DynamoDB Streams và Lambda phân tích -> RegionalInsights. Người dùng tải frontend qua CloudFront và S3, frontend gửi HTTP request đến API Gateway để Lambda đọc các bảng dữ liệu được cấp quyền và trả kết quả đã tính trước, giúp hạn chế việc phân tích lại khi người dùng mở trang.

Luồng sự kiện đến email: phân hệ phân tích xác định sự kiện cần thông báo, ghi kết quả và trạng thái xử lý theo mẫu Outbox -> SQS Notification Queue -> Lambda thông báo kiểm tra điều kiện người nhận, trạng thái phiên bản và chống trùng -> Amazon SES. DLQ, cơ chế retry và phục hồi xử lý giúp tăng độ tin cậy và hạn chế gửi trùng.

![Kiến trúc tổng thể AgriPulse trên AWS](/images/architecture/AgriPulse.png "Kiến trúc tổng thể AgriPulse trên AWS")

#### 2.2. Lựa chọn dịch vụ AWS

| Dịch vụ | Vai trò và lý do lựa chọn |
| --- | --- |
| AWS Lambda | Thực thi từng tác vụ khi có lịch, dữ liệu mới hoặc request, thay vì duy trì máy chủ liên tục. |
| Amazon EventBridge Scheduler | Quản lý các tác vụ định kỳ thu thập, phân tích và bản tin. |
| Amazon DynamoDB và Streams | Lưu dữ liệu truy xuất theo khóa và kích hoạt xử lý khi có thay đổi tại bảng nguồn hoặc cấu hình. |
| Amazon SQS và DLQ | Tách tiến trình phân tích khỏi gửi email, lưu thông điệp thất bại theo chính sách redrive. |
| Amazon API Gateway | Cung cấp HTTP API endpoint cho frontend kết nối Lambda truy xuất dữ liệu. |
| Amazon S3 và CloudFront | Lưu và phân phối frontend tĩnh qua HTTPS với bucket private và Origin Access Control. |
| Amazon SES | Gửi email theo người nhận và sự kiện đủ điều kiện. |
| AWS IAM | Giới hạn quyền theo chức năng của từng phân hệ. |
| Amazon CloudWatch | Quản lý logs, metrics và alarms phục vụ theo dõi nguồn dữ liệu, xử lý và hàng đợi. |
| AWS SAM và CloudFormation | Quản lý hạ tầng bằng mã, triển khai lại và dọn dẹp theo stack. |
| AWS Budgets và Amazon SNS | Cảnh báo chi phí và vận hành theo cấu hình. |

Kiến trúc không sử dụng các dịch vụ dưới đây vì chưa phù hợp với đặc thù tải và phạm vi thực tế của hệ thống:

* Amazon EC2: Tác vụ thu thập chạy theo lịch và phân tích chạy theo sự kiện với lưu lượng nhỏ, nên dùng AWS Lambda trả phí theo lượt thực thi sẽ tiết kiệm hơn việc duy trì máy chủ chạy liên tục.
* Amazon RDS: Dữ liệu giá cà phê, thời tiết, cấu hình và kết quả phân tích được truy xuất trực tiếp theo khóa PK/SK và kết hợp DynamoDB Streams, nên DynamoDB On-demand phù hợp hơn và tránh chi phí duy trì cụm cơ sở dữ liệu quan hệ.
* VPC riêng và NAT Gateway: Các hàm Lambda chỉ truy xuất API HTTPS công khai và gọi dịch vụ AWS qua IAM, không kết nối tài nguyên nội bộ trong mạng riêng nên không cần NAT Gateway gây phát sinh chi phí cố định theo giờ.
* Amazon Bedrock: Khuyến nghị canh tác hiện được tạo bằng Rule Engine dựa trên ngưỡng thời tiết và quy tắc đã rà soát để đảm bảo kết quả ổn định, dễ kiểm soát và không phát sinh chi phí suy luận mô hình.
* AWS IoT: Hệ thống lấy dữ liệu khí tượng theo khu vực qua API công khai ở quy mô thử nghiệm, chưa kết nối cảm biến vật lý tại vườn.

#### 2.3. Phương án triển khai

Sử dụng AWS SAM để khai báo và triển khai các stack riêng cho từng phân hệ. Các thành viên phát triển song song trên môi trường phát triển bằng Data Contract và fixture đã thống nhất, sau đó tích hợp theo output và parameter thực tế trên môi trường tích hợp. Mã nguồn và cấu hình được quản lý phiên bản trên GitHub, kiểm tra đầu ra từng phân hệ trước khi chạy xuyên suốt hai luồng.

#### 2.4. Bảo mật, độ tin cậy và giám sát

| Khía cạnh | Định hướng thiết kế |
| --- | --- |
| Truy cập | IAM theo quyền tối thiểu, không lưu cứng thông tin xác thực và không ghi dữ liệu nhạy cảm trong log. |
| Hạ tầng và dữ liệu | HTTPS, S3 private với OAC, mã hóa mặc định của dịch vụ. |
| Độ tin cậy | Retry có giới hạn, idempotency, Outbox và DLQ, kiểm tra dữ liệu cũ, message trùng và lỗi nguồn. |
| Giám sát | CloudWatch Logs, Metrics và Alarms cho pipeline và hàng đợi. |
| Hiệu năng và chi phí | Tính trước kết quả, Lambda theo sự kiện, theo dõi mức sử dụng và dọn dẹp tài nguyên không dùng. |

Các lựa chọn trên đáp ứng năm trụ cột AWS Well-Architected: Operational Excellence, Security, Reliability, Performance Efficiency và Cost Optimization.

### 3. Hoạt động và kết quả thực hiện

#### 3.1. Kế hoạch 4 tuần

| Giai đoạn | Hoạt động chính | Kết quả dự kiến |
| --- | --- | --- |
| Tuần 1 - Nghiên cứu và thiết kế | Khảo sát nguồn dữ liệu, yêu cầu, phân tích nghiệp vụ, thống nhất Data Contract, kiến trúc, IAM, phân công và fixture. | Proposal, sơ đồ sơ bộ, hợp đồng dữ liệu và kế hoạch nhóm. |
| Tuần 2 - Phát triển và DEV | Bốn thành viên phát triển, tạo SAM template, triển khai độc lập, kiểm thử đơn vị và chia sẻ thông số kết nối. | Bốn phân hệ DEV, dữ liệu mẫu và hướng dẫn ghép nối. |
| Tuần 3 - Tích hợp INT | Triển khai stack theo phụ thuộc, kết nối nguồn -> phân tích -> API/Dashboard và sự kiện -> email, kiểm lỗi, lịch chạy và độ mới. | Nhánh tích hợp, Dashboard INT và kết quả kiểm thử tích hợp. |
| Tuần 4 - Kiểm thử và hoàn thiện | Kiểm thử E2E, IAM, lỗi/retry/DLQ, hiệu năng và chi phí, hoàn thiện sơ đồ, Pricing Calculator, Workshop song ngữ, Demo và dọn dẹp tài nguyên. | Bộ minh chứng, tài liệu Workshop, dự toán và sản phẩm hoàn chỉnh. |

#### 3.2. Ngoài phạm vi

* Dự báo giá hoặc năng suất bằng học máy, tích hợp GenAI hoặc Bedrock, IoT, quản lý tài chính hoặc chẩn đoán sâu bệnh.
* Định lượng chính xác nước tưới, độ ẩm đất hoặc thay thế chuyên gia nông học.
* Đăng ký tài khoản công khai qua Cognito, đăng ký email tự do.
* Hạ tầng production quy mô lớn hoặc cam kết SLA, môi trường INT phục vụ thử nghiệm và đánh giá.

#### 3.3. Lộ trình đưa vào vận hành thử nghiệm

1. Chốt hợp đồng dữ liệu và hạ tầng DEV.
2. Triển khai Notification Base và Data Collection, cung cấp output và parameter cho phân hệ phân tích.
3. Tích hợp phân hệ phân tích cùng Web/API và Notification Worker theo phụ thuộc giữa các stack.
4. Bật lịch và thông báo có kiểm soát, kiểm thử E2E và giám sát.
5. Công bố Dashboard phục vụ Demo, lưu minh chứng trước khi dọn dẹp tài nguyên hết sử dụng.

### 4. Dự toán chi phí AWS theo dịch vụ

Dự toán áp dụng cho kịch bản 30 ngày tại vùng Asia Pacific Singapore với tải giả định 50.000 lượt gọi HTTP API và 1.000 lượt người nhận email mỗi tháng. Bảng dưới đây lấy từ kết quả AWS Pricing Calculator ngày 20/12/2026, tính trước ưu đãi và hạn mức Free Tier.

| Hạng mục | Khối lượng giả định mỗi tháng | Chi phí ước tính USD/tháng |
| --- | --- | ---: |
| Amazon CloudWatch | 15 alarm tiêu chuẩn $1,50, 20 custom metrics $6,00, 1 GB log ingest $0,70, 0,5 GB-Mo lưu log $0,015 | 8,2150 |
| Amazon CloudFront | 100.000 HTTPS requests $0,12, 5 GB truyền dữ liệu ra $0,60 | 0,7200 |
| AWS Lambda | 65.750 requests $0,0132, 25.478,125 GB-s compute $0,4246 | 0,4378 |
| Amazon DynamoDB | 1,2 triệu RRU $0,171, 0,2 triệu WRU $0,142, 1 GB-Mo lưu trữ $0,00 | 0,3130 |
| Amazon SQS | 300.000 request tính phí gồm polling, retry và DLQ | 0,1200 |
| Amazon SES | 1.000 lượt người nhận email | 0,1000 |
| Amazon API Gateway | 50.000 HTTP API requests | 0,0625 |
| Amazon S3 | 1 GB-Mo Standard $0,025, 1.000 PUT $0,005, 10.000 GET $0,004 | 0,0340 |
| Amazon EventBridge Scheduler | 4.770 lượt kích hoạt theo lịch | 0,0000 |
| Amazon SNS | 100 lượt publish và 100 thông báo email | 0,0000 |
| Tổng chi phí ước tính trước ưu đãi | 20 dòng sử dụng, chính xác $10,0023 | 10,00 |
| Chi phí lịch sử trên Calculator | Số liệu lịch sử trong bản xuất Calculator, chưa phải hóa đơn thực tế | 0,00 |

Cơ sở lượt chạy gồm 1.440 lượt thời tiết hiện tại, 240 lượt dự báo, 120 lượt giá cà phê, 60 lượt lịch sử và kiểm chứng, 2.880 lượt tick phân tích và 30 lượt bản tin ngày, tổng cộng 4.770 lượt theo lịch cùng 9.480 lượt xử lý sự kiện giả định từ Streams.

CloudWatch chiếm tỷ trọng lớn nhất với $8,22, khoảng 82% tổng chi phí, do chừa mức dự phòng 20 custom metrics đi kèm 15 alarm tiêu chuẩn. Chỉ tiêu chi phí lịch sử $0,00 trên Calculator không chứng minh hệ thống không phát sinh phí thực tế, vì chưa có báo cáo AWS Billing hoặc Cost Explorer tách riêng cho AgriPulse INT. Dự toán chưa bao gồm tài nguyên môi trường DEV, thuế và các đợt retry bất thường.

### 5. Thành viên dự án

| Thành viên | Phân hệ | Nhiệm vụ chính |
| --- | --- | --- |
| Thành viên 1 | Data Collection & Storage | Thu thập nguồn, chuẩn hóa, DynamoDB SourceData, Scheduler, Data Contract, giám sát nguồn, triển khai DEV và INT. |
| Thành viên 2 | Analytics | Phân tích, Configuration và RegionalInsights, dữ liệu đầu ra, sự kiện, Outbox và tích hợp. |
| Thành viên 3 | Web & API | HTTP API, Lambda backend, Dashboard, S3 và CloudFront, kiểm tra truy xuất. |
| Thành viên 4 | Notification | Queue và DLQ, worker, Amazon SES, xử lý gửi lỗi, gửi trùng và tổng hợp dự toán. |

Bốn thành viên phát triển độc lập, trao đổi về hợp đồng dữ liệu, cấu hình tích hợp và phối hợp kiểm thử.

### 6. Nguồn lực, ngân sách và rủi ro

#### 6.1. Nguồn lực và quản lý chi phí

| Nguồn lực | Kế hoạch |
| --- | --- |
| Thành viên | 4 thành viên trong 4 tuần. |
| Hạ tầng | Tài khoản AWS được cấp quyền, môi trường DEV và INT tại Singapore, GitHub, SAM CLI và AWS CLI. |
| Ngân sách | Mục tiêu 10 USD mỗi tháng cấp tài khoản, cảnh báo tại 50%, 80% và 100%. |
| Kiểm soát | Serverless và on-demand, giảm thao tác thừa, kiểm soát TTL và retention, tắt DEV khi không dùng, chỉ dọn dẹp INT sau đánh giá. |

AWS Budgets cung cấp cảnh báo theo dõi, không phải mức trần tự động ngắt dịch vụ.

#### 6.2. Rủi ro và giảm thiểu

| Rủi ro | Phương án giảm thiểu |
| --- | --- |
| Thay đổi cấu trúc trang giá hoặc điều khoản | Kiểm tra quyền khai thác, kiểm tra dữ liệu đầu vào và dùng nguồn CSV hợp lệ khi phù hợp. |
| API thời tiết lỗi, thiếu hoặc cũ | Retry giới hạn, giữ bản hợp lệ gần nhất, hiển thị độ mới và hạn chế lời khuyên nhạy cảm. |
| Thiếu dữ liệu lịch sử hoặc sai lệch theo vườn | Không công bố chỉ số khi thiếu mẫu, ghi rõ phạm vi điểm đại diện và giới hạn nông học. |
| Lỗi tích hợp hoặc phát trùng sự kiện | Data Contract ổn định, DEV riêng, kiểm tra retry, idempotency, Outbox và DLQ. |
| Email lỗi hoặc gửi trùng | Kiểm tra điều kiện người nhận, quota và trạng thái gửi, phân biệt SES chấp nhận với email vào hộp thư. |
| Quy tắc thiếu căn cứ | Chỉ dùng nội dung đã rà soát, dẫn nguồn, không kê liều hoặc xác định tưới chính xác. |
| Chi phí tăng hoặc thiếu quyền AWS | Cảnh báo ngân sách, đo mức sử dụng, rà soát IAM và dọn dẹp tài nguyên hết sử dụng. |

### 7. Kiểm tra tổng hợp

#### 7.1. Tiêu chí kiểm tra

| Tiêu chí | Điều kiện đạt yêu cầu |
| --- | --- |
| Thu thập dữ liệu | Dữ liệu hợp lệ có nguồn, thời gian cập nhật, được lưu đúng Data Contract. |
| Phân tích dữ liệu | Dữ liệu được xử lý và tạo kết quả tương ứng, không công bố chỉ số khi thiếu mẫu. |
| Web và API | API trả dữ liệu phù hợp, Dashboard truy xuất và hiển thị đúng. |
| Thông báo | Sự kiện hợp lệ tạo yêu cầu gửi đến đúng người nhận, kiểm chứng email thực nhận. |
| Độ tin cậy và bảo mật | Kiểm tra retry, trùng lặp, DLQ và log, xác minh quyền truy cập frontend và backend. |
| Workshop | Triển khai lại từ mã nguồn SAM, có minh chứng, Pricing Calculator và quy trình dọn dẹp. |

#### 7.2. Quy trình kiểm tra

* Mỗi thành viên tự kiểm thử trên DEV và chia sẻ template, cấu hình, dữ liệu hoặc giao diện cho nhóm.
* Nhóm kiểm thử trên INT dựa trên test case, đối chiếu dữ liệu nguồn với API, Dashboard và email thực nhận.
* Rà soát minh chứng AWS, log, quyền, dự toán chi phí và sơ đồ kiến trúc, sửa lỗi và chạy lại kịch bản chưa đạt.
* Tổng hợp mã nguồn, tài liệu Workshop song ngữ, sơ đồ và Demo, giữ môi trường INT đến khi hoàn tất đánh giá.

### Tài liệu tham khảo

1. [AgriPulse integration repository](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
2. [Chocaphe.vn - Giá cà phê nội địa](https://chocaphe.vn/)
3. [Open-Meteo Forecast](https://open-meteo.com/en/docs), [Historical Weather](https://open-meteo.com/en/docs/historical-weather-api), [Previous Runs](https://open-meteo.com/en/docs/previous-runs-api)
4. [WASI - Quy trình quản lý cây trồng tổng hợp ICM cho cà phê vối](https://wasi.org.vn/quy-trinh-quan-ly-cay-trong-tong-hop-icm-cho-ca-phe-voi-giai-doan-kinh-doanh/)
5. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
6. [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/)
7. [AWS Pricing Calculator](https://calculator.aws/), [Lambda pricing](https://aws.amazon.com/lambda/pricing/), [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/), [SES pricing](https://aws.amazon.com/ses/pricing/), [EventBridge pricing](https://aws.amazon.com/eventbridge/pricing/)
