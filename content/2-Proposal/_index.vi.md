---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

Tại phần này, bạn cần tóm tắt các nội dung trong workshop mà bạn **dự tính** sẽ làm.

Cloud Image Optimizer Platform

Giải pháp AWS Serverless cho xử lý và tối ưu hóa hình ảnh tự động

1. Tóm tắt điều hành

Cloud Image Optimizer Platform được đề xuất nhằm hỗ trợ các doanh nghiệp vừa và nhỏ, cửa hàng thương mại điện tử và đội ngũ quản lý nội dung trong việc tự động hóa quy trình xử lý hình ảnh trên nền tảng điện toán đám mây.

Hệ thống dự kiến hỗ trợ 100 người dùng và xử lý khoảng 1.000 hình ảnh mỗi tháng, đồng thời có khả năng mở rộng khi nhu cầu sử dụng tăng lên. Nền tảng sử dụng các dịch vụ AWS Serverless kết hợp với kiến trúc hướng sự kiện (Event-driven Architecture) để tự động thay đổi kích thước, nén dung lượng, chuyển đổi định dạng và tạo hình ảnh thu nhỏ.

Giải pháp sử dụng Amazon S3 để lưu trữ hình ảnh, Amazon SQS để điều phối các yêu cầu xử lý, AWS Lambda để thực hiện các tác vụ tối ưu hóa, Amazon DynamoDB để quản lý thông tin hình ảnh và AWS Amplify để triển khai giao diện web. Amazon Cognito được sử dụng nhằm xác thực người dùng và đảm bảo quyền truy cập dữ liệu.

Mục tiêu của dự án là xây dựng một nền tảng xử lý hình ảnh tập trung, có khả năng mở rộng linh hoạt, giảm thao tác thủ công và hạn chế chi phí quản lý cơ sở hạ tầng.

2. Tuyên bố vấn đề

Vấn đề hiện tại

Trong hoạt động kinh doanh trực tuyến, hình ảnh đóng vai trò quan trọng trong việc giới thiệu sản phẩm, quảng bá thương hiệu và nâng cao trải nghiệm người dùng. Tuy nhiên, hình ảnh được tải lên từ nhiều nguồn khác nhau thường có kích thước lớn, định dạng không đồng nhất và chưa được tối ưu trước khi đưa vào sử dụng.

Các cửa hàng trực tuyến và đội ngũ quản lý nội dung thường phải sử dụng phần mềm hoặc công cụ bên thứ ba để thay đổi kích thước, nén dung lượng và chuyển đổi định dạng hình ảnh. Quá trình này tiêu tốn thời gian, khó quản lý khi số lượng hình ảnh tăng lên và có thể phát sinh thêm chi phí sử dụng phần mềm.

Bên cạnh đó, việc triển khai máy chủ chuyên dụng để xử lý hình ảnh đòi hỏi doanh nghiệp phải quản lý tài nguyên, bảo trì hệ thống và duy trì chi phí vận hành ngay cả khi nhu cầu sử dụng thấp.

Giải pháp

Nền tảng sử dụng Amazon S3 để tiếp nhận hình ảnh trực tiếp từ người dùng thông qua Presigned POST. Khi một hình ảnh mới được tải lên, Amazon S3 sẽ gửi thông báo sự kiện đến Amazon SQS. AWS Lambda tiếp nhận yêu cầu từ hàng đợi và sử dụng thư viện Pillow của Python để thực hiện các tác vụ xử lý hình ảnh.

Hình ảnh sau khi được tối ưu sẽ được lưu trữ trong một S3 bucket riêng biệt, đồng thời thông tin về dung lượng, kích thước, định dạng và trạng thái xử lý được cập nhật vào Amazon DynamoDB.

Amazon API Gateway kết hợp với AWS Lambda cung cấp các API phục vụ việc tải lên, tra cứu và quản lý hình ảnh. AWS Amplify với ReactJS cung cấp giao diện web, trong khi Amazon Cognito đảm bảo người dùng chỉ có thể truy cập những hình ảnh thuộc quyền quản lý của mình.

Các tính năng chính dự kiến bao gồm:

Tải hình ảnh trực tiếp lên nền tảng.

Tự động thay đổi kích thước hình ảnh.

Nén và giảm dung lượng hình ảnh.

Chuyển đổi định dạng JPEG, PNG sang WebP.

Tạo hình ảnh thu nhỏ (Thumbnail).

