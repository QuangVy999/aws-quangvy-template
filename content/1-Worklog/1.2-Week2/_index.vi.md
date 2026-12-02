---
title: "Worklog Tuần 2"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### * Mục tiêu của Tuần 2:

* Tìm hiểu AWS IAM và cách phân quyền cho người dùng.
* Làm quen với các thành phần mạng trong Amazon VPC.
* Tìm hiểu cách tạo và kết nối máy chủ EC2.
* Hiểu cách cấp quyền cho ứng dụng trên EC2 bằng IAM Role.

### * Các công việc thực hiện trong Tuần 2:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu và thao tác tạo bao gồm: <br>  + IAM User.  <br>  + IAM Group. <br>  + IAM Role.  <br>  + IAM Policy. <br> - Tìm hiểu cách gán quyền truy cập tài nguyên theo nguyên tắc cấp quyền tối thiểu. | 28/09/2026 | 28/09/2026 | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 3 | - Tìm hiểu và thao tác xây dựng mạng VPC bao gồm: <br> + Public Subnet. <br> + Private Subnet. <br> + Route Table. <br> + Internet Gateway.  <br> + NAT Gateway. <br> - Tìm hiểu và thao tác cấu hình Security Group và Network ACL. <br> - Triển khai với Amazon EC2 và thao tác cấu hình Site to Site VPN.  | 29/09/2026 | 29/09/2026 | [Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/) |   
| 4 | - Thực hành khởi tạo EC2 chạy Linux và Windows. <br> - Tìm hiểu về AMI, instance type, key pair và EBS. <br> - Tìm hiểu cách kết nối máy chủ giữa Linux và Windows. <br> - Thao tác cơ bản về thay đổi, cấu hình, tạo snapshot cho EC2. <br> - Triển khai Node.js trên Linux và Window. <br> - Cách giới hạn quyền truy cập tài nguyên bằng IAM. | 30/09/2026 | 30/09/2026 | [Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/) |
| 5 | - Thực hành tạo IAM Role và gắn vào EC2 để cấp quyền cho ứng dụng truy cập tài nguyên AWS. <br> - Thao tác sử dụng Access và Secret Access Key để cấp quyền như IAM. <br> - So sánh tại sao nên dùng IAM Role thay vì dùng Access, Secret Key. | 01/10/2026 | 01/10/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com/)|
| 6 | - Tổng hợp lại các nội dung đã học ở Tuần 2 và cập nhật lên website gồm: <br> + AWS IAM.  <br> + Amazon VPC.  <br> + Amazon EC2.  <br> + IAM Roles for EC2. | 02/10/2026 | 02/10/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template)  |

### * Kết quả đạt được của Tuần 2:

* Biết cách thao tác tạo IAM User, Group, Role và Policy để phân quyền cho từng đối tượng sử dụng tài nguyên AWS.
* Biết cách thao tác xây dựng mạng VPC gồm: Public Subnet, Private Subnet, Route Table, Internet Gateway và NAT Gateway; hiểu được vai trò của từng thành phần trong việc cấu hình mạng VPC.
* Biết thao tác cấu hình Security Group và Network ACL, qua đó phân biệt được phạm vi kiểm soát lưu lượng của hai cơ chế này.
* Biết thao tác khởi tạo và kết nối máy chủ EC2 chạy Linux và Windows bằng công cụ MobaXterm và Putty, làm quen với AMI, key pair và EBS.
* Biết cách thao tác gắn IAM Role vào EC2 để cấp quyền cho ứng dụng và hiểu lý do nên hạn chế sử dụng Access Key dài hạn.
