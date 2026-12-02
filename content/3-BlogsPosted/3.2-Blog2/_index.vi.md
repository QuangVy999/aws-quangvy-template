---
title: "Blog 2"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# Tìm hiểu Amazon Cognito <br> Ứng dụng xác thực người dùng trong dự án Cloud Library Management System

## 1. Tổng quan về Amazon Cognito

Amazon Cognito là dịch vụ của AWS hỗ trợ quản lý danh tính, xác thực và kiểm soát quyền truy cập của người dùng cho các ứng dụng web và di động.

Thay vì phải tự xây dựng toàn bộ hệ thống xác thực từ đầu, nhà phát triển có thể sử dụng Amazon Cognito để triển khai những chức năng như:

- Đăng ký tài khoản.
- Đăng nhập và đăng xuất.
- Xác minh thông tin liên hệ.
- Khôi phục mật khẩu.
- Quản lý danh tính người dùng.
- Hỗ trợ xác thực đa yếu tố (Multi-Factor Authentication – MFA).

Việc sử dụng một dịch vụ xác thực được quản lý giúp nhà phát triển giảm bớt khối lượng công việc xây dựng và vận hành hệ thống tài khoản, từ đó có thể tập trung nhiều hơn vào các chức năng nghiệp vụ của ứng dụng.

### Một số thành phần cơ bản trong Amazon Cognito

- **User Pools:** Quản lý tài khoản người dùng, hỗ trợ đăng ký, đăng nhập và thực hiện xác thực.

- **Identity Pools:** Hỗ trợ cấp thông tin xác thực AWS tạm thời để ứng dụng có thể truy cập các tài nguyên AWS theo quyền được cấu hình.

Trong phạm vi dự án Cloud Library, em tập trung tìm hiểu và sử dụng **Amazon Cognito User Pools** để hỗ trợ xây dựng các chức năng liên quan đến tài khoản người dùng.

## 2. User Pool và App Client

Khi cấu hình Amazon Cognito, hai thành phần em cần tìm hiểu đầu tiên là User Pool và App Client.

### 2.1. User Pool

User Pool là nơi quản lý tài khoản của những người sử dụng ứng dụng.

Tùy theo cấu hình, người dùng có thể đăng ký bằng email, xác minh tài khoản và đăng nhập bằng những phương thức xác thực được cho phép.

Một số chức năng của User Pool bao gồm:

- Quản lý thông tin tài khoản người dùng.
- Hỗ trợ đăng ký và đăng nhập.
- Xác minh email hoặc số điện thoại.
- Thiết lập chính sách mật khẩu.
- Hỗ trợ xác thực đa yếu tố.
- Cung cấp Token sau khi người dùng xác thực thành công.

Đối với Cloud Library, User Pool đóng vai trò quan trọng trong việc quản lý danh tính và xác thực người dùng khi truy cập hệ thống.

### 2.2. App Client

App Client là cấu hình dành cho ứng dụng kết nối với User Pool.

App Client xác định những phương thức xác thực và các thiết lập liên quan mà ứng dụng có thể sử dụng khi tương tác với Amazon Cognito.

Một số thông tin cần quan tâm khi cấu hình App Client gồm:

- App Client ID.
- Các luồng xác thực được hỗ trợ (Authentication Flows).
- Thời gian hiệu lực của Token.
- Client Secret, nếu loại ứng dụng yêu cầu.
- Callback URL và Sign-out URL nếu sử dụng luồng OAuth hoặc giao diện đăng nhập được quản lý của Cognito.

Đối với ứng dụng web chạy trực tiếp trên trình duyệt, cần lưu ý rằng Frontend không có khả năng bảo mật Client Secret như một ứng dụng chạy trên máy chủ.

Vì vậy, đối với những ứng dụng không có khả năng bảo mật Client Secret, nên sử dụng Public Client không có Client Secret.

Đây là một trong những yếu tố cần quan tâm khi tích hợp Amazon Cognito với Frontend.

### 2.3. Quá trình cấu hình trong Cloud Library

Trong Cloud Library, em đã tạo User Pool và App Client tại AWS Region Asia Pacific (Singapore) – `ap-southeast-1`, sau đó sử dụng cấu hình này để thử nghiệm các chức năng tài khoản của hệ thống.

