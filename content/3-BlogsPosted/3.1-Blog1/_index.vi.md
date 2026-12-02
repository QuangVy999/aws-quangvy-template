---
title: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tìm hiểu Amazon S3 <br> ứng dụng lưu trữ tài liệu, hình ảnh sách trong <br> Cloud Library Management System

## 1. Tổng quan về Amazon S3

Amazon S3 (Amazon Simple Storage Service) là dịch vụ lưu trữ đối tượng (Object Storage) do AWS cung cấp. Dịch vụ này cho phép lưu trữ và truy xuất nhiều loại dữ liệu như hình ảnh, tài liệu PDF, video, file sao lưu và những nội dung khác.

Amazon S3 được thiết kế với khả năng mở rộng linh hoạt, độ bền dữ liệu cao và mô hình chi phí dựa trên mức sử dụng.

Khác với cơ sở dữ liệu dùng để quản lý thông tin có cấu trúc, Amazon S3 tập trung vào việc lưu trữ và quản lý các đối tượng dữ liệu.

### Một số khái niệm cơ bản trong Amazon S3

- **Bucket:** Là nơi chứa các Object. Khi sử dụng Amazon S3, chúng ta cần có Bucket để lưu trữ các file.

- **Object:** Là dữ liệu được lưu trong Bucket, chẳng hạn như một file PDF hoặc ảnh bìa sách. Mỗi Object bao gồm nội dung dữ liệu và các thông tin liên quan (Metadata).

- **Object Key:** Là tên định danh duy nhất của một Object trong Bucket.

Ví dụ, trong hệ thống thư viện, có thể tổ chức file theo những Object Key như sau:

    books/covers/book001.jpg
    books/pdfs/book001.pdf
    authors/submissions/book002.pdf

Đây là một ví dụ minh họa về cách tổ chức Object Key khi áp dụng Amazon S3 vào hệ thống thư viện trực tuyến.

- **Storage Class:** Amazon S3 cung cấp nhiều lớp lưu trữ khác nhau để đáp ứng nhu cầu truy cập và tối ưu chi phí. Việc lựa chọn Storage Class cần dựa trên tần suất sử dụng, thời gian lưu trữ và yêu cầu truy xuất dữ liệu.

## 2. Nhu cầu lưu trữ file trong Cloud Library

Cloud Library Management System là dự án nhóm xây dựng hệ thống quản lý thư viện và hỗ trợ người dùng đọc sách trực tuyến.

Trong quá trình tìm hiểu và thực hiện dự án, em nhận thấy dữ liệu trong hệ thống có thể được chia thành hai nhóm chính.

### Dữ liệu thông tin sách

Bao gồm:

- Mã sách.
- Tên sách.
- Tác giả.
- Thể loại.
- Mô tả.
- Những thông tin nghiệp vụ khác.

Đây là những dữ liệu có thể được quản lý bằng Amazon DynamoDB.

### Dữ liệu dạng file

Bao gồm:

- Ảnh bìa sách.
- Tài liệu PDF.
- Tài liệu do tác giả gửi lên.
- Những file khác được tải lên trong quá trình sử dụng hệ thống.

Đối với nhóm dữ liệu thứ hai, Amazon S3 là một giải pháp lưu trữ phù hợp để nghiên cứu vì được thiết kế để quản lý các Object thay vì các bản ghi dữ liệu nghiệp vụ.

Việc tách thông tin sách và nội dung file cũng giúp phân chia trách nhiệm giữa các thành phần của hệ thống rõ ràng hơn, đồng thời tạo điều kiện thuận lợi cho việc quản lý và mở rộng hệ thống trong tương lai.

## 3. Kết hợp Amazon S3 và Amazon DynamoDB

Một hướng thiết kế phù hợp với Cloud Library là sử dụng Amazon DynamoDB để lưu thông tin nghiệp vụ và Amazon S3 để lưu các file liên quan đến sách.

Amazon DynamoDB có giới hạn kích thước tối đa của mỗi Item là **400 KB**. Vì vậy, đối với những dữ liệu có kích thước lớn như hình ảnh hoặc tài liệu PDF, việc sử dụng Amazon S3 để lưu trữ file và DynamoDB để lưu thông tin tham chiếu là một hướng thiết kế phù hợp.