So sánh hình ảnh trước và sau khi xử lý.

Thống kê dung lượng lưu trữ tiết kiệm được.

Theo dõi trạng thái và lịch sử xử lý hình ảnh.

Tải xuống hình ảnh đã được tối ưu.

Lợi ích và hoàn vốn đầu tư (ROI)

Giải pháp giúp giảm thời gian thực hiện các thao tác xử lý hình ảnh thủ công, chuẩn hóa quy trình quản lý nội dung và hạn chế dung lượng lưu trữ không cần thiết.

Việc tối ưu hình ảnh trước khi đưa lên website có thể góp phần cải thiện tốc độ tải trang, giảm lượng dữ liệu truyền tải và nâng cao trải nghiệm người dùng.

Chi phí hạ tầng dự kiến khoảng 2,35 USD/tháng, tương đương 28,20 USD trong 12 tháng với quy mô sử dụng thử nghiệm không đổi. Do hệ thống sử dụng các dịch vụ AWS Serverless nên không cần đầu tư máy chủ vật lý hoặc thiết bị phần cứng chuyên dụng.

Giả sử quy trình tự động giúp tiết kiệm 1 phút xử lý cho mỗi hình ảnh, với 1.000 hình ảnh mỗi tháng, hệ thống có thể tiết kiệm khoảng 16,7 giờ thao tác thủ công mỗi tháng.

Hiệu quả hoàn vốn thực tế sẽ được đánh giá dựa trên thời gian phát triển, chi phí nhân sự và kết quả kiểm thử sau khi triển khai.

3. Kiến trúc giải pháp

Nền tảng áp dụng kiến trúc AWS Serverless kết hợp với Event-driven Architecture nhằm tự động hóa quy trình xử lý hình ảnh và giảm sự phụ thuộc giữa các thành phần trong hệ thống.

Người dùng truy cập ứng dụng web được triển khai trên AWS Amplify và thực hiện đăng nhập thông qua Amazon Cognito. Sau khi xác thực thành công, người dùng có thể yêu cầu tải hình ảnh lên Amazon S3 thông qua API Gateway và AWS Lambda.

Amazon S3 phát sinh sự kiện khi tiếp nhận hình ảnh mới và chuyển thông báo đến Amazon SQS. AWS Lambda nhận các yêu cầu từ hàng đợi để thực hiện quá trình nén, thay đổi kích thước và chuyển đổi định dạng hình ảnh.

Kết quả xử lý được lưu trong một S3 bucket riêng biệt, trong khi Amazon DynamoDB quản lý thông tin và trạng thái của từng hình ảnh. Amazon CloudWatch được sử dụng để giám sát hoạt động, lưu trữ nhật ký và hỗ trợ phát hiện lỗi.

Dịch vụ AWS sử dụng

AWS Amplify: Triển khai và lưu trữ giao diện web được phát triển bằng ReactJS.

Amazon Cognito: Quản lý xác thực và phân quyền truy cập của người dùng.

Amazon API Gateway: Cung cấp HTTP API để giao tiếp giữa giao diện web và hệ thống Backend.

AWS Lambda: Xử lý các yêu cầu API và thực hiện tác vụ tối ưu hóa hình ảnh.

Amazon S3: Lưu trữ hình ảnh gốc và hình ảnh đã qua xử lý bằng hai bucket riêng biệt.

Amazon SQS: Quản lý hàng đợi xử lý hình ảnh và hỗ trợ xử lý bất đồng bộ.

Amazon DynamoDB: Lưu trữ metadata, thông tin người sở hữu và trạng thái xử lý hình ảnh.

Amazon CloudWatch: Giám sát hệ thống, lưu trữ nhật ký và theo dõi các lỗi phát sinh.

AWS IAM: Quản lý quyền truy cập giữa các dịch vụ theo nguyên tắc đặc quyền tối thiểu.

AWS Budgets: Theo dõi và cảnh báo khi chi phí vượt ngưỡng ngân sách dự kiến.

Thiết kế thành phần

Giao diện người dùng: Ứng dụng ReactJS cho phép người dùng tải hình ảnh, theo dõi quá trình xử lý, xem kết quả và tải xuống.

Xác thực người dùng: Amazon Cognito User Pool quản lý tài khoản và cung cấp token xác thực cho các yêu cầu API.

Tiếp nhận hình ảnh: AWS Lambda tạo Presigned POST có thời hạn và giới hạn dung lượng để người dùng tải hình ảnh trực tiếp lên Amazon S3.

