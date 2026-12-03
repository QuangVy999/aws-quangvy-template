---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

> **Lưu ý:** Những công việc chưa hoàn thành trong tuần 11 được ghi dưới dạng dự kiến và sẽ được cập nhật sau khi thực hiện.

### Mục tiêu của tuần 11:

* Rà soát, hoàn thiện và nộp báo cáo Workshop đúng thời hạn.
* Tìm hiểu AWS Serverless Application Model (AWS SAM) và cách triển khai ứng dụng Serverless.
* Tìm hiểu cách sử dụng Amazon Cognito để quản lý và xác thực người dùng trong ứng dụng.
* Tìm hiểu cách kết hợp Amazon SQS và Amazon SNS để xử lý đơn hàng và gửi thông báo.
* Hiểu rõ hơn cách các dịch vụ AWS kết hợp với nhau trong quá trình xây dựng và phát triển ứng dụng Serverless.

### Các công việc thực hiện trong tuần 11:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cùng các thành viên trong nhóm rà soát và hoàn thiện nội dung Workshop. <br> - Kiểm tra lại nội dung website báo cáo thực tập. <br> - Nộp báo cáo Workshop đúng thời hạn. | 30/11/2026 | 30/11/2026 | [Workshop](https://aws-quangvy-template.vercel.app/) |
| 3 | - Tìm hiểu AWS Serverless Application Model (AWS SAM) và cách sử dụng SAM Template để triển khai ứng dụng Serverless. <br> - Tìm hiểu mối liên hệ giữa AWS SAM và AWS CloudFormation. <br> - Tìm hiểu và thực hành theo hướng dẫn các nội dung: <br> + Chuẩn bị môi trường và các công cụ cần thiết. <br> + Xây dựng và chỉnh sửa SAM Template. <br> + Tạo S3 Bucket và triển khai Frontend dưới dạng website tĩnh. <br> + Tạo bảng DynamoDB để lưu trữ dữ liệu. <br> + Xây dựng và triển khai các hàm Lambda để đọc, ghi, xóa dữ liệu và thay đổi kích thước hình ảnh. <br> + Cấu hình API Gateway với các phương thức GET, POST và DELETE. <br> + Kiểm thử các API bằng Postman. <br> + Tích hợp API với Frontend và kiểm tra hoạt động của ứng dụng. | 01/12/2026 | 01/12/2026 | [Serverless - Deploying Applications with SAM](https://000080.awsfcaj.com/) |
| 4 | - Lên văn phòng thực tập. <br> - Tìm hiểu về Amazon Cognito và cơ chế xác thực người dùng trong ứng dụng Serverless. <br> - Tìm hiểu cách bổ sung chức năng xác thực vào dự án AWS SAM từ bài lab trước. <br> - Tìm hiểu và thực hành theo hướng dẫn các nội dung: <br> + Tạo và cấu hình Cognito User Pool. <br> + Tìm hiểu Cognito App Client, Client ID và Client Secret. <br> + Bổ sung các tham số Cognito vào SAM Template. <br> + Xây dựng hàm Lambda Register để đăng ký tài khoản. <br> + Xây dựng hàm Lambda Confirm để xác nhận email. <br> + Xây dựng hàm Lambda Login để xác thực người dùng và trả về JWT. <br> + Tích hợp các hàm Lambda với API Gateway. <br> + Kiểm tra luồng đăng ký, xác nhận email và đăng nhập trên Frontend. | 02/12/2026 | 02/12/2026 | [Serverless - Authentication with Amazon Cognito](https://000081.awsfcaj.com/) |
| 5 | - Lên văn phòng thực tập theo nội dung sổ nhật ký. <br> - Dự kiến tìm hiểu về Amazon Simple Queue Service (Amazon SQS) và Amazon Simple Notification Service (Amazon SNS). <br> - Tìm hiểu cách kết hợp hai dịch vụ để xử lý đơn hàng và gửi thông báo trong ứng dụng Serverless. <br> - Các nội dung dự kiến thực hành theo hướng dẫn, bao gồm: <br> + Chuẩn bị môi trường Frontend và Backend. <br> + Tạo SQS Queue để tiếp nhận thông tin đơn hàng. <br> + Tạo SNS Topic để gửi thông báo. <br> + Tạo bảng OrdersTable trên Amazon DynamoDB. <br> + Xây dựng hàm Lambda checkout_order để tiếp nhận đơn hàng. <br> + Xây dựng hàm Lambda order_management để quản lý đơn hàng. <br> + Xây dựng hàm Lambda handle_order để xử lý đơn hàng. <br> + Xây dựng hàm Lambda delete_order để xóa đơn hàng. <br> + Tích hợp các hàm Lambda với API Gateway. <br> + Tìm hiểu cơ chế gửi thông báo cho quản trị viên khi có đơn hàng mới. <br> + Kiểm tra hoạt động của ứng dụng trên giao diện website. | 03/12/2026 | 03/12/2026 (Dự kiến) | [Serverless - Processing Orders with SQS and SNS](https://000083.awsfcaj.com/) |
| 6 | - Dự kiến tổng hợp lại những kiến thức và nội dung đã tìm hiểu, thực hành trong tuần 11, bao gồm: <br> + Serverless - Deploying Applications with SAM. <br> + Serverless - Authentication with Amazon Cognito. <br> + Serverless - Processing Orders with SQS and SNS. <br> - Viết và cập nhật nội dung nhật ký thực tập tuần 11 lên website. | 04/12/2026 | 04/12/2026 (Dự kiến) | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Kết quả đạt được của tuần 11:

* Cùng các thành viên trong nhóm rà soát, hoàn thiện nội dung Workshop và website báo cáo thực tập, đồng thời nộp báo cáo đúng thời hạn.
* Hiểu thêm về AWS SAM, cách xây dựng SAM Template và cách AWS SAM hỗ trợ đơn giản hóa quá trình triển khai ứng dụng Serverless thông qua AWS CloudFormation.
* Thực hành triển khai Frontend dưới dạng website tĩnh trên Amazon S3, tạo bảng DynamoDB và xây dựng các hàm Lambda để xử lý dữ liệu và hình ảnh của ứng dụng.
* Thực hành cấu hình API Gateway với các phương thức GET, POST và DELETE, kiểm thử API bằng Postman và tích hợp API với Frontend.
* Làm quen với cách tạo và cấu hình Amazon Cognito User Pool, App Client và các tham số Cognito trong SAM Template.
* Thực hành xây dựng các hàm Lambda phục vụ chức năng đăng ký, xác nhận email và đăng nhập, đồng thời tìm hiểu cách tích hợp với API Gateway và kiểm tra luồng xác thực trên Frontend.
* Hiểu thêm về cơ chế xác thực bằng JWT và cách Amazon Cognito kết hợp với AWS Lambda, Amazon API Gateway trong ứng dụng Serverless.

### Kết quả kỳ vọng đối với các công việc chưa hoàn thành:

* Hiểu được vai trò của Amazon SQS trong việc tiếp nhận thông điệp và Amazon SNS trong việc gửi thông báo khi có đơn hàng mới.
* Biết cách tạo SQS Queue, SNS Topic, bảng DynamoDB và xây dựng các hàm Lambda phục vụ việc tiếp nhận, quản lý, xử lý và xóa đơn hàng.
* Biết cách tích hợp các hàm Lambda với API Gateway, gửi thông báo cho quản trị viên và kiểm tra hoạt động của ứng dụng trên giao diện website.
* Củng cố những kiến thức đã học ở các tuần trước và hiểu rõ hơn cách kết hợp nhiều dịch vụ AWS để xây dựng một ứng dụng Serverless.
* Tổng hợp những kiến thức đã học, thực hành và cập nhật nội dung nhật ký thực tập tuần 11 lên website.