Thông qua quá trình cấu hình, em hiểu rõ hơn cách ứng dụng kết nối với dịch vụ xác thực được quản lý trên AWS, đồng thời nhận thấy tầm quan trọng của việc lựa chọn các thiết lập phù hợp với yêu cầu của ứng dụng.

## 3. Ứng dụng Amazon Cognito vào Cloud Library

Cloud Library Management System là hệ thống thư viện trực tuyến với nhiều nhóm người dùng, bao gồm:

- Độc giả (Reader).
- Tác giả (Author).
- Thủ thư (Librarian).
- Quản trị viên (Administrator).

Mỗi nhóm người dùng có những chức năng và trách nhiệm riêng. Vì vậy, ngoài việc quản lý thông tin tài khoản, hệ thống còn cần có cơ chế xác thực để xác định người đang truy cập.

Trong quá trình phát triển dự án, em đã thực hành và kiểm tra những chức năng cơ bản sau.

### 3.1. Đăng ký tài khoản

Người dùng nhập các thông tin cần thiết trên giao diện đăng ký của Cloud Library.

Ứng dụng gửi yêu cầu đăng ký đến Amazon Cognito để tạo tài khoản trong User Pool.

Việc sử dụng Amazon Cognito giúp ứng dụng giảm bớt những công việc liên quan đến quản lý thông tin xác thực và mật khẩu người dùng.

### 3.2. Xác minh email

Sau khi đăng ký, người dùng cần hoàn thành bước xác minh email theo cấu hình của hệ thống.

Quá trình này giúp xác nhận người dùng có quyền truy cập vào địa chỉ email đã sử dụng khi đăng ký tài khoản.

Trong quá trình thực hành, em đã thử nghiệm giao diện nhập mã xác nhận và quá trình xác minh tài khoản trước khi đăng nhập.

Qua đó, em hiểu rõ hơn các bước cần thiết để hoàn thành quy trình đăng ký tài khoản bằng Amazon Cognito.

### 3.3. Đăng nhập

Sau khi tài khoản được xác nhận, người dùng có thể đăng nhập vào Cloud Library.

Khi thông tin đăng nhập hợp lệ và quá trình xác thực hoàn tất, Amazon Cognito trả về các Token tương ứng với luồng xác thực được cấu hình.

Ứng dụng có thể sử dụng kết quả xác thực để quản lý phiên đăng nhập và hỗ trợ bảo vệ những chức năng yêu cầu người dùng đăng nhập.

### Quy trình xác thực minh họa

1. Người dùng nhập thông tin đăng nhập trên giao diện ứng dụng.
2. Ứng dụng gửi yêu cầu xác thực đến Amazon Cognito.
3. Amazon Cognito kiểm tra thông tin xác thực của người dùng.
4. Nếu quá trình xác thực thành công, Amazon Cognito trả về các Token tương ứng.
5. Ứng dụng sử dụng kết quả xác thực để quản lý phiên đăng nhập.
6. Khi truy cập các API được bảo vệ, hệ thống cần kiểm tra Token và quyền thực hiện thao tác của người dùng.

Đây là quy trình minh họa giúp em hiểu rõ hơn cách Amazon Cognito phối hợp với ứng dụng trong quá trình xác thực người dùng.

### 3.4. Các loại Token trong Amazon Cognito

Một trong những nội dung quan trọng khi tìm hiểu Amazon Cognito là cơ chế hoạt động của Token.

Sau khi người dùng hoàn thành quá trình xác thực phù hợp, Amazon Cognito User Pools có thể cung cấp các loại Token sau:

| Loại Token | Chức năng |
|---|---|
| ID Token | Chứa thông tin danh tính và các thuộc tính của người dùng. |
| Access Token | Cung cấp thông tin về quyền truy cập và các scope, có thể được sử dụng để truy cập những API được bảo vệ. |
| Refresh Token | Được sử dụng để lấy ID Token và Access Token mới mà không yêu cầu người dùng đăng nhập lại, trong thời gian Refresh Token còn hiệu lực. |

Trong quá trình tìm hiểu, em nhận thấy mỗi loại Token có một vai trò riêng trong việc quản lý danh tính, phiên đăng nhập và quyền truy cập của người dùng.

