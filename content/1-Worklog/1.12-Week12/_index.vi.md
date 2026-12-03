---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

> **Lưu ý:** Các công việc trong tuần 12 được ghi dưới dạng dự kiến và sẽ được cập nhật dựa trên quá trình thực hiện thực tế.

### Mục tiêu của tuần 12:

* Tìm hiểu về CI/CD và cách tự động hóa quá trình triển khai ứng dụng Container trên Amazon ECS.
* Tìm hiểu cách giám sát và quản lý nhật ký hoạt động của Container bằng Amazon CloudWatch và FireLens.
* Tìm hiểu cách triển khai website tĩnh trên Amazon S3 sử dụng HTTPS kết hợp với Amazon Route 53, AWS Certificate Manager và Amazon CloudFront.
* Tổng hợp những kiến thức và kỹ năng đã tích lũy trong quá trình thực tập.
* Rà soát và hoàn thiện báo cáo thực tập.

### Các công việc dự kiến thực hiện trong tuần 12:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu về CI/CD và vai trò của CI/CD trong quá trình phát triển và triển khai ứng dụng. <br> - Tìm hiểu cách chuẩn bị hạ tầng để triển khai CI/CD trên Amazon ECS, bao gồm: <br> + Amazon VPC. <br> + Amazon RDS. <br> + Amazon ECR. <br> + Amazon Cloud Map. <br> + ECS Cluster. <br> + Application Load Balancer. <br> - Tìm hiểu các nội dung theo bài lab: <br> + Triển khai CI/CD bằng GitLab, cấu hình GitLab Runner, IAM Role và chạy Pipeline. <br> + Triển khai CI/CD bằng GitHub Actions. <br> + Tạo AWS CodeBuild Project cho Frontend và Backend. <br> + Tìm hiểu cách kết hợp Amazon ECR, Amazon ECS và AWS CodeDeploy để tự động hóa quá trình triển khai ứng dụng. <br> + Giám sát hoạt động của Container bằng CloudWatch Container Insights. <br> + Tạo S3 Bucket lưu trữ nhật ký, cấu hình IAM Role cho ECS Task và sử dụng FireLens để chuyển nhật ký hoạt động đến Amazon S3. | 07/12/2026 | 07/12/2026 | [Deploying CI/CD with ECS Container](https://000017.awsfcaj.com/) |
| 3 | - Tìm hiểu cách triển khai website tĩnh trên Amazon S3 sử dụng HTTPS. <br> - Tìm hiểu các bước triển khai và cấu hình theo bài lab, bao gồm: <br> + Chuẩn bị môi trường và các tài nguyên cần thiết. <br> + Đăng ký tên miền và tạo Hosted Zone bằng Amazon Route 53. <br> + Yêu cầu chứng chỉ SSL/TLS bằng AWS Certificate Manager (ACM) tại Region N. Virginia (us-east-1). <br> + Tạo và cấu hình CloudFront Distribution để truy cập website qua HTTPS. <br> + Tìm hiểu cách dọn dẹp tài nguyên sau khi thực hành. <br> - Tìm hiểu vai trò của chứng chỉ SSL/TLS trong việc mã hóa dữ liệu khi truyền tải giữa người dùng và website. | 08/12/2026 | 08/12/2026 | [Serverless - Set Up an S3 Static SSL Website](https://000137.awsfcaj.com/) |
| 4 | - Tổng hợp tài liệu, hình ảnh minh chứng và những kiến thức đã học trong quá trình thực tập. <br> - Hoàn thiện nội dung báo cáo thực tập, tập trung vào: <br> + Giới thiệu dự án Cloud Library. <br> + Sơ đồ kiến trúc hệ thống. <br> + Các dịch vụ AWS được sử dụng trong dự án. <br> + Quy trình triển khai hệ thống trên AWS. | 09/12/2026 | 09/12/2026 | Báo cáo thực tập |
| 5 | - Rà soát và chỉnh sửa nội dung báo cáo thực tập. <br> - Đối chiếu nội dung giữa báo cáo thực tập, sổ nhật ký và website Workshop. <br> - Kiểm tra các thuật ngữ chuyên môn, hình ảnh minh chứng và bổ sung những nội dung còn thiếu. | 10/12/2026 | 10/12/2026 | Báo cáo thực tập |
| 6 | - Tổng hợp lại những kiến thức và công việc trong tuần 12, bao gồm: <br> + Deploying CI/CD with ECS Container. <br> + Serverless - Set Up an S3 Static SSL Website. <br> + Rà soát và hoàn thiện báo cáo thực tập. <br> - Viết và cập nhật nội dung nhật ký thực tập tuần 12 lên website. <br> - Tổng kết và tự đánh giá những kiến thức, kỹ năng đã tích lũy trong quá trình thực tập. | 11/12/2026 | 11/12/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Kết quả kỳ vọng của tuần 12:

* Hiểu rõ hơn về quy trình CI/CD và cách tự động hóa quá trình xây dựng, triển khai ứng dụng Container trên Amazon ECS.
* Làm quen với cách xây dựng quy trình CI/CD bằng GitLab, GitHub Actions và AWS CodeBuild.
* Hiểu được cách Amazon ECR, Amazon ECS và AWS CodeDeploy kết hợp với nhau trong quá trình triển khai ứng dụng.
* Biết cách sử dụng CloudWatch Container Insights để giám sát hoạt động của Container và cấu hình FireLens để chuyển nhật ký hoạt động đến Amazon S3.
* Hiểu được cách kết hợp Amazon S3, Amazon Route 53, AWS Certificate Manager (ACM) và Amazon CloudFront để triển khai website tĩnh sử dụng HTTPS.
* Biết cách thiết lập tên miền, tạo Hosted Zone, yêu cầu chứng chỉ SSL/TLS và cấu hình CloudFront Distribution.
* Hiểu thêm về vai trò của chứng chỉ SSL/TLS trong việc bảo mật dữ liệu khi truyền tải giữa người dùng và website.
* Tổng hợp được những kiến thức về AWS và kinh nghiệm tích lũy từ quá trình thực hiện dự án Cloud Library.
* Hoàn thiện báo cáo thực tập, đảm bảo nội dung thống nhất với sổ nhật ký và website Workshop.
* Hoàn thiện nội dung nhật ký thực tập của 12 tuần trên website.
* Nhìn lại quá trình học tập, tự đánh giá những kiến thức và kỹ năng đã tích lũy, đồng thời xác định những nội dung bản thân cần tiếp tục cải thiện.