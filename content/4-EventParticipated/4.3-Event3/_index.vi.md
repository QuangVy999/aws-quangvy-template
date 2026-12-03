---
title: "Event 3"
date: 2026-11-21
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Student Community Day – Chia sẻ kiến thức về Network Security trên nền tảng Cloud

## 1. Thông tin sự kiện

- **Tên sự kiện:** Student Community Day – Chia sẻ kiến thức về Network Security trên nền tảng Cloud.
- **Thời gian:** 09:00, thứ Bảy, ngày 21/11/2026.
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh.
- **Vai trò tham gia:** Người tham dự.
- **Mục đích tham gia:** Nâng cao kiến thức về bảo mật mạng trên nền tảng điện toán đám mây, tìm hiểu các phương pháp bảo vệ hệ thống trên AWS, đồng thời giao lưu và học hỏi kinh nghiệm từ các anh chị trong cộng đồng AWS Study Group Việt Nam.

## 2. Danh sách diễn giả

- **Anh Nguyễn Gia Hưng.**
- **Anh Kha.**
- **Các anh chị đến từ các trường đại học:**
  - Đại học FPT (FPT).
  - Đại học Sư phạm Kỹ thuật Thành phố Hồ Chí Minh (HCMUTE).
  - Đại học Sài Gòn (SGU).
  - Đại học Khoa học Tự nhiên, Đại học Quốc gia Thành phố Hồ Chí Minh (HCMUS).
  - Đại học Ngoại ngữ – Tin học Thành phố Hồ Chí Minh (HUFLIT).

## 3. Nội dung chính tiếp thu

### Session 1: Chia sẻ và định hướng cho sinh viên trong thời đại AI

**Diễn giả:** **Anh Nguyễn Gia Hưng**

- Chia sẻ về sự phát triển của trí tuệ nhân tạo (AI) và những vấn đề mà sinh viên đang đối mặt trong thời đại công nghệ hiện nay.
- Bày tỏ sự thấu hiểu và đồng cảm với những khó khăn, lo lắng của sinh viên trước sự phát triển nhanh chóng của AI.
- Chia sẻ về sự đồng hành và hỗ trợ sinh viên trong quá trình học tập, tiếp cận công nghệ và phát triển bản thân.
- Khuyến khích sinh viên tiếp tục chủ động học hỏi và thích nghi với những thay đổi của công nghệ.

### Session 2: Bảo mật mạng trên nền tảng điện toán đám mây

**Diễn giả:** **Anh Kha**

- Chia sẻ các kiến thức kỹ thuật liên quan đến Network Security trong môi trường điện toán đám mây.
- Tìm hiểu phương pháp bảo vệ hệ thống theo nhiều lớp (Defense in Depth).
- Tìm hiểu cách kiểm soát lưu lượng mạng, hạn chế nguy cơ tấn công và sự lan rộng của các cuộc tấn công giữa những hệ thống trong cùng một VPC và giữa các VPC khác nhau.
- Tìm hiểu vai trò của việc phân đoạn mạng, kiểm soát quyền truy cập và giám sát hoạt động mạng trên AWS.

#### Bảo vệ hệ thống theo nhiều lớp

Thông qua kiến trúc tham chiếu được trình bày, em có thêm kiến thức về các lớp bảo vệ hệ thống trên nền tảng Cloud, bao gồm:

- **Lớp biên (Edge Layer):** Chống tấn công DDoS, bảo vệ website và kiểm soát lưu lượng truy cập từ Internet.
- **Lớp mạng (Network Layer):** Phân chia vùng mạng, quản lý định tuyến và thiết lập các chính sách phân đoạn mạng.
- **Lớp ứng dụng (Application Layer):** Sử dụng Security Group, chính sách mạng dành cho Container và quản lý định danh.
- **Lớp kiểm tra (Inspection Layer):** Kiểm tra những luồng lưu lượng cần thiết tại lớp mạng và lớp ứng dụng.
- **Lớp giám sát (Monitoring Layer):** Theo dõi Network Logs, phát hiện hoạt động bất thường, kiểm tra kết nối và quản lý cấu hình hạ tầng bằng Infrastructure as Code (IaC).