### Quy trình hoạt động minh họa

Ví dụ, khi một cuốn sách được thêm vào hệ thống:

1. File ảnh bìa hoặc tài liệu PDF được tải lên Amazon S3.
2. Hệ thống ghi nhận Object Key hoặc thông tin tham chiếu đến file.
3. Thông tin sách cùng với thông tin tham chiếu được lưu trong Amazon DynamoDB.
4. Khi người dùng mở trang chi tiết sách, ứng dụng truy xuất thông tin sách từ DynamoDB.
5. Ứng dụng sử dụng thông tin tham chiếu để truy xuất và hiển thị nội dung phù hợp theo quyền truy cập của người dùng.

Theo hướng thiết kế này, DynamoDB không cần trực tiếp lưu toàn bộ nội dung nhị phân của file PDF hoặc ảnh bìa.

### Lợi ích của việc kết hợp hai dịch vụ

- Phân chia trách nhiệm lưu trữ giữa các dịch vụ.
- Tránh lưu trữ trực tiếp các file có kích thước lớn trong DynamoDB.
- Hỗ trợ quản lý thông tin sách và nội dung file một cách rõ ràng.
- Tạo điều kiện thuận lợi cho việc mở rộng dung lượng lưu trữ.
- Hỗ trợ kiểm soát quyền truy cập đối với từng nhóm dữ liệu.

Trong quá trình thực hiện Cloud Library, em đã có cơ hội kiểm tra dữ liệu sách được lưu trong bảng DynamoDB và quan sát cách giao diện hiển thị danh mục sách.

Từ đó, em tìm hiểu thêm vai trò của một dịch vụ lưu trữ đối tượng như Amazon S3 đối với những thành phần dữ liệu dạng file.

Qua những kiến thức đã tìm hiểu, em nhận thấy việc kết hợp Amazon S3 và Amazon DynamoDB là một hướng giải pháp phù hợp để nghiên cứu và ứng dụng vào chức năng lưu trữ tài liệu, hình ảnh sách trong hệ thống Cloud Library.

## 4. Quản lý file PDF và ảnh bìa sách

Đối với một ứng dụng thư viện trực tuyến, ảnh bìa và tài liệu đọc có những yêu cầu truy cập khác nhau.

### 4.1. Ảnh bìa sách

Ảnh bìa thường được sử dụng khi hiển thị danh mục sách hoặc trang chi tiết sách.

Nếu lưu trữ trên Amazon S3, ứng dụng có thể sử dụng thông tin tham chiếu đến Object tương ứng để truy xuất và hiển thị hình ảnh.

Đối với những nội dung được phép truy cập công khai, có thể nghiên cứu thêm Amazon CloudFront để phân phối nội dung đến người dùng hiệu quả hơn, đồng thời vẫn kiểm soát quyền truy cập trực tiếp vào Amazon S3.

### 4.2. File PDF

Khác với ảnh bìa, một số tài liệu PDF có thể yêu cầu người dùng đăng nhập hoặc đáp ứng những điều kiện truy cập nhất định trước khi đọc.

Vì vậy, khi nghiên cứu lưu trữ tài liệu trên Amazon S3, em nhận thấy cần quan tâm đến việc quản lý quyền truy cập thay vì mặc định cho phép tất cả người dùng tải file trực tiếp.

Một hướng giải quyết có thể tìm hiểu là sử dụng Presigned URL để cấp quyền truy cập tài liệu trong một khoảng thời gian nhất định sau khi hệ thống xác minh quyền của người dùng.

### 4.3. File do tác giả gửi lên

Cloud Library có chức năng hỗ trợ tác giả gửi sách để xét duyệt.

Đối với những file đang chờ xét duyệt, cần có cách quản lý riêng để tránh công khai tài liệu trước khi được chấp thuận.

Một hướng thiết kế là lưu trữ những tài liệu này trong vùng dữ liệu riêng và chỉ cấp quyền truy cập cho những thành phần hoặc người dùng được phép xử lý.