Đối với Cloud Library, việc hiểu rõ cơ chế hoạt động của Token là nền tảng để tiếp tục nghiên cứu cách bảo vệ API và các chức năng yêu cầu xác thực.

Bên cạnh đó, Token cũng cần được quản lý và bảo vệ cẩn thận để hạn chế nguy cơ bị sử dụng trái phép.

### 3.5. Kết hợp Amazon Cognito và Amazon DynamoDB

Trong Cloud Library, Amazon Cognito đảm nhận chức năng xác thực người dùng, còn Amazon DynamoDB được sử dụng để lưu trữ dữ liệu nghiệp vụ.

Ví dụ, khi người dùng thêm một cuốn sách vào danh sách yêu thích, hệ thống cần liên kết thao tác đó với đúng tài khoản.

Trong quá trình thử nghiệm, em đã kiểm tra việc lưu danh sách yêu thích và xác nhận dữ liệu vẫn tồn tại sau khi đăng xuất rồi đăng nhập lại.

Qua đó, em hiểu rõ hơn vai trò riêng của dịch vụ xác thực và cơ sở dữ liệu trong cùng một ứng dụng.

### Phân chia trách nhiệm giữa hai dịch vụ

| Dịch vụ | Vai trò trong hệ thống |
|---|---|
| Amazon Cognito | Quản lý danh tính và xác thực người dùng. |
| Amazon DynamoDB | Lưu trữ dữ liệu nghiệp vụ như thông tin sách và danh sách yêu thích. |

Một nội dung khác em tìm hiểu được là thuộc tính `sub` trong Amazon Cognito.

Đây là định danh duy nhất và ổn định của mỗi người dùng trong một User Pool.

Một hướng thiết kế có thể áp dụng là sử dụng định danh `sub` để liên kết tài khoản người dùng với dữ liệu nghiệp vụ được lưu trữ trong Amazon DynamoDB, chẳng hạn như:

- Danh sách sách yêu thích.
- Lịch sử đọc sách.
- Thông tin sách do tác giả gửi lên.
- Những dữ liệu nghiệp vụ khác liên quan đến tài khoản.

Việc sử dụng một định danh ổn định giúp hệ thống quản lý mối liên hệ giữa tài khoản và dữ liệu nghiệp vụ một cách rõ ràng hơn.

Đây cũng là một hướng thiết kế em muốn tiếp tục tìm hiểu để có thể áp dụng phù hợp vào hệ thống Cloud Library.

## 4. Phân biệt xác thực và phân quyền

Một điểm em nhận thấy cần phân biệt rõ khi xây dựng hệ thống có nhiều loại tài khoản là Authentication và Authorization.

Mặc dù hai khái niệm này có liên quan đến nhau, chúng đảm nhận những vai trò khác nhau trong quá trình bảo mật ứng dụng.

### 4.1. Authentication – Xác thực

Authentication là quá trình xác minh danh tính của người dùng.

Nói một cách đơn giản, Authentication giúp hệ thống trả lời câu hỏi:

**Người đang truy cập hệ thống là ai?**

Ví dụ, khi người dùng đăng nhập bằng email và mật khẩu, Amazon Cognito hỗ trợ kiểm tra thông tin xác thực để xác định danh tính của người dùng.

### 4.2. Authorization – Phân quyền

Authorization là quá trình xác định người dùng đã được xác thực có quyền truy cập những tài nguyên hoặc thực hiện những thao tác nào trong hệ thống.

Authorization giúp hệ thống trả lời câu hỏi:

**Người dùng được phép thực hiện những gì?**

Ví dụ, trong Cloud Library:

| Nhóm người dùng | Chức năng |
|---|---|
| Độc giả (Reader) | Xem sách và lưu sách vào danh sách yêu thích. |
| Tác giả (Author) | Gửi sách để xét duyệt. |
| Thủ thư (Librarian) | Thực hiện các chức năng quản lý nghiệp vụ thư viện. |
| Quản trị viên (Administrator) | Thực hiện các chức năng quản trị hệ thống. |

Amazon Cognito hỗ trợ quá trình xác thực và cung cấp thông tin danh tính của người dùng.

