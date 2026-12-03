---
title: "Worklog Tuần 7"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu của tuần 7:

* Tìm hiểu cách giám sát tài nguyên AWS bằng Amazon CloudWatch kết hợp với Grafana.
* Làm quen với Kiro IDE và phương pháp phát triển phần mềm dựa trên đặc tả (Spec-Driven Development – SDD).
* Biết cách sử dụng Tag và AWS Resource Groups để quản lý tài nguyên AWS.
* Tìm hiểu cách phân quyền truy cập tài nguyên EC2 dựa trên Tag và AWS Region.

### Các công việc thực hiện trong tuần 7:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách giám sát tài nguyên AWS bằng Amazon CloudWatch kết hợp với Grafana. <br> - Thực hành triển khai và cấu hình các thành phần, bao gồm: <br> + Cấu hình VPC và EC2. <br> + Cài đặt Grafana trên EC2 chạy Linux. <br> + Cấu hình IAM Role và thiết lập CloudWatch làm nguồn dữ liệu cho Grafana. <br> + Tạo Dashboard để theo dõi các chỉ số tài nguyên AWS. | 02/11/2026 | 02/11/2026 | [CloudWatch and Grafana](https://000029.awsfcaj.com/) |
| 3 | - Làm quen với Kiro IDE và các tính năng Kiro Specs, Agent Steering và Agent Hooks. <br> - Thực hành xây dựng ứng dụng Todo List theo phương pháp Spec-Driven Development (SDD), từ bước xác định yêu cầu, thiết kế đến thực hiện các nhiệm vụ phát triển ứng dụng. <br> - Làm quen với các câu lệnh cơ bản của Kiro CLI. | 03/11/2026 | 03/11/2026 | [Kiro IDE and CLI](https://000036.awsfcaj.com/) |
| 4 | - Lên văn phòng thực tập. <br> - Tìm hiểu vai trò của Tags và AWS Resource Groups trong việc tổ chức, phân loại và quản lý tài nguyên AWS. <br> - Thực hành thêm, xóa Tag và lọc tài nguyên dựa trên Tag bằng AWS Management Console và AWS CLI. <br> - Tìm hiểu cách tạo Resource Group để quản lý tập trung các tài nguyên có chung Tag. | 04/11/2026 | 04/11/2026 | [Tags and Resource Groups](https://000027.awsfcaj.com/) |
| 5 | - Tìm hiểu cách quản lý quyền truy cập tài nguyên EC2 bằng AWS IAM. <br> - Thực hành tạo và cấu hình các thành phần, bao gồm: <br> + IAM User. <br> + IAM Policy. <br> + IAM Role. <br> - Thiết lập quyền truy cập tài nguyên EC2 dựa trên Resource Tag và AWS Region. <br> - Kiểm tra quyền truy cập tài nguyên EC2 sau khi thiết lập các điều kiện phân quyền và tìm hiểu cách áp dụng nguyên tắc cấp quyền tối thiểu. | 05/11/2026 | 05/11/2026 | [IAM and Resource Tags](https://000028.awsfcaj.com/) |
| 6 | - Tổng hợp lại những kiến thức và nội dung đã thực hành trong tuần 7, bao gồm: <br> + Amazon CloudWatch và Grafana. <br> + Kiro IDE và Spec-Driven Development (SDD). <br> + Tags and Resource Groups. <br> + IAM and Resource Tags. <br> - Cập nhật nội dung nhật ký thực tập lên website. | 06/11/2026 | 06/11/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Kết quả đạt được của tuần 7:

* Cài đặt được Grafana trên EC2 chạy Linux, cấu hình IAM Role và kết nối Amazon CloudWatch làm nguồn dữ liệu cho Grafana.
* Tạo được Dashboard trên Grafana để theo dõi các chỉ số tài nguyên AWS. Qua bài thực hành, em hiểu thêm cách kết hợp CloudWatch với Grafana để giám sát hệ thống một cách trực quan.
* Thực hành xây dựng ứng dụng Todo List bằng Kiro IDE theo phương pháp SDD, từ bước xác định yêu cầu, thiết kế đến thực hiện các nhiệm vụ phát triển ứng dụng.
* Làm quen với Kiro Specs, Agent Steering, Agent Hooks và biết cách sử dụng một số câu lệnh cơ bản của Kiro CLI.
* Biết cách thêm, xóa Tag và lọc tài nguyên AWS bằng AWS Management Console và AWS CLI. Đồng thời, em hiểu thêm cách sử dụng Tags và AWS Resource Groups để tổ chức, phân loại và quản lý tập trung các tài nguyên có chung Tag.
* Thực hành tạo IAM User, IAM Role và xây dựng IAM Policy có điều kiện dựa trên Resource Tag và AWS Region để giới hạn quyền truy cập tài nguyên EC2.
* Qua bài thực hành AWS IAM, em biết cách kiểm tra quyền truy cập tài nguyên EC2 sau khi thiết lập các điều kiện phân quyền và hiểu rõ hơn cách áp dụng nguyên tắc cấp quyền tối thiểu.
* Tổng hợp những kiến thức đã học và cập nhật nội dung nhật ký thực tập tuần 7 lên website.