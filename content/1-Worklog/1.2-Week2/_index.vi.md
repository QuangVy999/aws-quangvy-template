---
title: "Worklog Tuần 2"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu của tuần 2:

* Tìm hiểu AWS IAM và cách quản lý quyền truy cập tài nguyên AWS.
* Làm quen với các thành phần mạng và cách xây dựng mạng trong Amazon VPC.
* Biết cách khởi tạo, kết nối và cấu hình máy chủ Amazon EC2.
* Hiểu cách sử dụng IAM Role để cấp quyền cho ứng dụng chạy trên EC2.

### Các công việc thực hiện trong tuần 2:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu và thực hành tạo các thành phần trong AWS IAM, bao gồm: <br> + IAM User. <br> + IAM Group. <br> + IAM Role. <br> + IAM Policy. <br> - Tìm hiểu cách cấp quyền truy cập tài nguyên AWS theo nguyên tắc cấp quyền tối thiểu. | 28/09/2026 | 28/09/2026 | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 3 | - Thực hành xây dựng mạng VPC với các thành phần: <br> + Public Subnet. <br> + Private Subnet. <br> + Route Table. <br> + Internet Gateway. <br> + NAT Gateway. <br> - Cấu hình Security Group và Network ACL để kiểm soát lưu lượng mạng. <br> - Triển khai EC2 trong VPC và thực hành cấu hình Site-to-Site VPN. | 29/09/2026 | 29/09/2026 | [Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/) |
| 4 | - Thực hành khởi tạo EC2 chạy hệ điều hành Linux và Windows. <br> - Tìm hiểu về AMI, Instance Type, Key Pair, Security Group và Amazon EBS. <br> - Tìm hiểu cách kết nối đến máy chủ EC2 chạy Linux và Windows. <br> - Làm quen với các công cụ kết nối như MobaXterm và PuTTY. <br> - Thực hiện các thao tác thay đổi cấu hình EC2 và tạo EBS Snapshot. <br> - Triển khai Node.js trên máy chủ Linux và Windows. <br> - Tìm hiểu cách giới hạn quyền truy cập tài nguyên bằng IAM. | 30/09/2026 | 30/09/2026 | [Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/) |
| 5 | - Thực hành tạo IAM Role và gắn vào EC2 để cấp quyền cho ứng dụng truy cập tài nguyên AWS. <br> - Thực hành sử dụng Access Key ID và Secret Access Key để truy cập tài nguyên AWS. <br> - So sánh hai phương thức truy cập và tìm hiểu lý do nên sử dụng IAM Role thay cho Access Key dài hạn đối với ứng dụng chạy trên EC2. | 01/10/2026 | 01/10/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com/) |
| 6 | - Tổng hợp lại những kiến thức và nội dung đã thực hành trong tuần 2, bao gồm: <br> + AWS IAM. <br> + Amazon VPC. <br> + Amazon EC2. <br> + IAM Roles for EC2. <br> - Cập nhật nội dung nhật ký thực tập lên website. | 02/10/2026 | 02/10/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Kết quả đạt được của tuần 2:

* Tạo được IAM User, IAM Group, IAM Role và IAM Policy, đồng thời hiểu cách phân quyền truy cập tài nguyên AWS theo từng đối tượng.
* Xây dựng được mạng VPC gồm Public Subnet, Private Subnet, Route Table, Internet Gateway và NAT Gateway. Qua bài thực hành, em hiểu thêm về vai trò của từng thành phần và cách chúng liên kết với nhau trong VPC.
* Cấu hình được Security Group và Network ACL, phân biệt được phạm vi kiểm soát lưu lượng mạng của hai cơ chế này.
* Có thêm kiến thức về kết nối mạng và cách cấu hình Site-to-Site VPN thông qua bài thực hành.
* Khởi tạo được máy chủ EC2 chạy Linux và Windows, làm quen với AMI, Instance Type, Key Pair và Amazon EBS. Biết cách sử dụng các công cụ kết nối như MobaXterm và PuTTY.
* Thực hành thay đổi cấu hình EC2, tạo EBS Snapshot và triển khai Node.js trên máy chủ Linux và Windows.
* Tạo và gắn được IAM Role vào EC2 để cấp quyền cho ứng dụng truy cập tài nguyên AWS. Qua đó, em hiểu được lý do nên sử dụng IAM Role thay vì lưu trữ Access Key dài hạn trên máy chủ.
* Tổng hợp những kiến thức đã học và cập nhật nội dung nhật ký thực tập tuần 2 lên website.