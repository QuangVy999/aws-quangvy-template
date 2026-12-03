---
title: "Worklog Tuần 6"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu của tuần 6:

* Tìm hiểu các tính năng nâng cao của Amazon CloudFront và cách sử dụng Lambda@Edge.
* Làm quen với AWS Managed Microsoft AD và cách cấu hình EC2 tham gia domain.
* Tìm hiểu quy trình di chuyển máy ảo với AWS VM Import/Export.
* Biết cách sử dụng AWS Lambda để tự động hóa việc khởi động, dừng EC2 nhằm tối ưu chi phí vận hành.

### Các công việc thực hiện trong tuần 6:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu các tính năng nâng cao của Amazon CloudFront kết hợp với Lambda@Edge. <br> - Thực hành triển khai và cấu hình các thành phần, bao gồm: <br> + Tạo VPC, EC2 Instance và S3 Bucket. <br> + Tạo CloudFront Distribution. <br> + Cấu hình trang lỗi tùy chỉnh. <br> + Tạo Origin Group. <br> + Cấu hình Response Headers. <br> + Tạo Cache Behavior. <br> + Tạo hàm Lambda@Edge và liên kết với CloudFront. <br> - Tìm hiểu cơ chế hoạt động của CDN, bộ nhớ đệm tại Edge Location và vai trò của Lambda@Edge. | 26/10/2026 | 26/10/2026 | [CloudFront and <br> Lambda@Edge](https://000130.awsfcaj.com/) |
| 3 | - Tìm hiểu mô hình trách nhiệm chia sẻ và các nhóm quyền quản trị trong AWS Managed Microsoft AD. <br> - Tìm hiểu cách triển khai AWS Managed Microsoft AD. <br> - Thực hành cấu hình EC2 tự động tham gia domain của AWS Managed Microsoft AD và kiểm tra kết nối giữa các máy chủ. | 27/10/2026 | 27/10/2026 | [AWS Managed Microsoft AD](https://000095.awsfcaj.com/) |
| 4 | - Tìm hiểu cách di chuyển máy ảo từ môi trường On-premises lên AWS. <br> - Thực hành chuẩn bị máy ảo bằng VMware Workstation. <br> - Tìm hiểu và thực hiện các bước Import/Export máy ảo với Amazon EC2 thông qua AWS CLI và Amazon S3. | 28/10/2026 | 28/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| 5 | - Thực hành gắn Tag cho EC2 và tạo IAM Role. <br> - Viết hàm Lambda bằng Python để tự động khởi động và dừng EC2 theo lịch trình. <br> - Tìm hiểu cách cấu hình Slack để kích hoạt tác vụ và gửi thông báo trạng thái hoạt động của EC2. | 29/10/2026 | 29/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/) |
| 6 | - Tổng hợp lại những kiến thức và nội dung đã thực hành trong tuần 6, bao gồm: <br> + Amazon CloudFront và Lambda@Edge. <br> + AWS Managed Microsoft AD. <br> + AWS VM Import/Export. <br> + AWS Lambda. <br> - Cập nhật nội dung nhật ký thực tập tuần 6 và bài thu hoạch sự kiện đã tham gia trong tuần 5 lên website. | 30/10/2026 | 30/10/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Kết quả đạt được của tuần 6:

* Thực hành tạo VPC, EC2 Instance và S3 Bucket để chuẩn bị các tài nguyên cần thiết cho bài lab CloudFront nâng cao.
* Cấu hình được CloudFront Distribution, Origin Group, Cache Behavior, Response Headers và trang lỗi tùy chỉnh. Qua bài thực hành, em hiểu thêm về cơ chế lưu trữ nội dung trong bộ nhớ đệm tại Edge Location.
* Thực hành tạo hàm Lambda@Edge và liên kết với CloudFront, từ đó hiểu thêm vai trò của Lambda@Edge trong quá trình phân phối nội dung.
* Hiểu thêm về mô hình trách nhiệm chia sẻ, các nhóm quyền quản trị và cách triển khai AWS Managed Microsoft AD. Thực hành cấu hình EC2 tự động tham gia domain và kiểm tra kết nối giữa các máy chủ.
* Biết cách chuẩn bị máy ảo trên VMware Workstation và thực hiện các bước Import/Export máy ảo với Amazon EC2 bằng AWS CLI và Amazon S3. Qua đó, em hiểu thêm về quy trình di chuyển máy ảo từ môi trường On-premises lên AWS.
* Tạo được IAM Role, gắn Tag cho EC2 và viết hàm Lambda bằng Python để tự động khởi động, dừng EC2 theo lịch trình.
* Hiểu thêm về cách cấu hình Slack để kích hoạt tác vụ và gửi thông báo trạng thái hoạt động của EC2. Qua bài thực hành Lambda, em hiểu được cách tự động hóa các công việc vận hành để hạn chế chi phí phát sinh không cần thiết.
* Tổng hợp những kiến thức đã học, cập nhật nhật ký thực tập tuần 6 và bài thu hoạch sự kiện tuần 5 lên website.