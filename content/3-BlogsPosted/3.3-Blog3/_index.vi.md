---
title: "Blog 3"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Tìm hiểu AWS Amplify: Góc nhìn về kiến trúc và những lưu ý khi sử dụng thực tế

## 1. Tổng quan về AWS Amplify

### 1.1. AWS Amplify thực chất là gì?

Hiểu đơn giản, AWS Amplify là bộ công cụ và nền tảng hỗ trợ phát triển, tích hợp và triển khai các ứng dụng web và di động Full-stack trên AWS.

AWS Amplify không phải là một hệ thống hạ tầng hoàn toàn tách biệt khỏi AWS. Thay vào đó, nền tảng này tận dụng các dịch vụ AWS quen thuộc như Amazon S3, Amazon CloudFront, Amazon Cognito, Amazon DynamoDB và AWS Lambda.

Thay vì phải tự cấu hình từng dịch vụ và thiết lập quyền IAM giữa các thành phần, AWS Amplify hỗ trợ đơn giản hóa những quy trình này trên một nền tảng thống nhất, giúp lập trình viên Frontend và Mobile có thể phát triển và triển khai ứng dụng nhanh chóng hơn.

### 1.2. Phân biệt AWS Amplify Gen 1 và Gen 2

Trong quá trình tìm hiểu tài liệu của AWS, em nhận thấy AWS Amplify có hai thế hệ là Gen 1 và Gen 2. Điểm khác biệt cốt lõi giữa hai thế hệ nằm ở phương pháp phát triển, cấu hình và triển khai ứng dụng.

#### Amplify Gen 1

- Chủ yếu thao tác thông qua các câu lệnh tương tác trên Amplify CLI hoặc giao diện Amplify Studio.
- Tự động tạo các Template AWS CloudFormation để triển khai những tài nguyên AWS cần thiết.

#### Amplify Gen 2

- Chuyển sang phương pháp phát triển Code-first trên nền tảng AWS CDK.
- Các thành phần Backend như Auth, Data, Storage và Functions được khai báo trực tiếp bằng TypeScript.
- Mỗi thành viên trong nhóm có thể sử dụng một môi trường Cloud Sandbox riêng để phát triển và kiểm thử, giúp hạn chế ảnh hưởng đến môi trường của các thành viên khác.

## 2. Kiến trúc hoạt động của AWS Amplify

Thông qua việc tìm hiểu sơ đồ kiến trúc, em nhận thấy cách AWS Amplify hoạt động có thể được chia thành hai luồng chính: luồng triển khai ứng dụng của lập trình viên và luồng truy cập ứng dụng của người dùng.

### 2.1. Luồng triển khai ứng dụng

Quy trình triển khai ứng dụng thông qua AWS Amplify có thể được mô tả như sau:

1. Lập trình viên viết mã nguồn trên Visual Studio Code và thực hiện `git push` lên GitHub.
2. GitHub gửi tín hiệu thông qua Webhook đến AWS Amplify.
3. AWS Amplify tự động lấy mã nguồn mới, thực hiện cài đặt thư viện và Build ứng dụng theo cấu hình đã thiết lập, chẳng hạn như sử dụng các lệnh `npm ci` và `npm run build`.
4. Sau khi quá trình Build và triển khai hoàn tất, ứng dụng được đưa lên môi trường Hosting và hỗ trợ truy cập thông qua HTTPS.

Một điểm em cảm thấy rất hữu ích khi tìm hiểu AWS Amplify Hosting là cơ chế **Atomic Deploy**.

Cơ chế này giúp đảm bảo phiên bản website mới chỉ được đưa vào hoạt động sau khi quá trình triển khai hoàn tất. Nếu quá trình triển khai thất bại, phiên bản website đang hoạt động trước đó không bị thay thế bởi một bản triển khai chưa hoàn chỉnh, từ đó giúp hạn chế gián đoạn hệ thống.

### 2.2. Luồng truy cập ứng dụng của người dùng

Khi người dùng truy cập website, kiến trúc ứng dụng sử dụng AWS Amplify có thể bao gồm hai thành phần chính là Amplify Hosting và Amplify Backend.

#### Amplify Hosting

Amplify Hosting chịu trách nhiệm triển khai và phân phối nội dung website đến người dùng thông qua mạng phân phối nội dung toàn cầu (CDN).

Dịch vụ hỗ trợ triển khai các loại ứng dụng như:

- Single Page Application (SPA): React, Vue.
- Server-Side Rendering (SSR): Next.js và các ứng dụng Nuxt có cấu hình tương thích.

#### Amplify Backend

Amplify Backend hỗ trợ xây dựng và tích hợp những thành phần cơ bản của một ứng dụng.

| Thành phần | Chức năng | Dịch vụ AWS |
|---|---|---|
| Authentication | Quản lý danh tính, đăng ký, đăng nhập và cấp JWT Token. | Amazon Cognito |
| Storage | Lưu trữ hình ảnh, file PDF và tài liệu. | Amazon S3 |
| Database | Lưu trữ và quản lý dữ liệu ứng dụng với khả năng mở rộng linh hoạt. | Amazon DynamoDB |
| Functions | Thực thi các hàm xử lý logic phía Server theo sự kiện. | AWS Lambda |

## 3. Những điểm dễ hiểu nhầm và lưu ý khi sử dụng thực tế

Trong quá trình tìm hiểu AWS Amplify, em nhận thấy có một số điểm dễ gây nhầm lẫn đối với những người mới tiếp cận nền tảng này.

### 3.1. Sử dụng Amplify Hosting không bắt buộc phải sử dụng Amplify Backend