Qua nội dung này, em hiểu rằng việc bảo vệ hệ thống không chỉ dựa vào một công cụ bảo mật riêng lẻ mà cần có sự phối hợp giữa nhiều lớp bảo vệ khác nhau.

#### Các dịch vụ và công cụ bảo mật mạng trên AWS

| Dịch vụ/Công cụ | Vai trò |
| :--- | :--- |
| **Security Groups** | Kiểm soát các kết nối được phép đi vào và đi ra khỏi tài nguyên, chẳng hạn như máy chủ EC2. |
| **Network ACLs** | Kiểm soát lưu lượng mạng ở cấp Subnet thông qua các quy tắc cho phép và từ chối. |
| **Route Tables / Transit Gateway (TGW)** | Quản lý đường đi của lưu lượng và kết nối giữa các vùng mạng. |
| **AWS Network Firewall** | Kiểm tra lưu lượng mạng, lọc tên miền và hỗ trợ phát hiện các cuộc tấn công. |
| **AWS WAF / AWS Shield** | Bảo vệ ứng dụng Web trước các mối đe dọa và hỗ trợ giảm thiểu các cuộc tấn công DDoS. |
| **Amazon Route 53 Resolver DNS Firewall** | Kiểm soát và lọc các truy vấn DNS thông qua Route 53 VPC Resolver. |

- Hiểu thêm cách kết hợp các dịch vụ và công cụ bảo mật để xây dựng hệ thống có nhiều lớp bảo vệ trên AWS.
- Nhận thức được tầm quan trọng của việc kiểm soát lưu lượng và giám sát kết nối giữa các thành phần trong hệ thống.

### Session 3: Hành trình xây dựng First Cloud AI Journey và cộng đồng AWS Study Group Việt Nam

**Diễn giả:** **Các anh chị đến từ FPT, HCMUTE, SGU, HCMUS và HUFLIT**

- Chia sẻ về quá trình tham gia và xây dựng chương trình First Cloud AI Journey (FCAJ).
- Chia sẻ những khó khăn và thử thách gặp phải trong quá trình xây dựng, phát triển chương trình.
- Tìm hiểu về hành trình xây dựng và phát triển cộng đồng AWS Study Group Việt Nam.
- Lắng nghe những câu chuyện và kinh nghiệm của các anh chị đến từ nhiều trường đại học khác nhau.
- Hiểu thêm về tinh thần hợp tác, chia sẻ kiến thức và hỗ trợ lẫn nhau trong quá trình xây dựng cộng đồng học tập về AWS.

## 4. Hình ảnh tham gia sự kiện

![overview](/images/4-Event/Event3/Event1.jpg)

![overview](/images/4-Event/Event3/Event2.jpg)

![overview](/images/4-Event/Event3/Event3.jpg)

![overview](/images/4-Event/Event3/Event4.jpg)


## 5. Bài học rút ra

Thông qua sự kiện Student Community Day, em không chỉ có thêm kiến thức về bảo mật mạng trên nền tảng điện toán đám mây mà còn có cơ hội lắng nghe những chia sẻ về định hướng phát triển của sinh viên trong thời đại AI và hành trình xây dựng cộng đồng AWS Study Group Việt Nam.

### 5.1. Về định hướng phát triển trong thời đại AI

- Qua phần chia sẻ của anh Nguyễn Gia Hưng, em cảm nhận được sự thấu hiểu và đồng hành của các anh chị đối với những khó khăn mà sinh viên đang gặp phải trước sự phát triển nhanh chóng của AI.

- Bản thân em cũng nhận thấy rằng sự phát triển của AI đặt ra nhiều yêu cầu mới đối với sinh viên ngành Công nghệ thông tin, đặc biệt là khả năng tự học và thích nghi với những thay đổi của công nghệ.

