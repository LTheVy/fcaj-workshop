---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài Thu Hoạch Sự Kiện: "FCAJ x FPTU: Cloud Mastery"

### 1. Thông tin chung

* **Tên sự kiện:** FCAJ x FPTU: Cloud Mastery (Workshop *Cloud Enterprise in Action / Cloud Mastery*)
* **Đơn vị phối hợp tổ chức:** Chương trình First Cloud AI Journey (FCJ / FCAJ) và Trường Đại học FPT (FPTU)
* **Hình thức:** Offline (tổ chức trực tiếp tại hội trường với các hoạt động tương tác, quét mã QR làm quiz và trao quà trực tiếp)
* **Ngày & Thời gian:** 12/12/2026 | 09:00 – 12:00
* **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
* **Vai trò trong sự kiện:** Người tham dự

---

### 2. Mục đích của sự kiện

* Cung cấp cho sinh viên đang tham gia chương trình OJT hoặc theo đuổi lĩnh vực AWS cơ hội tiếp cận kiến thức chuyên sâu về Cloud Operations (CloudOps) và kiến trúc hệ thống doanh nghiệp trên AWS, với phạm vi nội dung từ cấp độ 300 đến 400.

* Giúp sinh viên hiểu rõ sự khác biệt giữa môi trường thực hành trong học tập và yêu cầu vận hành tại doanh nghiệp, đặc biệt đối với các hệ thống có nhiều nhóm phát triển, yêu cầu tuân thủ nghiêm ngặt, quy trình tự động hóa và khả năng phục hồi khi xảy ra sự cố.

* Xây dựng nền tảng tư duy về bảo mật, tự động hóa, quản trị hạ tầng đa tài khoản (Multi-account) và thiết kế hệ thống có tính sẵn sàng cao (High Availability), từ đó định hướng việc nghiên cứu và ứng dụng trong công việc thực tế.

* Tăng cường tương tác giữa diễn giả và người tham dự thông qua các hoạt động hỏi đáp, kiểm tra kiến thức và minigame tổng kết nhằm củng cố những nội dung đã được chia sẻ.

---

### 3. Danh sách diễn giả

* **Duy Khánh** – FCJ Admin (thành viên team FCJ)
* **Phúc Khang** – Thành viên của FCJ (FCAJ)
* **Lê Tấn Lực** – Cloud Native Engineer tại LBC Corporation
* **Nguyễn Văn Duy Khiêm** – DevOps Engineer tại Style Solution
* **Đỗ Hoàng Hiếu** – CloudOps Engineer

---

### 4. Nội dung nổi bật

#### Phiên 1: From Secure Code to Safe Release (Diễn giả: Duy Khánh)

- **Tổng quan về CloudOps:** Giới thiệu những thách thức trong việc quản lý và vận hành hạ tầng AWS khi nhiều nhóm phát triển cùng làm việc trên một hệ thống. Các nội dung trọng tâm bao gồm kiểm soát chi phí, triển khai hạ tầng bằng Infrastructure as Code (IaC), quản lý quyền truy cập thông qua AWS IAM, áp dụng Service Control Policy, AWS Config và xây dựng quy trình giám sát, xử lý sự cố.
- **Bảo mật trong quy trình phát triển với Snyk và Shift Left Security:** Nhấn mạnh việc đưa các hoạt động kiểm tra bảo mật vào giai đoạn sớm của vòng đời phát triển phần mềm. Công cụ Snyk hỗ trợ phân tích mã nguồn để phát hiện các lỗ hổng như SQL Injection, Prompt Injection; kiểm tra các thư viện phụ thuộc có chứa CVE, đề xuất phương án khắc phục và đánh giá mức độ an toàn của Container Base Image cũng như cấu hình IaC.
- **Các phương pháp triển khai ứng dụng an toàn:** Phân tích hạn chế của phương pháp Big Bang Deployment, trong đó phiên bản mới được thay thế trực tiếp cho phiên bản đang chạy. Ba phương pháp được đề xuất nhằm giảm thiểu rủi ro gồm:

  - **Rolling Deployment:** Thay thế các phiên bản cũ theo từng nhóm nhỏ, giúp duy trì hoạt động hệ thống nhưng thời gian rollback có thể lâu hơn.
  - **Blue-Green Deployment:** Duy trì song song hai môi trường và chuyển hướng lưu lượng sang phiên bản mới khi đã sẵn sàng, hỗ trợ rollback nhanh.
  - **Canary Deployment:** Phát hành phiên bản mới cho một nhóm người dùng nhỏ trước, sau đó tăng dần phạm vi triển khai dựa trên kết quả theo dõi.

