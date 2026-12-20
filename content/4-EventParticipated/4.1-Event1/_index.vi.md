---
title: "Event 1"
date: 2026-12-05
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch sự kiện: “AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City”

### 1. Thông tin chung

- **Tên sự kiện:** AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City
- **Hình thức:** Offline, kết hợp watch party, chuyên đề và mini-hackathon
- **Ngày:** 05/12/2026
- **Thời gian:** 09:00 – 12:00
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, thành phố Hồ Chí Minh
- **Đơn vị liên quan:** AWS Student Builder Group HUFLIT
- **Vai trò trong sự kiện:** Người tham dự

### 2. Mục đích của sự kiện

- Tiếp cận xu hướng công nghệ mới được giới thiệu tại AWS re:Invent 2026
- Tìm hiểu cách **AI hỗ trợ toàn bộ software development lifecycle (AI-SDLC)** thay vì chỉ hỗ trợ viết code
- Trải nghiệm công cụ **Kiro** trong quy trình từ yêu cầu, lập kế hoạch, hiện thực và kiểm thử
- Rèn luyện khả năng làm việc dưới áp lực thời gian thông qua mini-hackathon xây dựng ứng dụng fullstack

### 3. Nội dung nổi bật

#### Chia sẻ về Kiro và AI-SDLC

Phiên chuyên đề giới thiệu Kiro như một công cụ tác động đến cách phát triển phần mềm ở mức quy trình, không chỉ là một mô hình chat thông thường. Ba khái niệm được so sánh trong phần giới thiệu:

- **Model** là bộ não của đầu bếp.
- **Harness** là nhà bếp, công thức nấu ăn và các công cụ hỗ trợ.
- **Kiro** đóng vai trò là **harness** bao quanh model, cung cấp môi trường và công cụ để model thực hiện công việc phát triển phần mềm.

Cách diễn đạt này giúp hình dung rõ hơn rằng chất lượng kết quả không chỉ phụ thuộc vào model. Nó còn phụ thuộc vào cách tổ chức context, công cụ, quy trình kiểm chứng và các bước thực thi xung quanh model.

#### AI-DLC trong quy trình phát triển

Diễn giả trình bày khái niệm **AI-DLC (AI Development Life Cycle)** với vai trò rõ ràng hơn cho AI trong quá trình phát triển phần mềm:

1. AI phân tích yêu cầu và tạo ra kế hoạch thực hiện.
2. Người dùng kiểm tra, làm rõ hoặc chấp thuận kế hoạch.
3. AI thực hiện các công việc trong kế hoạch.

Vòng lặp giữa người dùng và AI thể hiện rằng con người vẫn đóng vai trò ra quyết định trong các bước quan trọng. AI có thể tăng tốc lập kế hoạch và triển khai, nhưng con người cần xác minh mục tiêu, phạm vi, giả định và kết quả trước khi chấp nhận thay đổi.

#### Agent harness và Kiro crew

**Agent harness** cho phép kết hợp các model khác nhau cho các công việc chuyên biệt trong **Kiro crew**. Mỗi agent có thể tập trung vào một vai trò phù hợp, ví dụ lập kế hoạch, triển khai hoặc kiểm thử. Hệ thống nhiều agent cần có cơ chế phối hợp, context thống nhất và kiểm soát đầu ra, chứ không thể chỉ chạy các agent độc lập rồi ghép kết quả một cách ngẫu nhiên.

#### Kiro bot

Kiro bot có thể tự tạo session riêng cho từng công việc. Việc tách session giúp giữ context gọn gàng, tránh để thông tin của một nhiệm vụ ảnh hưởng đến nhiệm vụ khác. Đây là cơ chế hữu ích khi người phát triển cần xử lý đồng thời nhiều luồng công việc hoặc chuyển đổi bối cảnh.

### 4. Trải nghiệm mini-hackathon

Sau phần watch party và chuyên đề, sự kiện công bố đề thi **Take Ownership Build Challenge**. Nhiệm vụ là xây dựng một cửa hàng bán laptop, điện thoại và máy tính bảng tân trang trong thời gian 90 phút.

Mình đã sử dụng stack React + TypeScript + FastAPI + SQLite để triển khai ứng dụng. Các chức năng đã hoàn thành gồm:

- Trang cửa hàng với tìm kiếm, lọc theo danh mục và tình trạng máy, cùng thông tin pin.
- Giỏ hàng, thanh toán và tính phí vận chuyển tự động.
- Trang quản trị để quản lý sản phẩm và đơn hàng.
- Tests bằng Vitest, pytest và Playwright cho kiểm thử end-to-end.

Repo của dự án: https://github.com/LTheVy/Kiro-AWS-hackathon2026

Điểm đáng nhớ nhất của buổi làm thử thách là việc sử dụng AI agent, Kiro và AgentWorks để liên kết yêu cầu với thiết kế, code và test trong một luồng liên tục. Thay vì yêu cầu AI trả từng đoạn code rời rạc, mình đã phối hợp để AI hỗ trợ lập kế hoạch, phân tích yêu cầu, hiện thực từng phần và kiểm thử kết quả.

### 5. Bài học rút ra

- Một harness tốt có thể quan trọng không kém model vì nó quyết định cách cung cấp context, công cụ và quy trình kiểm thử.
- AI-DLC không làm cho con người mất vai trò ra quyết định. Con người vẫn cần làm rõ kế hoạch, chấp thuận các thay đổi quan trọng và xác minh đầu ra.
- Sử dụng nhiều agent phải đi kèm cơ chế phân công trách nhiệm, chia sẻ context và kiểm soát kết quả.
- Session riêng cho từng công việc giúp quản lý context tốt hơn khi thực hiện nhiều tác vụ độc lập.
- Xây dựng ứng dụng trong 90 phút đòi hỏi phạm vi chức năng được chọn lọc, quy trình làm việc rõ ràng và phải ưu tiên các luồng hoạt động cốt lõi.
- Tests vẫn cần thiết ngay trong quy trình AI-assisted development để phát hiện sai lệch và bảo vệ chất lượng thay vì chỉ tin vào code do AI tạo ra.

### 6. Ứng dụng vào công việc và học tập

- Áp dụng quy trình AI-DLC khi làm project: chuyển yêu cầu thành kế hoạch, nhờ AI triển khai từng phần, sau đó tự review và kiểm thử trước khi chấp nhận thay đổi.
- Tách các công việc lớn thành nhiều session hoặc nhiều agent có nhiệm vụ rõ ràng thay vì xử lý toàn bộ project trong một luồng hội thoại.
- Xây dựng bộ harness cho project gồm coding guidelines, tài liệu yêu cầu, quy trình build, test và cách ghi log để AI có đủ context đáng tin cậy.
- Duy trì unit test, integration test và end-to-end test trong các project có sử dụng AI để kiểm chứng tính đúng đắn.
- Khi làm việc nhóm, chia nhỏ scope, xác định tiêu chí hoàn thành và dùng AI hỗ trợ nhưng vẫn giữ trách nhiệm review, tích hợp và quyết định cuối cùng của con người.

### Một số hình ảnh khi tham gia sự kiện

![Ảnh tại sự kiện](/images/4-EventParticipated/4.1-Event1/event1.jpg)