- Phần chia sẻ giúp em có thêm động lực để tiếp tục học hỏi, củng cố kiến thức chuyên môn và từng bước phát triển các kỹ năng của bản thân.

### 5.2. Về bảo mật hệ thống theo nhiều lớp

- Thông qua phần trình bày của anh Kha, em hiểu rằng bảo mật hệ thống trên nền tảng Cloud không chỉ dừng lại ở việc cấu hình Security Group hay giới hạn quyền truy cập.

- Một hệ thống cần được bảo vệ ở nhiều lớp khác nhau, từ lớp biên, lớp mạng, lớp ứng dụng đến việc kiểm tra và giám sát hoạt động của hệ thống.

- Em cũng nhận thấy tầm quan trọng của việc phân đoạn mạng và kiểm soát kết nối giữa các thành phần nhằm hạn chế nguy cơ tấn công lan rộng trong cùng một VPC hoặc giữa các VPC khác nhau.

- Đây là những kiến thức giúp em có thêm góc nhìn về việc thiết kế kiến trúc hệ thống an toàn trên AWS.

### 5.3. Về các dịch vụ bảo mật mạng trên AWS

- Trước khi tham gia sự kiện, em đã có cơ hội tìm hiểu Amazon VPC, Security Group, Network ACL và Route Table trong những tuần đầu của chương trình thực tập.

- Thông qua buổi chia sẻ, em hiểu rõ hơn về vai trò của những công cụ này trong việc bảo mật hệ thống, đồng thời biết thêm về AWS Network Firewall, AWS WAF, AWS Shield và DNS Firewall.

- Khi liên hệ với dự án Cloud Library Management System mà nhóm em đã thực hiện, em nhận thấy ngoài việc thiết kế kiến trúc và triển khai các chức năng của hệ thống, bảo mật cũng là một yếu tố cần được quan tâm ngay từ giai đoạn thiết kế.

- Những kiến thức tiếp thu được từ sự kiện giúp em có thêm định hướng nghiên cứu về kiểm soát quyền truy cập, bảo vệ ứng dụng Web và giám sát hệ thống trong các dự án sau này.

### 5.4. Về tinh thần xây dựng và phát triển cộng đồng

- Qua những chia sẻ của các anh chị đến từ nhiều trường đại học, em hiểu thêm về những khó khăn trong quá trình xây dựng chương trình First Cloud AI Journey và phát triển cộng đồng AWS Study Group Việt Nam.

- Em nhận thấy rằng để xây dựng được một cộng đồng học tập như hiện nay cần có sự đóng góp, kiên trì và tinh thần hợp tác của nhiều thành viên.

- Những câu chuyện được chia sẻ giúp em trân trọng hơn những cơ hội học tập, tài liệu và kiến thức mà chương trình đã mang lại cho sinh viên.

- Bên cạnh việc phát triển kiến thức chuyên môn, em cũng nhận thức được giá trị của việc chia sẻ kiến thức, hỗ trợ lẫn nhau và kết nối với những người có cùng định hướng trong lĩnh vực công nghệ.

## 6. Đóng góp cá nhân

Trong sự kiện Student Community Day, em tham gia với vai trò là người tham dự, tập trung lắng nghe, ghi chép và tiếp thu những kiến thức, kinh nghiệm được chia sẻ từ các diễn giả.

Em cũng liên hệ những kiến thức về Network Security với các nội dung đã học trong chương trình thực tập, đặc biệt là Amazon VPC, Security Group, Network ACL và AWS IAM, từ đó có thêm góc nhìn về việc thiết kế và bảo mật hệ thống trên nền tảng điện toán đám mây.

Thông qua sự kiện, em không chỉ mở rộng kiến thức chuyên môn mà còn hiểu thêm về tinh thần xây dựng cộng đồng, sự đồng hành giữa các thế hệ sinh viên và tầm quan trọng của việc chủ động học hỏi trong thời đại AI.