- **Kiểm soát phát hành với LaunchDarkly:** Làm rõ sự khác biệt giữa Deploy (triển khai mã nguồn lên môi trường) và Release (cho phép người dùng sử dụng tính năng). Thông qua Feature Flag của LaunchDarkly, doanh nghiệp có thể kiểm soát việc hiển thị tính năng theo từng nhóm người dùng, đồng thời vô hiệu hóa tính năng nhanh chóng khi xảy ra vấn đề mà không cần triển khai lại toàn bộ ứng dụng.

#### Phiên 2: Tự động hóa CloudOps – Build, Break, Heal (Diễn giả: Phúc Khang)

- **Định hướng thay đổi mô hình vận hành:** Từ bài toán đội CloudOps phải dành phần lớn thời gian để tạo và cấu hình môi trường cho nhiều lập trình viên, phiên chia sẻ nhấn mạnh sự cần thiết của việc chuyển đổi sang mô hình Self-service, Self-healing và Autonomous. Mục tiêu là giảm thao tác thủ công, chuẩn hóa quy trình và tăng khả năng tự vận hành của hệ thống.
- **Build – Chuẩn hóa hạ tầng và cung cấp môi trường tự phục vụ:** Giới thiệu cách xây dựng Internal Developer Platform (IDP) bằng Backstage, cho phép lập trình viên khởi tạo môi trường theo các quy trình chuẩn (Golden Path). Một quy trình mẫu có thể tích hợp mã nguồn, Dockerfile, Terraform và GitHub Actions; sử dụng OIDC để xác thực với AWS mà không phải lưu trữ khóa truy cập dài hạn; đẩy Container Image lên Amazon ECR và triển khai trên Amazon ECS Fargate. Các chính sách IAM và yêu cầu gắn Resource Tag cũng được tích hợp nhằm đảm bảo quản trị thống nhất. Bên cạnh đó, Ephemeral Environments cho phép tạo môi trường tạm thời theo từng Pull Request và tự động thu hồi khi PR được đóng hoặc hết thời gian tồn tại (TTL).
- **Break – Kiểm chứng khả năng chịu lỗi bằng Chaos Engineering:** Trình bày phương pháp chủ động tạo ra các tình huống lỗi để đánh giá mức độ ổn định của hệ thống. Quy trình gồm bốn giai đoạn: Steady State, Hypothesis, Inject Fault và Observe. AWS Fault Injection Service (FIS) được sử dụng để mô phỏng sự cố, chẳng hạn dừng một ECS Task, trong khi Amazon CloudWatch đóng vai trò giám sát và kích hoạt cơ chế dừng thử nghiệm khẩn cấp khi vượt quá giới hạn an toàn.
- **Heal – Tự động phát hiện và khắc phục sự cố:** Giới thiệu mô hình vận hành theo chu trình Detect – Decide – Act – Verify. Amazon CloudWatch Alarm phát hiện bất thường, Amazon EventBridge tiếp nhận và chuyển tiếp sự kiện đến AWS Step Functions để điều phối quy trình xử lý. Các hành động khắc phục như rollback ECS Service có thể được thực hiện thông qua AWS Lambda hoặc AWS Systems Manager Automation, sau đó hệ thống kiểm tra lại trạng thái để xác nhận sự cố đã được xử lý.
- **Agentic Ops – Xu hướng tự động hóa vận hành bằng AI:** Phân biệt ba cấp độ phát triển của tự động hóa:

  - **Automation:** Thực thi các hành động theo quy tắc và kịch bản được định nghĩa trước.
  - **AIOps:** Phân tích Metrics và Logs để nhận diện bất thường, hỗ trợ đưa ra đề xuất xử lý.
  - **Agentic Ops:** Sử dụng AI Agent để chủ động điều tra sự cố theo vòng lặp, truy xuất hướng dẫn vận hành (Runbook) thông qua RAG và đề xuất hành động khắc phục. Các hành động quan trọng cần được giới hạn quyền và có sự phê duyệt của con người.

#### Phiên 3: Kết nối mạng Multi-Account trên AWS trong bài toán Ngân hàng (Diễn giả: Lê Tấn Lực & Nguyễn Văn Duy Khiêm)