Sau khi tài liệu được xét duyệt, hệ thống có thể cập nhật trạng thái và cấp quyền truy cập phù hợp với quy định của thư viện.

## 5. Bảo mật dữ liệu trên Amazon S3

Trong quá trình tìm hiểu Amazon S3, em nhận thấy việc quản lý quyền truy cập là một nội dung đặc biệt quan trọng.

Việc lưu trữ file thành công chưa đủ để đảm bảo an toàn cho hệ thống. Nhà phát triển còn cần xác định ai được phép truy cập dữ liệu, được thực hiện những thao tác nào và trong khoảng thời gian bao lâu.

### 5.1. Block Public Access

Amazon S3 cung cấp cơ chế **Block Public Access** nhằm hạn chế việc cấp quyền truy cập công khai ngoài ý muốn.

Đối với hệ thống thư viện, đặc biệt là những tài liệu không được phép truy cập tự do hoặc đang trong quá trình xét duyệt, việc duy trì cấu hình bảo vệ phù hợp là rất cần thiết.

### 5.2. IAM Policies và Bucket Policies

IAM Policies và Bucket Policies là những cơ chế hỗ trợ quản lý quyền truy cập đối với tài nguyên Amazon S3.

Những chính sách này giúp kiểm soát danh tính hoặc thành phần nào được phép thực hiện các thao tác như:

- Tải file lên Bucket.
- Truy xuất và đọc Object.
- Xóa Object.
- Liệt kê các Object trong Bucket.

Khi thiết lập quyền truy cập, cần quan tâm đến nguyên tắc **Least Privilege**, tức là chỉ cấp những quyền cần thiết để thực hiện công việc.

### 5.3. Presigned URL

Presigned URL là một cơ chế cấp quyền truy cập có thời hạn đến một Object cụ thể mà không cần công khai toàn bộ Bucket.

Ví dụ, trong hệ thống thư viện trực tuyến:

1. Người dùng đăng nhập vào hệ thống.
2. Người dùng yêu cầu đọc một tài liệu PDF.
3. Backend kiểm tra quyền truy cập của người dùng.
4. Nếu người dùng có quyền truy cập, Backend tạo Presigned URL.
5. Người dùng sử dụng URL để truy cập tài liệu trong khoảng thời gian được cấp phép.

Tuy nhiên, Presigned URL cần được bảo vệ vì bất kỳ ai sở hữu URL còn hiệu lực đều có thể sử dụng quyền truy cập mà URL đó cấp.

Vì vậy, cần lựa chọn thời gian hết hạn phù hợp và hạn chế việc chia sẻ URL cho những đối tượng không được phép truy cập.

### 5.4. Mã hóa dữ liệu

Amazon S3 tự động mã hóa các Object mới khi lưu trữ.

Ngoài cơ chế mã hóa mặc định bằng khóa do Amazon S3 quản lý (SSE-S3), AWS còn hỗ trợ những lựa chọn mã hóa khác như SSE-KMS để đáp ứng các yêu cầu bảo mật và quản lý khóa của từng hệ thống.

Qua những nội dung này, em nhận thấy rằng khi sử dụng Amazon S3, việc tải file lên thành công chỉ là bước đầu. Nhà phát triển còn cần quan tâm đến cách người dùng truy cập file, phạm vi quyền được cấp và các cơ chế bảo vệ dữ liệu phù hợp.

## 6. Những lưu ý về chi phí và tổ chức dữ liệu

Bên cạnh bảo mật, chi phí cũng là yếu tố cần cân nhắc khi sử dụng Amazon S3.

Chi phí sử dụng Amazon S3 có thể phụ thuộc vào nhiều yếu tố như:

- Dung lượng dữ liệu được lưu trữ.
- Số lượng yêu cầu đọc và ghi dữ liệu.
- Storage Class được sử dụng.
- Chi phí truy xuất dữ liệu đối với một số lớp lưu trữ.
- Hoạt động truyền dữ liệu.
- Các tính năng quản lý dữ liệu được sử dụng.