Điều phối xử lý: S3 Event Notifications gửi thông báo đến Amazon SQS Standard Queue khi có hình ảnh mới.

Xử lý hình ảnh: AWS Lambda sử dụng Python và Pillow để thay đổi kích thước, nén và chuyển đổi hình ảnh sang định dạng WebP.

Lưu trữ dữ liệu: Hai S3 bucket được sử dụng để phân tách hình ảnh gốc và hình ảnh kết quả, hạn chế nguy cơ kích hoạt vòng lặp xử lý.

Quản lý thông tin: Amazon DynamoDB lưu mã hình ảnh, mã người dùng, dung lượng trước và sau khi xử lý, thời gian tạo và trạng thái.

Giám sát hệ thống: Amazon CloudWatch theo dõi thời gian thực thi Lambda, số lượng lỗi và trạng thái hàng đợi SQS.

4. Triển khai kỹ thuật

Các giai đoạn triển khai

Dự án được chia thành hai phần chính: xây dựng hệ thống xử lý hình ảnh trên AWS và phát triển ứng dụng web phục vụ người dùng. Quá trình triển khai dự kiến trải qua bốn giai đoạn:

Nghiên cứu và thiết kế kiến trúc: Tìm hiểu các phương pháp tối ưu hóa hình ảnh, kiến trúc Serverless và các dịch vụ AWS có liên quan. Xây dựng sơ đồ kiến trúc tổng thể và xác định luồng dữ liệu giữa các thành phần trong hệ thống.

Đánh giá tính khả thi và ước tính chi phí: Sử dụng AWS Pricing Calculator để dự toán chi phí theo số lượng hình ảnh, dung lượng lưu trữ, số lượng yêu cầu API và thời gian thực thi AWS Lambda.

Phát triển và tối ưu giải pháp: Xây dựng các thành phần Backend, cấu hình Amazon S3, Amazon SQS, AWS Lambda, DynamoDB và API Gateway. Điều chỉnh bộ nhớ Lambda, thời gian thực thi và cơ chế xử lý hàng đợi nhằm tối ưu hiệu năng và chi phí.

Tích hợp, kiểm thử và triển khai: Phát triển giao diện ReactJS, tích hợp Amazon Cognito, triển khai ứng dụng thông qua AWS Amplify. Kiểm thử toàn bộ quy trình xử lý hình ảnh, đánh giá tính bảo mật, hiệu năng và hoàn thiện tài liệu Workshop.

Yêu cầu kỹ thuật

Frontend: ReactJS, TypeScript, Tailwind CSS và AWS Amplify.

Backend: Python, AWS Lambda và AWS SDK for Python (Boto3).

Xử lý hình ảnh: Thư viện Pillow hỗ trợ nén, thay đổi kích thước và chuyển đổi định dạng hình ảnh.

Cơ sở dữ liệu: Amazon DynamoDB sử dụng chế độ On-demand.

Lưu trữ: Amazon S3 Standard với hai bucket riêng biệt, bật Block Public Access và cấu hình Lifecycle.

Hàng đợi: Amazon SQS Standard Queue kết hợp Dead-letter Queue để quản lý các yêu cầu xử lý thất bại.

API: Amazon API Gateway HTTP API kết hợp JWT Authorizer.

Infrastructure as Code: AWS SAM để tự động hóa quá trình triển khai tài nguyên.

Quản lý mã nguồn: Git và GitHub.

Kiểm thử: Postman và các bộ dữ liệu hình ảnh có kích thước, định dạng khác nhau.

Môi trường triển khai: AWS Region Asia Pacific (Singapore), ap-southeast-1.

Trong phạm vi Workshop, hệ thống hỗ trợ hình ảnh JPEG và PNG có dung lượng tối đa 10 MB, chưa bao gồm các tính năng xử lý video, nhận diện hình ảnh bằng trí tuệ nhân tạo hoặc triển khai trên nhiều AWS Region.

5. Lộ trình và mốc triển khai

Dự án dự kiến được thực hiện trong khoảng ba tháng thực tập, bao gồm quá trình nghiên cứu, xây dựng giải pháp, triển khai và hoàn thiện tài liệu Workshop.

Giai đoạn chuẩn bị

Khảo sát các vấn đề liên quan đến xử lý và quản lý hình ảnh.

Tìm hiểu kiến trúc Serverless và Event-driven Architecture.

