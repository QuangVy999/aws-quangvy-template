---
title: "Worklog Tuần 8"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu của tuần 8:

* Tìm hiểu cách quản lý và thực hiện các tác vụ trên máy chủ bằng AWS Systems Manager.
* Biết cách kết nối an toàn đến EC2 thông qua Session Manager.
* Làm quen với AWS CloudFormation và phương pháp quản lý cơ sở hạ tầng bằng mã (Infrastructure as Code – IaC).
* Tìm hiểu cách kết hợp AWS Lambda, Amazon S3 và Amazon DynamoDB trong kiến trúc Serverless.
* Tham gia Meetup để học hỏi thêm kiến thức về AI Agent và kinh nghiệm triển khai trong thực tế.

### Các công việc thực hiện trong tuần 8:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tạo VPC, máy chủ EC2 chạy Windows và cấu hình IAM Role cho EC2 để sử dụng AWS Systems Manager. <br> - Tìm hiểu và thực hành sử dụng Patch Manager để tự động cập nhật các bản vá bảo mật và hệ điều hành. <br> - Sử dụng Run Command để thực thi lệnh từ xa trên EC2. | 09/11/2026 | 09/11/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/) |
| 3 | - Tìm hiểu cách sử dụng Session Manager để kết nối và quản lý máy chủ từ xa. <br> - Thực hành kết nối đến EC2 trong Public Subnet và Private Subnet thông qua Session Manager. <br> - Tìm hiểu cách cấu hình IAM Role, VPC Endpoint, lưu nhật ký phiên làm việc trên Amazon S3 và sử dụng Port Forwarding để kết nối RDP đến máy chủ Windows EC2. | 10/11/2026 | 10/11/2026 | [Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| 4 | - Lên văn phòng thực tập. <br> - Tìm hiểu phương pháp quản lý cơ sở hạ tầng bằng mã (Infrastructure as Code – IaC). <br> - Thực hành xây dựng CloudFormation Template, triển khai và quản lý Stack bằng AWS CloudShell và AWS CLI. <br> - Tìm hiểu thêm các tính năng nâng cao của AWS CloudFormation, bao gồm: <br> + Custom Resources. <br> + Mappings. <br> + StackSets. <br> + Drift Detection. | 11/11/2026 | 11/11/2026 | [AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | - Tìm hiểu kiến trúc Serverless Backend kết hợp AWS Lambda, Amazon S3 và Amazon DynamoDB. <br> - Thực hành viết hàm Lambda bằng Node.js để tự động thay đổi kích thước và tối ưu hình ảnh trên Amazon S3. <br> - Sử dụng Python để ghi dữ liệu vào Amazon DynamoDB. <br> - Tìm hiểu cách cấu hình IAM Role và IAM Policy để cấp quyền giữa các dịch vụ và cách kiểm thử hoạt động của hệ thống. | 12/11/2026 | 12/11/2026 | [Lambda, S3, and DynamoDB](https://000078.awsfcaj.com/) |
| 6 | - Tổng hợp lại những kiến thức và nội dung đã thực hành trong tuần 8, bao gồm: <br> + AWS Systems Manager. <br> + Systems Manager Session Manager. <br> + AWS CloudFormation. <br> + Serverless Backend with Lambda, S3, DynamoDB. <br> - Cập nhật nội dung nhật ký thực tập lên website. | 13/11/2026 | 13/11/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |
| 7 | - Tham gia buổi Meetup về AI Agent. <br> - Lắng nghe các diễn giả chia sẻ về quá trình phát triển AI Agent từ Prototype đến Production, những rủi ro khi ứng dụng AI và các tính năng của Amazon Bedrock AgentCore. <br> - Theo dõi phần trình diễn trực tiếp AI Agent. | 14/11/2026 | 14/11/2026 | [Event](https://aws-quangvy-template.vercel.app/vi/4-eventparticipated/4.2-event2/) |

### Kết quả đạt được của tuần 8:

* Tạo được VPC, máy chủ EC2 chạy Windows và cấu hình IAM Role để sử dụng AWS Systems Manager. Qua bài thực hành, em biết cách sử dụng Patch Manager để tự động cập nhật các bản vá bảo mật, hệ điều hành và thực thi lệnh từ xa bằng Run Command.
* Kết nối được đến EC2 trong Public Subnet và Private Subnet thông qua Session Manager mà không cần mở cổng SSH để kết nối trực tiếp.
* Hiểu thêm về cách cấu hình IAM Role, VPC Endpoint, lưu nhật ký phiên làm việc trên Amazon S3 và sử dụng Port Forwarding để kết nối RDP đến máy chủ Windows EC2.
* Viết được CloudFormation Template, triển khai và quản lý Stack bằng AWS CloudShell và AWS CLI. Qua đó, em hiểu thêm về cách quản lý và triển khai cơ sở hạ tầng bằng phương pháp Infrastructure as Code (IaC).
* Làm quen với các tính năng nâng cao của AWS CloudFormation như Custom Resources, Mappings, StackSets và Drift Detection.
* Thực hành viết hàm Lambda bằng Node.js để tự động thay đổi kích thước và tối ưu hình ảnh trên Amazon S3, đồng thời sử dụng Python để ghi dữ liệu vào Amazon DynamoDB.
* Hiểu thêm cách AWS Lambda, Amazon S3 và Amazon DynamoDB kết hợp với nhau trong kiến trúc Serverless. Qua bài thực hành, em cũng hiểu thêm về vai trò của IAM Role, IAM Policy trong việc cấp quyền giữa các dịch vụ và cách kiểm thử hoạt động của hệ thống.
* Tổng hợp những kiến thức đã học và cập nhật nội dung nhật ký thực tập tuần 8 lên website.
* Qua buổi Meetup, em có thêm kiến thức về quá trình xây dựng và triển khai AI Agent, những rủi ro cần lưu ý khi ứng dụng AI và các tính năng của Amazon Bedrock AgentCore. Phần trình diễn trực tiếp cũng giúp em hình dung rõ hơn cách AI Agent được ứng dụng trong thực tế.