Amplify Hosting và Amplify Backend có thể được sử dụng độc lập.

Lập trình viên có thể chỉ sử dụng Amplify Hosting để triển khai giao diện ứng dụng, tương tự như các nền tảng Hosting như Vercel hoặc Netlify.

Trong khi đó, ứng dụng có thể kết nối với Backend được xây dựng từ những dịch vụ AWS đã được cấu hình riêng như:

- Amazon Cognito.
- Amazon API Gateway.
- AWS Lambda.
- Amazon DynamoDB.
- Amazon S3.

Ngoài ra, ứng dụng cũng có thể kết nối với Backend được triển khai bên ngoài AWS.

### 3.2. Lỗi 404 khi tải lại trang trên ứng dụng SPA

Sau khi triển khai một ứng dụng SPA như React hoặc Vue, trang chủ có thể hoạt động bình thường.

Tuy nhiên, khi người dùng truy cập một trang con, chẳng hạn như `/books/123`, rồi thực hiện tải lại trang bằng phím F5, hệ thống có thể trả về lỗi `404 Not Found`.

Nguyên nhân là Server không tìm thấy tài nguyên tương ứng với đường dẫn được yêu cầu, trong khi việc điều hướng giữa các trang của ứng dụng SPA được xử lý ở phía trình duyệt.

Để xử lý vấn đề này, lập trình viên có thể thực hiện các bước sau:

1. Truy cập AWS Amplify Console.
2. Chọn mục **Hosting**.
3. Truy cập **Rewrites and redirects**.
4. Thêm quy tắc `200 (Rewrite)` để chuyển các đường dẫn SPA phù hợp về `/index.html`.

### 3.3. Cẩn thận với biến môi trường ở Frontend

Trong AWS Amplify Console có mục **Environment variables**, giúp lập trình viên dễ dàng cấu hình những thông tin cần thiết như đường dẫn API hoặc ID của Amazon Cognito.

Tuy nhiên, những biến môi trường bắt đầu bằng `VITE_` hoặc `NEXT_PUBLIC_` có thể được đóng gói vào mã nguồn phía trình duyệt khi được sử dụng trong ứng dụng.

Vì vậy, không được đưa những thông tin nhạy cảm vào các biến môi trường được công khai phía Frontend, chẳng hạn như:

- AWS Access Key ID.
- AWS Secret Access Key.

Đây là một vấn đề bảo mật cần đặc biệt lưu ý trong quá trình phát triển và triển khai ứng dụng.

### 3.4. Khi nào cần cân nhắc giải pháp khác thay cho AWS Amplify?

AWS Amplify giúp đơn giản hóa quá trình phát triển và triển khai ứng dụng. Tuy nhiên, trong một số trường hợp, việc tự cấu hình và kết hợp từng dịch vụ AWS riêng biệt có thể mang lại khả năng kiểm soát và tùy chỉnh tốt hơn.

Một số trường hợp có thể kể đến như:

- Hệ thống yêu cầu tùy chỉnh chuyên sâu về mạng nội bộ với kiến trúc Amazon VPC phức tạp.
- Hệ thống sử dụng kiến trúc Microservices trên Kubernetes (Amazon EKS).
- Hệ thống yêu cầu tùy chỉnh chi tiết các chính sách Cache trên Amazon CloudFront hoặc những cấu hình bảo mật AWS WAF vượt ngoài phạm vi hỗ trợ của Amplify Hosting.

Trong những trường hợp này, việc tự kết hợp các dịch vụ AWS riêng lẻ có thể giúp lập trình viên chủ động hơn trong quá trình thiết kế, cấu hình và quản lý hạ tầng.

## 4. Kết luận

AWS Amplify không thay thế việc tìm hiểu và nắm vững các dịch vụ lõi của AWS, nhưng có thể giúp rút ngắn đáng kể thời gian từ khi viết mã nguồn đến khi có một sản phẩm hoạt động trên nền tảng điện toán đám mây.

Thông qua quá trình tìm hiểu luồng hoạt động từ `git push` đến Amplify Hosting và cách kết nối với các thành phần Backend bên dưới, em đã hiểu rõ hơn về quy trình triển khai ứng dụng trên AWS.

Bên cạnh đó, việc nắm rõ kiến trúc hoạt động của AWS Amplify không chỉ giúp quá trình triển khai ứng dụng trở nên thuận tiện hơn mà còn hỗ trợ việc mở rộng hoặc tách riêng các thành phần hạ tầng khi hệ thống phát triển trong tương lai.

**Hy vọng bài viết có thể mang lại một góc nhìn hữu ích cho những bạn đang tìm hiểu AWS Amplify và những vấn đề cần lưu ý khi sử dụng nền tảng này trong thực tế.**

## 5. Minh chứng chia sẻ bài viết trên cộng đồng

Sau quá trình tìm hiểu và tự nghiên cứu về AWS Amplify, em đã tổng hợp những kiến thức tiếp thu được thành bài viết chia sẻ trên cộng đồng AWS Study Group – First Cloud Journey.

### Hình ảnh minh chứng

![overview](/images/3-Blog/Blog3/Blog1.jpg)

### Đường dẫn bài viết

- **Nền tảng:** Facebook.
- **Cộng đồng:** AWS Study Group – First Cloud Journey.
- **Chủ đề:** Tìm hiểu AWS Amplify: Góc nhìn về kiến trúc và những lưu ý khi sử dụng thực tế.
- **Link bài viết:** [Xem bài viết trên Facebook](https://www.facebook.com/groups/660548818043427/my_posted_content)