Xác định yêu cầu chức năng và phạm vi dự án.

Thực tập (Tháng 1–3)

Tháng 1 – Nghiên cứu và thiết kế: Tìm hiểu AWS Lambda, Amazon S3, Amazon SQS, DynamoDB, API Gateway và AWS Amplify. Xây dựng kiến trúc sơ bộ, đánh giá tính khả thi và hoàn thành Proposal.

Tháng 2 – Phát triển hệ thống: Triển khai các dịch vụ AWS, xây dựng chức năng xử lý hình ảnh, phát triển API và tích hợp cơ sở dữ liệu.

Tháng 3 – Tích hợp và hoàn thiện: Phát triển giao diện web, tích hợp xác thực người dùng, kiểm thử toàn bộ hệ thống, đánh giá hiệu năng, tối ưu chi phí và hoàn thiện tài liệu Workshop.

Sau triển khai

Tiếp tục nghiên cứu khả năng tích hợp Amazon CloudFront để phân phối hình ảnh, bổ sung chức năng đóng dấu bản quyền tự động và mở rộng hệ thống phục vụ các website thương mại điện tử có nhu cầu xử lý hình ảnh lớn hơn.

6. Ước tính ngân sách

Chi phí triển khai được dự toán dựa trên mô hình sử dụng tài nguyên theo nhu cầu của AWS, với quy mô phục vụ khoảng 100 người dùng và xử lý 1.000 hình ảnh mỗi tháng.

Công cụ sử dụng để kiểm tra và hoàn thiện dự toán: AWS Pricing Calculator.

Giả định sử dụng

AWS Region: Asia Pacific (Singapore).

Người dùng hoạt động: 100 người/tháng.

Số lượng hình ảnh: 1.000 ảnh/tháng.

Dung lượng hình ảnh gốc trung bình: 2 MB/ảnh.

Tổng dung lượng lưu trữ trung bình: 3 GB.

API Gateway: 10.000 request/tháng.

AWS Lambda: khoảng 15.000 lượt thực thi/tháng, bao gồm xử lý API và hình ảnh.

Lambda xử lý hình ảnh: 1.024 MB bộ nhớ, thời gian xử lý trung bình giả định 2 giây/ảnh.

AWS Amplify: 60 phút build/tháng.

Dữ liệu phân phối giao diện web: 1 GB/tháng.

Dữ liệu tải xuống từ Amazon S3: 2 GB/tháng.

Chi phí hạ tầng dự kiến

Dịch vụ AWS

Chi phí dự toán/tháng

AWS Amplify Hosting

0,80 USD

Amazon S3 và truyền tải dữ liệu

0,50 USD

AWS Lambda

0,20 USD

Amazon SQS

0,30 USD

Amazon API Gateway

0,05 USD

Amazon DynamoDB

0,10 USD

Amazon Cognito

0,00 USD

Amazon CloudWatch

0,40 USD

AWS IAM

0,00 USD

Tổng cộng

2,35 USD

Tổng chi phí dự kiến trong 12 tháng: 28,20 USD.

Ngân sách đề xuất hàng tháng: 5,00 USD, bao gồm chi phí dự phòng.

Ngân sách tối đa dự kiến trong 12 tháng: 60,00 USD.

Chi phí phần cứng: Không phát sinh chi phí mua máy chủ hoặc thiết bị chuyên dụng; sử dụng máy tính cá nhân hiện có.

Các khoản trên là ngân sách ước lượng sơ bộ cho môi trường Workshop, chưa phải kết quả báo giá chính thức từ AWS Pricing Calculator. Chi phí thực tế có thể thay đổi tùy theo Region, lưu lượng sử dụng, thuế và các ưu đãi AWS Free Tier hoặc AWS Credits.

Để hạn chế chi phí phát sinh, hệ thống sẽ cấu hình S3 Lifecycle tự động xóa dữ liệu thử nghiệm sau 30 ngày, giới hạn dung lượng hình ảnh, thiết lập thời gian lưu CloudWatch Logs và sử dụng AWS Budgets để cảnh báo khi chi phí đạt 50%, 80% và 100% ngân sách.

7. Đánh giá rủi ro

Ma trận rủi ro

Rủi ro

Mức độ ảnh hưởng

Xác suất

Chi phí AWS vượt ngân sách

Cao

Thấp

Lambda xử lý hình ảnh vượt thời gian cho phép

