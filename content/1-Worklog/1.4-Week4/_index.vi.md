---
title: "Worklog Tuần 4"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu của tuần 4:

* Tìm hiểu cách triển khai Docker Container trên Amazon Lightsail.
* Hiểu cách sử dụng EC2 Auto Scaling để tự động điều chỉnh số lượng máy chủ EC2 và Elastic Load Balancing (ELB) để phân phối lưu lượng.
* Làm quen với cách giám sát tài nguyên và nhật ký hoạt động bằng Amazon CloudWatch.
* Tìm hiểu Amazon Route 53 và cách xây dựng hệ thống Hybrid DNS.

### Các công việc thực hiện trong tuần 4:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành triển khai Nginx từ container image công khai trên Amazon Lightsail Containers. <br> - Tìm hiểu cách xây dựng Docker image bằng AWS CloudShell và đẩy image lên Lightsail Containers. | 12/10/2026 | 12/10/2026 | [Amazon Lightsail <br> Containers](https://000046.awsfcaj.com/) |
| 3 | - Thực hành tạo Launch Template và Auto Scaling Group cho EC2. <br> - Cấu hình Load Balancer để phân phối lưu lượng giữa các EC2. <br> - Tìm hiểu cơ chế tự động tăng hoặc giảm số lượng EC2. | 13/10/2026 | 13/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | - Đến văn phòng thực tập. <br> - Thực hành giám sát các chỉ số và nhật ký hoạt động của EC2 thông qua: <br> + CloudWatch Metrics. <br> + CloudWatch Logs. <br> + CloudWatch Agent. | 14/10/2026 | 14/10/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 5 | - Tìm hiểu cách xây dựng hệ thống Hybrid DNS bằng cách tích hợp hệ thống DNS On-premises với Amazon Route 53. <br> - Thực hành cấu hình các thành phần của Route 53 Resolver theo hướng dẫn, bao gồm: <br> + Inbound Endpoint. <br> + Outbound Endpoint. <br> + Resolver Rules. <br> - Tìm hiểu cách kết nối thông qua RDGW, triển khai Microsoft Active Directory (AD) và thiết lập DNS trong bài thực hành. | 15/10/2026 | 15/10/2026 | [Amazon Route 53](https://000010.awsfcaj.com/) |
| 6 | - Tổng hợp lại những kiến thức và nội dung đã thực hành trong tuần 4, bao gồm: <br> + Amazon Lightsail Containers. <br> + EC2 Auto Scaling. <br> + Amazon CloudWatch. <br> + Amazon Route 53. <br> - Cập nhật nội dung nhật ký thực tập lên website. | 16/10/2026 | 16/10/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Kết quả đạt được của tuần 4:

* Triển khai được Nginx dưới dạng container trên Amazon Lightsail Containers, đồng thời làm quen với quy trình xây dựng Docker image bằng AWS CloudShell và đẩy image lên Lightsail.
* Tạo được Launch Template, Auto Scaling Group và cấu hình Load Balancer. Qua bài thực hành, em hiểu thêm về cách hệ thống tự động điều chỉnh số lượng EC2 và phân phối lưu lượng giữa các máy chủ.
* Biết cách sử dụng CloudWatch Metrics, CloudWatch Logs và CloudWatch Agent để theo dõi các chỉ số và nhật ký hoạt động của EC2.
* Thực hành cấu hình Inbound Endpoint, Outbound Endpoint và Resolver Rules trên Route 53 Resolver, qua đó hiểu thêm về cách tích hợp và phân giải DNS giữa môi trường On-premises và AWS.
* Làm quen với cách kết nối thông qua RDGW và hiểu thêm về vai trò của Microsoft Active Directory (AD) trong bài thực hành tích hợp hệ thống DNS.
* Tổng hợp những kiến thức đã học và cập nhật nội dung nhật ký thực tập tuần 4 lên website.