Tuy nhiên, các quy tắc phân quyền nghiệp vụ vẫn cần được ứng dụng và Backend kiểm tra phù hợp, không thể chỉ dựa vào việc ẩn hoặc hiển thị chức năng trên giao diện.

### 4.3. User Pool Groups

Trong quá trình tìm hiểu thêm về Amazon Cognito, em nhận thấy User Pools cũng hỗ trợ tính năng Groups để phân nhóm người dùng.

Đối với Cloud Library, đây là một tính năng có thể tiếp tục nghiên cứu để hỗ trợ quản lý những nhóm tài khoản như:

- Reader.
- Author.
- Librarian.
- Administrator.

Thông tin nhóm của người dùng có thể được cung cấp thông qua claim `cognito:groups` trong ID Token và Access Token.

Ứng dụng hoặc Backend có thể sử dụng thông tin này như một phần của quá trình kiểm tra quyền truy cập.

Tuy nhiên, việc người dùng thuộc một Group không đồng nghĩa với việc họ được phép thực hiện mọi thao tác liên quan đến nhóm đó. Backend vẫn cần kiểm tra các quy tắc nghiệp vụ và quyền truy cập đối với từng tài nguyên cụ thể.

Qua những nội dung này, em hiểu rằng **xác thực thành công không đồng nghĩa với việc người dùng có toàn quyền truy cập vào hệ thống.**

Đây là một kiến thức quan trọng khi phát triển những ứng dụng có nhiều nhóm người dùng và yêu cầu bảo mật khác nhau.

## 5. Những khó khăn và kinh nghiệm rút ra

Khi mới tiếp cận Amazon Cognito, em cần thời gian để phân biệt các thành phần như User Pool, App Client và những bước trong quy trình xác minh tài khoản.

Bên cạnh đó, việc kết nối giao diện đăng ký, đăng nhập với AWS cũng yêu cầu kiểm tra kỹ các thông số cấu hình và cách ứng dụng xử lý kết quả trả về.

### 5.1. Những khó khăn trong quá trình tìm hiểu

Một số nội dung em cần quan tâm khi tiếp cận Amazon Cognito bao gồm:

- Phân biệt vai trò của User Pool và App Client.
- Hiểu rõ quy trình đăng ký và xác minh tài khoản.
- Kiểm tra các thông số cấu hình khi kết nối ứng dụng với Amazon Cognito.
- Tìm hiểu cách ứng dụng quản lý trạng thái đăng nhập.
- Phân biệt chức năng của các loại Token.
- Hiểu rõ sự khác biệt giữa xác thực và phân quyền.

Những nội dung này giúp em nhận thấy rằng việc tích hợp dịch vụ xác thực không chỉ dừng lại ở khả năng đăng nhập thành công mà còn cần quan tâm đến toàn bộ vòng đời của tài khoản người dùng.

### 5.2. Một số lưu ý em rút ra khi tìm hiểu Amazon Cognito

Thông qua quá trình tìm hiểu và thực hành, em rút ra một số điểm cần chú ý:

- Cần xác định rõ phương thức đăng ký và đăng nhập ngay từ đầu.

- Nên lựa chọn cấu hình User Pool và App Client phù hợp với loại ứng dụng.

- Nên kiểm tra đầy đủ quy trình đăng ký, xác minh email, đăng nhập và đăng xuất.

- Không nên lưu mật khẩu người dùng trong bảng dữ liệu nghiệp vụ.

- Không sử dụng Client Secret trong ứng dụng Frontend không có khả năng bảo mật thông tin này.

- Cần phân biệt xác thực tài khoản với kiểm tra quyền truy cập.

- Không đưa thông tin nhạy cảm như mật khẩu, Token hoặc Client Secret lên mã nguồn công khai.

- Khi xây dựng các chức năng yêu cầu đăng nhập, Backend cần kiểm tra tính hợp lệ của Token và quyền thực hiện thao tác.

- Cần quan tâm đến chữ ký, thời gian hết hạn, đơn vị phát hành và các claim liên quan khi xác minh Token.

- Không nên chỉ dựa vào việc ẩn hoặc hiển thị các chức năng trên giao diện để thực hiện phân quyền.