Đối với Cloud Library, số lượng ảnh bìa và tài liệu PDF có thể tăng lên khi thư viện bổ sung nhiều sách mới. Vì vậy, cần có kế hoạch tổ chức và quản lý dữ liệu hợp lý.

### Một số lưu ý em rút ra khi tìm hiểu Amazon S3

- Sử dụng Object Key có quy tắc đặt tên rõ ràng.
- Phân biệt file công khai và file yêu cầu xác thực.
- Kiểm tra loại file và kích thước file khi người dùng tải lên.
- Không cấp quyền truy cập công khai cho toàn bộ Bucket chỉ để hiển thị một số tài liệu.
- Áp dụng nguyên tắc Least Privilege khi cấp quyền truy cập.
- Lựa chọn Storage Class phù hợp với tần suất truy cập.
- Theo dõi dung lượng lưu trữ và những yêu cầu phát sinh chi phí.
- Xem xét sử dụng S3 Lifecycle để quản lý những dữ liệu ít được truy cập hoặc không còn cần thiết.

Thông qua quá trình tìm hiểu, em nhận thấy việc lựa chọn một dịch vụ lưu trữ không chỉ dựa trên khả năng đáp ứng chức năng mà còn cần xem xét đến chi phí, bảo mật và khả năng vận hành lâu dài của hệ thống.

## 7. Kết luận

Amazon S3 là một dịch vụ lưu trữ đối tượng có thể đáp ứng nhiều nhu cầu quản lý file trong ứng dụng web, đặc biệt đối với những hệ thống có hình ảnh và tài liệu như Cloud Library Management System.

Thông qua quá trình tìm hiểu Amazon S3, em đã hiểu rõ hơn về:

- Sự khác biệt giữa lưu trữ đối tượng và lưu trữ dữ liệu nghiệp vụ.
- Khả năng kết hợp Amazon S3 với Amazon DynamoDB.
- Phương pháp tổ chức và quản lý các file trong hệ thống.
- Tầm quan trọng của việc kiểm soát quyền truy cập và bảo mật dữ liệu.
- Những yếu tố ảnh hưởng đến chi phí lưu trữ trên nền tảng AWS.

Bên cạnh đó, em cũng nhận thấy rằng việc thiết kế giải pháp lưu trữ cần được xem xét đồng thời với yêu cầu nghiệp vụ, quyền truy cập, bảo mật dữ liệu và chi phí sử dụng.

Trong thời gian tới, em muốn tiếp tục tìm hiểu cách tích hợp Amazon S3 vào quy trình tải lên tài liệu, hiển thị ảnh bìa và cấp quyền đọc file PDF trong hệ thống thư viện.

**Hy vọng bài viết có thể mang lại một góc nhìn hữu ích cho những bạn đang tìm hiểu Amazon S3 và cách kết hợp dịch vụ lưu trữ đối tượng với các thành phần khác trong ứng dụng thực tế.**

## 8. Tài liệu tham khảo

- [Amazon Simple Storage Service (Amazon S3)](https://aws.amazon.com/s3/)

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

- [Amazon S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

## 9. Minh chứng chia sẻ bài viết trên cộng đồng

Sau quá trình tìm hiểu và tổng hợp kiến thức về Amazon S3, em đã chia sẻ bài viết trên cộng đồng AWS Study Group – First Cloud Journey.

Việc chia sẻ bài viết giúp em củng cố những kiến thức đã tiếp thu, rèn luyện khả năng trình bày nội dung kỹ thuật và có thêm cơ hội trao đổi kiến thức với cộng đồng những người đang học tập và làm việc trong lĩnh vực điện toán đám mây.

### Hình ảnh minh chứng

![overview](/images/3-Blog/Blog1/Blog1.jpg)
![overview](/images/3-Blog/Blog1/Blog2.jpg)


### Đường dẫn bài viết

- **Nền tảng:** Facebook.
- **Cộng đồng:** AWS Study Group – First Cloud Journey.
- **Chủ đề:** Tìm hiểu Amazon S3 và ứng dụng lưu trữ tài liệu, hình ảnh sách trong Cloud Library Management System.
- **Link bài viết:** [Xem bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350500839048208/)
