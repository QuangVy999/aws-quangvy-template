---
title: "Worklog Tuần 6"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### * Mục tiêu của Tuần 6:

* Tìm hiểu thêm các tính năng nâng cao của Amazon CloudFront.
* Làm quen với AWS Managed Microsoft AD.
* Tìm hiểu cách di chuyển máy ảo với AWS VM Import/Export.
* Học cách sử dụng AWS Lambda để tối ưu chi phí vận hành EC2.

### * Các công việc thực hiện trong Tuần 6:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu về CloudFront nâng cao với Lambda@Edge và thao tác chuẩn bị các bước gồm: <br> + Tạo VPC, EC2, S3. <br> + Tạo CloudFront distribution. <br> + Trang lỗi tùy chỉnh. <br> + Tạo Origin Group. <br> + Response Headers. <br> + Tạo cache behavior. <br> + Tạo Lambda@Edge Function và triển khai đến CloudFront. <br> - Tìm hiểu cơ chế CDN, bộ nhớ đệm tại edge location và Lambda@Edge. | 26/10/2026 | 26/10/2026 | [CloudFront and <br> Lambda@Edge](https://000130.awsfcaj.com/) |
| 3 | - Tìm hiểu mô hình trách nhiệm chia sẻ và các nhóm quyền quản trị trong AWS Managed Microsoft AD. <br> - Thực hành cấu hình EC2 tham gia domain và kiểm tra kết nối giữa các máy chủ. | 27/10/2026 | 27/10/2026 | [ AWS Managed Microsoft AD](https://000095.awsfcaj.com/) |
| 4 | - Thực hành chuẩn bị máy ảo bằng VMware Workstation. <br> - Tìm hiểu và thực hành quy trình VM Import/Export với AWS CLI và Amazon S3. | 28/10/2026 | 28/10/2026 |  [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| 5 | - Thực hành gắn tag cho EC2, tạo IAM Role và viết hàm Lambda bằng Python để khởi động, dừng EC2 theo lịch trình. <br> - Tìm hiểu cách gửi thông báo trạng thái qua Slack. | 29/10/2026 | 29/10/2026 |  [ AWS Lambda](https://000022.awsfcaj.com/) |
| 6 | - Tổng hợp lại các nội dung đã học ở Tuần 6 và sự kiện ở Tuần 5 cập nhật lên website gồm: <br> + CloudFront and Lambda@Edge <br> + AWS Managed Microsoft AD <br> + AWS VM Import/Export <br> + AWS Lambda  | 30/10/2026 | 30/10/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### * Kết quả đạt được của Tuần 6:

* Thực hành cấu hình CloudFront distribution, origin group, cache behavior, response headers và trang lỗi tùy chỉnh; hiểu rõ hơn cách lưu nội dung vào bộ nhớ đệm tại edge location.
* Làm quen với cách sử dụng Lambda@Edge trong quá trình phân phối nội dung của CloudFront.
* Thực hành cấu hình EC2 tham gia domain của AWS Managed Microsoft AD và kiểm tra kết nối giữa các máy chủ.
* Thực hành chuẩn bị máy ảo trên VMware Workstation và các bước Import/Export với AWS CLI, Amazon S3.
* Thực hành tạo IAM Role, gắn tag và viết hàm Lambda bằng Python để tự động khởi động, dừng EC2 theo lịch; tìm hiểu cách thông báo trạng thái qua Slack.
* Qua bài thực hành Lambda, hiểu thêm cách tự động hóa tác vụ vận hành nhằm hạn chế chi phí không cần thiết.