- **Phân tách AWS Account và kiến thức nền tảng về VPC:** Phân tích cách các tổ chức tài chính phân chia AWS Account theo từng nghiệp vụ như Mobile App, Payment, Fraud, Lending và Data. Cách tổ chức này giúp cô lập tài nguyên, kiểm soát quyền truy cập và đáp ứng các yêu cầu về Compliance. Đồng thời, phiên chia sẻ ôn lại các thành phần mạng cơ bản gồm CIDR Block, Route Table, Security Group và Network ACL, trong đó lưu ý AWS giữ lại 5 địa chỉ IP trong mỗi Subnet IPv4.
- **VPC Peering và nền tảng AWS Nitro:** Trình bày VPC Peering như một phương án kết nối trực tiếp giữa hai VPC mà không cần định tuyến lưu lượng qua Internet. Hạ tầng AWS Nitro hỗ trợ tăng cường bảo mật cho lưu lượng mạng giữa các tài nguyên. Tuy nhiên, giải pháp này không hỗ trợ Transitive Routing, yêu cầu các dải địa chỉ IP không bị trùng lặp và gây khó khăn trong quản lý khi số lượng VPC tăng. Ví dụ, kết nối đầy đủ giữa 10 VPC cần 45 kết nối Peering, trong khi 20 VPC cần đến 190 kết nối.
- **AWS Transit Gateway và mô hình Hub-and-Spoke:** Giới thiệu Transit Gateway như một điểm kết nối trung tâm, giúp đơn giản hóa việc liên kết nhiều VPC và mạng On-premises. Dịch vụ hỗ trợ tối đa 5.000 Attachment và có thể chia sẻ giữa các AWS Account trong cùng Organization thông qua AWS Resource Access Manager (AWS RAM). Việc sử dụng các Route Table với Association và Propagation cho phép phân tách luồng mạng giữa môi trường Dev và Prod. Ngoài ra, doanh nghiệp có thể tập trung NAT Gateway và Firewall tại Egress VPC, đồng thời kết nối với hệ thống Core Banking thông qua AWS Site-to-Site VPN hoặc AWS Direct Connect.
- **Inspection VPC và Gateway Load Balancer:** Giới thiệu mô hình triển khai Inspection VPC trong một Security Account riêng biệt để tập trung kiểm tra lưu lượng mạng. Các Firewall Virtual Machine được đặt phía sau Gateway Load Balancer nhằm hỗ trợ cân bằng tải và mở rộng theo chiều ngang. Tính năng Appliance Mode trên Transit Gateway giúp duy trì tính nhất quán của luồng kết nối khi lưu lượng đi qua các Availability Zone khác nhau.
- **Định hướng lựa chọn giải pháp kết nối:** Việc lựa chọn VPC Peering hay Transit Gateway cần dựa trên quy mô và yêu cầu kiến trúc. VPC Peering phù hợp với số lượng VPC nhỏ và nhu cầu kết nối trực tiếp đơn giản. Khi hệ thống mở rộng, cần quản trị tập trung, phân tách môi trường hoặc kết nối với hạ tầng On-premises, Transit Gateway là phương án phù hợp hơn.

#### Phiên 4: High Availability (HA) trong doanh nghiệp (Diễn giả: Đỗ Hoàng Hiếu)

- **Thiết kế kiến trúc Multi-AZ trong thực tế:** Thông qua trò chơi tương tác "Sống hay Sập", diễn giả đưa ra các tình huống minh họa cho thấy việc triển khai tài nguyên trên nhiều Availability Zone chưa đủ để đảm bảo High Availability. Những điểm lỗi đơn lẻ như NAT Gateway chỉ được đặt tại một AZ hoặc cấu hình Health Check không chính xác vẫn có thể khiến toàn bộ hệ thống bị gián đoạn.
- **Phân loại sự cố và các chỉ số đánh giá HA:** Phân tích các tình huống lỗi từ phạm vi một Instance, toàn bộ Availability Zone đến Gray Failure – trạng thái hệ thống gặp lỗi nhưng cơ chế kiểm tra sức khỏe vẫn báo hoạt động bình thường. Các chỉ số quan trọng được đề cập gồm Recovery Time Objective (RTO), Recovery Point Objective (RPO), Service Level Objective (SLO) và tỷ lệ Availability.
- **Static Stability và sự khác biệt giữa Control Plane với Data Plane:** Nhấn mạnh nguyên tắc dự phòng tài nguyên theo mô hình N/(N-1), nhằm đảm bảo hệ thống vẫn có đủ năng lực xử lý khi mất một Availability Zone. Thay vì phụ thuộc vào Control Plane để tạo thêm tài nguyên trong thời điểm xảy ra sự cố, kiến trúc cần được chuẩn bị sẵn năng lực dự phòng và ưu tiên khả năng duy trì hoạt động thông qua Data Plane.
- **Cấu hình Health Check và kiểm thử khả năng phục hồi:** Phân tích các tham số ảnh hưởng đến quá trình phát hiện và xử lý sự cố của Application Load Balancer (ALB) và Auto Scaling Group, bao gồm Health Check Interval, Grace Period, Deregistration Delay và các mã phản hồi HTTP được chấp nhận. Đặc biệt, cần tránh cấu hình Health Check quá rộng khiến các mã lỗi như 401, 403 hoặc 404 vẫn bị xem là trạng thái khỏe mạnh trong những trường hợp không phù hợp. Các công cụ hỗ trợ kiểm chứng khả năng phục hồi được giới thiệu gồm AWS Application Recovery Controller (ARC) Zonal Shift, AWS FIS và AWS Resilience Hub.