Trung bình

Trung bình

Hình ảnh không đúng định dạng hoặc bị hỏng

Trung bình

Trung bình

Mất hoặc truy cập trái phép dữ liệu

Cao

Thấp

Sự kiện xử lý hình ảnh bị trùng lặp

Trung bình

Trung bình

Quá tải khi số lượng hình ảnh tăng đột biến

Cao

Thấp

Lambda bị kích hoạt lặp lại ngoài ý muốn

Cao

Thấp

Lỗi trong quá trình triển khai tài nguyên

Trung bình

Trung bình

Chiến lược giảm thiểu

Chi phí: Sử dụng AWS Budgets, giới hạn Lambda Concurrency, cấu hình S3 Lifecycle và thường xuyên theo dõi chi phí trên AWS Billing.

Hiệu năng: Giới hạn dung lượng và kích thước hình ảnh đầu vào, điều chỉnh bộ nhớ và thời gian thực thi AWS Lambda.

Bảo mật: Sử dụng Amazon Cognito, S3 Block Public Access, mã hóa dữ liệu và IAM Least Privilege.

Dữ liệu không hợp lệ: Kiểm tra định dạng, dung lượng và nội dung thực tế của hình ảnh trước khi xử lý.

Xử lý thất bại: Sử dụng cơ chế Retry và Amazon SQS Dead-letter Queue để lưu lại các yêu cầu không thể xử lý thành công.

Sự kiện trùng lặp: Áp dụng cơ chế Idempotency kết hợp mã định danh duy nhất và trạng thái xử lý trong DynamoDB.

Vòng lặp xử lý: Tách riêng S3 bucket lưu trữ hình ảnh gốc và S3 bucket lưu trữ hình ảnh kết quả.

Triển khai: Sử dụng AWS SAM và GitHub để quản lý phiên bản mã nguồn và cấu hình cơ sở hạ tầng.

Kế hoạch dự phòng

Trong trường hợp quá trình xử lý tự động gặp sự cố, hình ảnh gốc vẫn được lưu trữ trong Amazon S3 để có thể thực hiện xử lý lại sau khi hệ thống được khôi phục.

Các yêu cầu xử lý thất bại sẽ được chuyển đến Dead-letter Queue để kiểm tra nguyên nhân và đưa trở lại hàng đợi khi lỗi đã được khắc phục.

Sử dụng AWS SAM kết hợp AWS CloudFormation để tái triển khai cấu hình cơ sở hạ tầng từ mã nguồn đã được quản lý trên GitHub.

Trong trường hợp phát sinh chi phí bất thường, tạm thời vô hiệu hóa chức năng tải hình ảnh hoặc nguồn kích hoạt Lambda, kiểm tra tài nguyên đang hoạt động và điều chỉnh cấu hình trước khi tiếp tục sử dụng.

8. Kết quả kỳ vọng

Cải tiến kỹ thuật: Xây dựng thành công nền tảng xử lý và tối ưu hóa hình ảnh tự động trên AWS, thay thế một phần quy trình xử lý thủ công bằng kiến trúc Serverless. Hệ thống hướng đến khả năng xử lý thành công ít nhất 99% hình ảnh hợp lệ trong bộ dữ liệu kiểm thử và giảm dung lượng trung bình từ 40% trở lên đối với bộ ảnh phù hợp.

Hiệu quả vận hành: Giảm thời gian xử lý hình ảnh, chuẩn hóa định dạng dữ liệu, nâng cao khả năng quản lý và hạn chế chi phí duy trì máy chủ chuyên dụng. Hệ thống có khả năng mở rộng từ 1.000 lên 10.000 hình ảnh mỗi tháng sau khi đánh giá hạn mức và hiệu năng của các dịch vụ.

Giá trị học tập: Vận dụng các kiến thức đã tiếp thu trong quá trình thực tập tại AWS Việt Nam vào một giải pháp thực tế, bao gồm Serverless Computing, Event-driven Architecture, Cloud Security, Infrastructure as Code, Monitoring và Cost Optimization.

Giá trị dài hạn: Nền tảng có thể được phát triển thành dịch vụ xử lý hình ảnh dành cho các website thương mại điện tử, hệ thống quản lý nội dung và các ứng dụng lưu trữ hình ảnh trực tuyến. Các thành phần của giải pháp có thể được tái sử dụng cho những dự án xử lý dữ liệu bất đồng bộ khác trên AWS.