Một bài học quan trọng đối với em là các chức năng liên quan đến tài khoản cần được kiểm thử theo cả quy trình, thay vì chỉ kiểm tra riêng việc đăng nhập thành công.

Thông qua quá trình thực hành, em cũng nhận thấy rằng việc sử dụng một dịch vụ xác thực được quản lý như Amazon Cognito giúp giảm bớt khối lượng công việc triển khai, nhưng nhà phát triển vẫn cần chịu trách nhiệm đối với cách cấu hình, quản lý quyền truy cập và bảo mật ứng dụng.

## 6. Kết luận

Amazon Cognito là một dịch vụ hỗ trợ quản lý danh tính và xác thực người dùng cho các ứng dụng web và di động trên nền tảng AWS.

Qua quá trình tìm hiểu và thực hành với Amazon Cognito, em nhận thấy việc sử dụng một dịch vụ xác thực được quản lý giúp giảm bớt những công việc phải tự xây dựng và vận hành hệ thống tài khoản.

Đối với dự án Cloud Library Management System, Amazon Cognito là một thành phần quan trọng trong quá trình phát triển các chức năng tài khoản người dùng.

Thông qua quá trình tìm hiểu và thực hành, em đã có thêm kiến thức về:

- Vai trò của Amazon Cognito trong ứng dụng web.
- Cách cấu hình User Pool và App Client.
- Quy trình đăng ký, xác minh email và đăng nhập.
- Vai trò của các loại Token trong quá trình xác thực.
- Sự khác biệt giữa Authentication và Authorization.
- Khả năng kết hợp Amazon Cognito với Amazon DynamoDB.
- Những vấn đề cần lưu ý khi quản lý danh tính và bảo mật ứng dụng.

Bên cạnh việc biết cách cấu hình User Pool và App Client, em cũng hiểu rõ hơn về sự khác biệt giữa xác thực, phân quyền và quản lý dữ liệu nghiệp vụ.

Trong thời gian tới, em muốn tiếp tục tìm hiểu sâu hơn về cơ chế Token, User Pool Groups, kiểm tra quyền truy cập và cách bảo vệ API khi tích hợp Amazon Cognito vào các ứng dụng thực tế.

**Hy vọng bài viết có thể giúp những bạn mới tiếp cận Amazon Cognito có thêm góc nhìn về cách ứng dụng dịch vụ này vào một dự án web, cũng như hiểu rõ hơn những yếu tố cần quan tâm khi xây dựng hệ thống xác thực người dùng trên nền tảng điện toán đám mây.**

## 7. Tài liệu tham khảo

- [Amazon Cognito – AWS](https://aws.amazon.com/cognito/)

- [Amazon Cognito User Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)

- [Amazon Cognito User Pool App Clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)

## 8. Minh chứng chia sẻ bài viết trên cộng đồng

Sau quá trình tìm hiểu và thực hành với Amazon Cognito trong dự án Cloud Library Management System, em đã tổng hợp những kiến thức và kinh nghiệm tiếp thu được thành bài viết chia sẻ trên cộng đồng AWS Study Group – First Cloud Journey.

Việc chia sẻ bài viết giúp em củng cố kiến thức về xác thực người dùng, rèn luyện khả năng trình bày nội dung kỹ thuật và nâng cao khả năng tự học trong quá trình thực tập.

Bên cạnh đó, đây cũng là cơ hội để em chia sẻ những kiến thức đã tìm hiểu với cộng đồng những người đang học tập và làm việc trong lĩnh vực điện toán đám mây.

### Hình ảnh minh chứng

![overview](/images/3-Blog/Blog2/Blog1.jpg)

![overview](/images/3-Blog/Blog2/Blog2.jpg)

![overview](/images/3-Blog/Blog2/Blog3.jpg)

![overview](/images/3-Blog/Blog2/Blog4.jpg)

### Đường dẫn bài viết

- **Nền tảng:** Facebook.
- **Cộng đồng:** AWS Study Group – First Cloud Journey.
- **Chủ đề:** Tìm hiểu Amazon Cognito và ứng dụng xác thực người dùng trong dự án Cloud Library Management System.
- **Link bài viết:** [Xem bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2349109312520694/?rdid=ZYnH7TNOLWm64Cin#)
