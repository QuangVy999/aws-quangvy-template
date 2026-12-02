---
title: "Worklog Tuần 8"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### * Mục tiêu của Tuần 8:

* Tìm hiểu cách quản lý máy chủ bằng AWS Systems Manager.
* Học cách kết nối an toàn đến EC2 bằng Session Manager.
* Làm quen với AWS CloudFormation và Infrastructure as Code (IaC).
* Tìm hiểu cách kết hợp Lambda, S3 và DynamoDB trong kiến trúc Serverless.
* Tham gia Meetup để học hỏi thêm kiến thức về AI.

### * Các công việc thực hiện trong Tuần 8:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành cấu hình bao gồm: <br> + Tạo VPC, EC2 và IAM Role cho EC2 để sử dụng AWS Systems Manager. <br> - Tìm hiểu và thực hành cập nhật bản vá với Patch Manager. <br> - Thực thi lệnh từ xa bằng Run Command. | 09/11/2026 | 09/11/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/) |
| 3 | - Tìm hiểu về Session Manager để quản lý các máy chủ. <br> - Thực hành kết nối EC2 trong Public Subnet và Private Subnet bằng Session Manager. <br> - Tìm hiểu cách cấu hình VPC Endpoint, lưu nhật ký trên S3 và sử dụng Port Forwarding để kết nối RDP. | 10/11/2026 | 10/11/2026 | [Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| 4 | - Thực hành viết CloudFormation template và triển khai stack bằng AWS CloudShell và AWS CLI. <br> - Tìm hiểu các tính năng nâng cao gồm: <br> + Custom Resources. <br> + Mappings. <br> + StackSets. <br> + Drift Detection. | 11/11/2026 | 11/11/2026 |[AWS CloudFormation](https://000037.awsfcaj.com/)  |
| 5 | - Tìm hiểu về kiến trúc Serverless Backend với AWS Lambda, Amazon S3 và Amazon DynamoDB. <br> - Thực hành xây dựng hàm Lambda bằng Node.js để xử lý hình ảnh trên S3. <br> - Sử dụng Python để ghi dữ liệu vào DynamoDB. <br> - Tìm hiểu cách cấu hình IAM và kiểm thử hoạt động của các dịch vụ. | 12/11/2026 | 12/11/2026 |[Lambda, S3, and DynamoDB](https://000078.awsfcaj.com/)  |
| 6 | - Tổng hợp lại các nội dung đã học ở Tuần 8 và cập nhật lên website gồm: <br> + AWS Systems Manager. <br> + Systems Manager Session Manager. <br> + AWS CloudFormation. <br> + Serverless Backend with Lambda, S3, DynamoDB. | 13/11/2026 | 13/11/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template)   |
| 7 | - Tham gia Meetup, nghe chia sẻ về trí tuệ nhân tạo (AI) và kinh nghiệm ứng dụng trong thực tế. | 14/11/2026 | 14/11/2026 | [Event](https://aws-quangvy-template.vercel.app/vi/4-eventparticipated/4.2-event2/)|

### * Kết quả đạt được của Tuần 8:

* Thực hành cấu hình IAM Role cho EC2 và sử dụng Patch Manager, Run Command để làm quen với việc quản lý máy chủ từ xa.
* Thực hành kết nối EC2 qua Session Manager mà không cần mở cổng SSH; tìm hiểu port forwarding cho kết nối RDP và cách lưu nhật ký phiên trên S3.
* Thực hành viết CloudFormation template và triển khai stack bằng CloudShell, AWS CLI; làm quen với các tính năng nâng cao của CloudFormation.
* Thực hành xây dựng hàm Lambda bằng Node.js để xử lý ảnh trên S3 và sử dụng Python để ghi dữ liệu vào DynamoDB.
* Nắm được cách các dịch vụ Lambda, S3 và DynamoDB phối hợp trong kiến trúc serverless, cũng như vai trò của IAM khi cấp quyền giữa các dịch vụ.
* Thông qua Meetup, có thêm kiến thức về AI và kinh nghiệm ứng dụng vào thực tế.
