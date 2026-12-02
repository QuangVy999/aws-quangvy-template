---
title: "Worklog Tuần 4"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### * Mục tiêu của Tuần 4:

* Tìm hiểu cách triển khai Docker Container trên Amazon Lightsail.
* Tìm hiểu cơ chế tự động mở rộng và cân bằng tải trên EC2.
* Làm quen với cách giám sát tài nguyên bằng Amazon CloudWatch.
* Tìm hiểu Amazon Route 53 và cách thiết lập Hybrid DNS.

### * Các công việc thực hiện trong Tuần 4:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành triển khai Nginx từ container image công khai trên Amazon Lightsail Containers. <br> - Tìm hiểu cách xây dựng Docker image bằng CloudShell và đẩy image lên Lightsail. | 12/10/2026 | 12/10/2026 | [Amazon Lightsail <br> Containers](https://000046.awsfcaj.com/) |
| 3 | - Thực hành tạo Launch Template và Auto Scaling Group cho EC2. <br> - Cấu hình Load Balancer và tìm hiểu cơ chế tăng, giảm số lượng máy chủ. | 13/10/2026 | 13/10/2026 |[ EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | - Lên văn phòng thực tập. <br> - Thực hành theo dõi các chỉ số, nhật ký của EC2 bằng: <br> + CloudWatch Metrics. <br> + CloudWatch Logs. <br> + CloudWatch Agent. | 14/10/2026 | 14/10/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 5 | - Tìm hiểu cách xây dựng Hybrid DNS với Amazon Route 53. <br> - Thực hành theo hướng dẫn cấu hình : <br> + Inbound Endpoint. <br> + Outbound Endpoint. <br> + Resolver Rules. <br> - Tìm hiểu thao tác kết nối RDGW, Microsoft AD và thiết lập    DNS. | 15/10/2026 | 15/10/2026 |[Amazon Route 53](https://000010.awsfcaj.com/)|
| 6 | - Tổng hợp lại các nội dung đã học ở Tuần 4 và cập nhật lên website gồm: <br> + Amazon Lightsail. <br> + EC2 Auto Scaling. <br> + Amazon CloudWatch. <br> + Amazon Route 53. | 16/10/2026 | 16/10/2026 |[GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### * Kết quả đạt được của Tuần 4:

* Đã thực hành triển khai Nginx dưới dạng container trên Lightsail; làm quen với quy trình xây dựng và đẩy Docker image từ CloudShell.
* Thực hành tạo Launch Template, Auto Scaling Group và cấu hình Load Balancer để tìm hiểu cách mở rộng và phân phối lưu lượng giữa các EC2.
* Thực hành sử dụng CloudWatch Metrics, Logs và Agent để theo dõi chỉ số và nhật ký hoạt động của EC2.
* Làm quen với các bước xây dựng Hybrid DNS bằng Route 53 Resolver, cấu hình các endpoint và quy tắc phân giải DNS.
* Nắm được cách kết nối RDGW và vai trò của Microsoft AD trong bài thực hành tích hợp hệ thống DNS.
