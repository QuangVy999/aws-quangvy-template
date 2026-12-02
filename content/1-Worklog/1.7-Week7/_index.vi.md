---
title: "Worklog Tuần 7"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### * Mục tiêu của Tuần 7:

* Tìm hiểu cách giám sát tài nguyên AWS bằng Grafana và CloudWatch.
* Làm quen với Kiro IDE và phương pháp Spec-Driven Development (SDD).
* Tìm hiểu cách quản lý tài nguyên bằng Tags và AWS Resource Groups.
* Học cách phân quyền truy cập tài nguyên EC2 dựa trên Tag.

### * Các công việc thực hiện trong Tuần 7:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu nâng cao giám sát về CloudWatch và Grafana. <br> - Thực hành các bước chuẩn bị bao gồm: <br> + Cấu hình VPC, EC2. <br> + Cài đặt Grafana trên EC2 Linux. <br> + Cấu hình IAM Role và kết nối CloudWatch làm nguồn dữ liệu. <br> + Tạo dashboard để theo dõi các chỉ số tài nguyên. | 02/11/2026 | 02/11/2026 |[CloudWatch and Grafana](https://000029.awsfcaj.com/) |
| 3 | - Làm quen với Kiro IDE, Kiro Specs, Agent Steering và Agent Hooks. <br> - Thực hành xây dựng ứng dụng Todo List theo phương pháp SDD và làm quen với các lệnh Kiro CLI. | 03/11/2026 | 03/11/2026 | [CloudWatch Advanced ](https://000036.awsfcaj.com/)  |
| 4 | - Thực hành thêm, xóa và lọc tài nguyên theo tag bằng AWS Management Console và AWS CLI. <br> - Tìm hiểu cách tạo Resource Group để quản lý các tài nguyên có chung tag. | 04/11/2026 | 04/11/2026 | [Tags and Resource Groups](https://000027.awsfcaj.com/)  |
| 5 | - Tìm hiểu về quản lý truy cập tài nguyên EC2 bằng AWS IAM <br> - Thực hành tạo các bước gồm: <br> + Tạo IAM User. <br> + Tạo IAM Policy. <br> + Tạo IAM Role <br> => Để thiết lập quyền truy cập EC2 theo resource tag và AWS Region. <br> - Tìm hiểu cách áp dụng nguyên tắc cấp quyền tối thiểu. | 05/11/2026 | 05/11/2026 | [IAM and Resource Tags](https://000028.awsfcaj.com/) |
| 6 | - Tổng hợp lại các nội dung đã học ở Tuần 7 và cập nhật lên website gồm: <br> + CloudWatch and Grafana. <br> + CloudWatch Advanced về Kiro. <br> + Tags and Resource Groups. <br> + IAM and Resource Tags. | 06/11/2026 | 06/11/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template)  |

### * Kết quả đạt được của Tuần 7:

* Thực hành cài đặt Grafana trên EC2 Linux, kết nối CloudWatch và tạo dashboard để theo dõi các chỉ số tài nguyên AWS.
* Thực hành xây dựng ứng dụng Todo List bằng Kiro IDE theo các bước xác định yêu cầu, thiết kế và thực hiện nhiệm vụ trong phương pháp SDD.
* Làm quen với Kiro Specs, Agent Steering, Agent Hooks và các câu lệnh cơ bản của Kiro CLI.
* Thực hành gắn tag, lọc tài nguyên và làm quen với cách tạo AWS Resource Group dựa trên tag để quản lý tập trung.
* Thực hành xây dựng IAM Policy có điều kiện theo tag và Region để giới hạn quyền truy cập EC2, qua đó hiểu rõ hơn nguyên tắc cấp quyền tối thiểu.