#### Hoạt động tổng kết: Minigame Quiz "Đánh Boss"

- Kết thúc chương trình bằng hoạt động Quiz tương tác trên nền tảng nội bộ do ban tổ chức phát triển. Người tham gia sử dụng mã QR để truy cập và trả lời các câu hỏi liên quan đến kiến thức trong sự kiện.
- Hoạt động được thiết kế dưới hình thức phối hợp trả lời câu hỏi để đánh bại Boss. Năm người chơi có thành tích cao nhất được trao phần thưởng gồm nón và bộ sticker AWS.

---

### 5. Bài học rút ra & Ứng dụng thực tế

1. **Tích hợp bảo mật ngay từ giai đoạn phát triển và kiểm soát quá trình phát hành:** Bảo mật cần được xem là một phần xuyên suốt của quy trình phát triển phần mềm thay vì chỉ kiểm tra trước khi đưa ứng dụng lên Production. Có thể áp dụng Shift Left Security bằng cách tích hợp Snyk vào CI/CD để phát hiện sớm lỗ hổng. Khi phát hành tính năng, nên cân nhắc Rolling, Blue-Green, Canary Deployment và Feature Flag để hạn chế phạm vi ảnh hưởng khi có sự cố.
2. **Xây dựng quy trình CloudOps theo hướng chuẩn hóa và tự động hóa:** Việc cung cấp hạ tầng thủ công sẽ khó đáp ứng khi số lượng nhóm phát triển và môi trường triển khai tăng lên. Có thể ứng dụng Terraform, GitHub Actions với OIDC, Amazon ECR và Amazon ECS Fargate để xây dựng quy trình triển khai thống nhất. Đồng thời, cần kết hợp AWS IAM theo nguyên tắc Least Privilege, tạo môi trường tạm thời cho từng Pull Request và tự động thu hồi tài nguyên không còn sử dụng.
3. **Chủ động kiểm thử khả năng chịu lỗi và tự động hóa khắc phục:** Không nên chỉ đánh giá độ ổn định của hệ thống thông qua trạng thái hoạt động bình thường. Việc ứng dụng AWS FIS để mô phỏng sự cố, kết hợp CloudWatch, EventBridge, Step Functions và Lambda giúp xây dựng quy trình phát hiện, xử lý và xác minh sự cố có tính hệ thống. Đây là nền tảng để tiến tới mô hình Self-healing trong vận hành CloudOps.
4. **Lựa chọn kiến trúc mạng Multi-Account phù hợp với quy mô doanh nghiệp:** Khi xây dựng hệ thống có nhiều AWS Account và VPC, cần quan tâm đến khả năng mở rộng, phân tách quyền truy cập và kiểm soát lưu lượng. VPC Peering phù hợp với kiến trúc nhỏ, ít kết nối; trong khi AWS Transit Gateway phù hợp hơn với hệ thống cần kết nối tập trung, phân tách môi trường và tích hợp mạng On-premises. Có thể kết hợp AWS RAM, Egress VPC và Inspection VPC để tăng cường khả năng quản trị và bảo mật.
5. **Thiết kế High Availability dựa trên khả năng phục hồi thực tế:** Việc sử dụng Multi-AZ không đồng nghĩa hệ thống chắc chắn có tính sẵn sàng cao. Cần xác định RTO, RPO và SLO ngay từ giai đoạn thiết kế; đánh giá các điểm lỗi đơn lẻ, chuẩn bị đủ năng lực dự phòng theo nguyên tắc N/(N-1) và cấu hình Health Check phù hợp. Đồng thời, cần kiểm thử các tình huống mất AZ, lỗi mạng và Gray Failure bằng những công cụ như AWS FIS, ARC Zonal Shift và AWS Resilience Hub.
6. **Tiếp tục nghiên cứu các mô hình vận hành CloudOps hiện đại:** Những nội dung về Internal Developer Platform, Chaos Engineering, Self-healing và Agentic Ops cho thấy xu hướng vận hành đang chuyển dần từ xử lý thủ công sang tự động hóa thông minh. Việc tìm hiểu sâu hơn các công nghệ và mô hình này sẽ giúp sinh viên có thêm nền tảng để tiếp cận những bài toán thực tế trong môi trường doanh nghiệp.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh tại sự kiện](/images/4-EventParticipated/4.2-Event2/event2.jpg)