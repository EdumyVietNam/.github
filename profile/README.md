# EDUMY — Học tập và giảng dạy trực tuyến

**Học theo nhịp độ của bạn. Chia sẻ kiến thức của bạn.**

EDUMY kết nối khóa học, bài kiểm tra, trợ giảng AI và trao đổi với giảng viên trong một không gian học tập trên Web và Mobile. Khám phá nội dung phù hợp, học theo từng bài và theo dõi kết quả trên hành trình phát triển kỹ năng của bạn.

Với giảng viên, EDUMY cung cấp công cụ xây dựng học liệu, tổ chức đánh giá và đồng hành cùng học viên từ lúc ghi danh đến khi hoàn thành khóa học.

[Khám phá khóa học](https://production.nhathungdev.site/vi/courses) · [Bắt đầu giảng dạy](https://production.nhathungdev.site/vi/profile/instructor-application) · [Trung tâm trợ giúp](https://production.nhathungdev.site/vi/help-center)

## Một nền tảng cho học và giảng dạy

**Dành cho học viên.** Tìm khóa học theo chủ đề, trình độ và mức giá. Xem nội dung, giảng viên và đánh giá trước khi lựa chọn. Quản lý khóa học, tiến độ, kết quả thi và chứng chỉ trong không gian cá nhân.

**Dành cho giảng viên.** Tổ chức khóa học theo chương và bài, kết hợp video, tài liệu và bài viết. Xây dựng đề thi, chấm bài tự luận, quản lý chứng chỉ và theo dõi doanh thu trong khu vực giảng dạy riêng.

**Dành cho người quản trị.** Quản lý tài khoản, phân quyền, danh mục, yêu cầu giảng viên và duyệt khóa học. Theo dõi hoạt động, doanh thu và công việc cần xử lý trên dashboard.

## Hành trình học tập cùng EDUMY

1. **Tìm nội dung phù hợp.** Tìm kiếm và lọc khóa học theo mục tiêu học tập.
2. **Tạo tài khoản.** Đăng ký hoặc đăng nhập bằng Google để quản lý việc học trong trang cá nhân.
3. **Ghi danh khóa học.** Thêm nội dung vào giỏ hàng, áp dụng voucher phù hợp và thanh toán bằng mã QR. Khóa học được đưa vào danh sách học tập sau khi thanh toán được xác nhận.
4. **Học theo từng bài.** Xem video, đọc bài viết, mở tài liệu và theo dõi tiến độ để tiếp tục phần học kế tiếp.
5. **Củng cố kiến thức.** Làm bài kiểm tra, xem kết quả và lịch sử làm bài. Nhận chứng chỉ trong hồ sơ khi đáp ứng yêu cầu của khóa học có cấp chứng chỉ.

Trong quá trình học, bạn có thể hỏi trợ giảng AI về nội dung khóa học hoặc nhắn tin cho giảng viên ngay từ không gian học tập.

## Những trải nghiệm nổi bật

### Học liệu tập trung, tiến độ rõ ràng

Video, bài viết và tài liệu được sắp xếp theo chương, bài. Truy cập khóa học và xem tiến độ trên Website hoặc Mobile bằng tài khoản học tập của bạn. Giao diện hỗ trợ tiếng Việt và tiếng Anh.

### Đánh giá gắn với quá trình học

Luyện tập và đánh giá với đề thi trắc nghiệm, bài tự luận. Theo dõi thời gian làm bài, câu trả lời và kết quả. Giảng viên xây dựng ngân hàng câu hỏi, nhập câu hỏi từ tệp và chấm bài trong khu vực giảng dạy.

### Trợ giảng AI theo ngữ cảnh khóa học

Đặt câu hỏi ngay khi đang học và nhận phần giải thích gắn với học liệu. Trợ giảng sử dụng RAG để tìm nội dung liên quan, đưa nguồn tham khảo vào câu trả lời và giữ ngữ cảnh hội thoại khi bạn hỏi tiếp. Lịch sử trao đổi được tổ chức theo người học và khóa học.

### Trao đổi và cập nhật kịp thời

Nhắn tin với giảng viên, bình luận bài học và chia sẻ đánh giá khóa học. Nhận thông báo về tài khoản, nội dung và các hoạt động liên quan ngay trên nền tảng.

### Công cụ xuyên suốt cho giảng viên

Từ bản nháp đến xuất bản, giảng viên quản lý thông tin khóa học, cấu trúc chương, nội dung bài và đề thi tại một nơi. Báo cáo doanh thu, danh sách bài cần chấm và quản lý chứng chỉ hỗ trợ công việc sau khi khóa học được mở cho học viên.

## Hình ảnh sản phẩm

<details>
<summary>Xem không gian học tập và quản lý khóa học</summary>

**Không gian học tập:** nội dung bài học, điều hướng chương và tiến độ được đặt trong cùng một màn hình.

![Không gian học tập EDUMY với nội dung bài viết, danh sách chương và tiến độ hoàn thành](https://raw.githubusercontent.com/EdumyVietNam/.github/main/profile/assets/learning-workspace.jpg)

**Không gian giảng dạy:** quản lý danh sách khóa học, trạng thái xuất bản và truy cập công cụ biên soạn.

![Khu vực giảng viên EDUMY với danh sách khóa học đã xuất bản và nút biên soạn](https://raw.githubusercontent.com/EdumyVietNam/.github/main/profile/assets/instructor-workspace.jpg)

</details>

## Kiến trúc và công nghệ

EDUMY sử dụng kiến trúc client–server. Website và Mobile truy cập API qua Nginx; bốn backend ASP.NET Core phân chia trách nhiệm theo danh tính, học tập, thanh toán và quản trị. Các backend sử dụng PostgreSQL chung để kết nối dữ liệu tài khoản, nội dung và giao dịch.

```mermaid
flowchart TD
    W[Website React] --> P[Cloudflare / Nginx theo cấu hình]
    M[Mobile Flutter] --> P
    P --> A[Authentication .NET 8]
    P --> C[CourseManagement .NET 8]
    P --> B[Payment .NET 8]
    P --> S[SystemManagement .NET 8 / SignalR]
    A --> D[(PostgreSQL dùng chung)]
    C --> D
    B --> D
    S --> D
    A --> S
    C --> S
    B --> S
    C --> ST[Supabase Storage]
    S --> ST
    A --> G[Google OAuth / SMTP]
    SP[SePay webhook] --> P
```

| Thành phần              | Công nghệ                                            | Vai trò                                               |
| ----------------------- | ---------------------------------------------------- | ----------------------------------------------------- |
| Website                 | React, TypeScript, Vite                              | Giao diện học tập, giảng dạy và quản trị              |
| Mobile                  | Flutter, Dart, Riverpod                              | Ứng dụng học tập trên thiết bị di động                |
| Backend                 | ASP.NET Core .NET 8, EF Core                         | API và xử lý nghiệp vụ theo từng module               |
| Dữ liệu                 | PostgreSQL, pgvector                                 | Dữ liệu nghiệp vụ, học liệu và truy xuất vector       |
| Trợ giảng AI            | Python, FastAPI, Ollama, Gemini                      | Lập chỉ mục, truy xuất nội dung và sinh câu trả lời   |
| Tương tác và triển khai | SignalR, Docker Compose, Nginx, GitHub Actions, GHCR | Chat, thông báo thời gian thực, đóng gói và phát hành |

**Học liệu trở thành ngữ cảnh cho trợ giảng.** Nội dung mô tả khóa học, chương, bài và bài viết được chuẩn hóa, chia thành các đoạn và lập chỉ mục vector. Khi người học đặt câu hỏi, dịch vụ RAG truy xuất các đoạn liên quan trong khóa học rồi cung cấp ngữ cảnh cho mô hình tạo câu trả lời kèm nguồn tham khảo. Backend nghiệp vụ kiểm tra quyền truy cập trước khi chuyển yêu cầu đến dịch vụ AI.

**Các thành phần phối hợp theo nghiệp vụ.** Authentication xử lý tài khoản và phiên đăng nhập; Course Management quản lý nội dung, ghi danh và đánh giá; Payment xử lý đơn hàng và thanh toán; System Management cung cấp công cụ quản trị, chat, thông báo và API trợ giảng. GitHub Actions đóng gói image lên GHCR, kết hợp Docker Compose và Nginx để triển khai các dịch vụ.

## Bắt đầu cùng EDUMY

[Chọn khóa học của bạn](https://production.nhathungdev.site/vi/courses), [tạo tài khoản](https://production.nhathungdev.site/vi/register) và bắt đầu hành trình học tập. Nếu muốn chia sẻ chuyên môn, gửi [yêu cầu trở thành giảng viên](https://production.nhathungdev.site/vi/profile/instructor-application) từ tài khoản của bạn.

Cần hướng dẫn sử dụng hoặc hỗ trợ? Truy cập [Trung tâm trợ giúp](https://production.nhathungdev.site/vi/help-center) hoặc [gửi email cho EDUMY](mailto:quangnhathung2005@gmail.com).

## Phụ lục — Các repository chính

Mã nguồn EDUMY được tổ chức theo ứng dụng và lĩnh vực nghiệp vụ. Các repository dưới đây phối hợp để cung cấp trải nghiệm học tập, giảng dạy và vận hành nền tảng.

| Repository             | Vai trò                                                     | Thành phần chính                                                                                         |
| ---------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| EWebsite               | Ứng dụng Web dành cho học viên, giảng viên và quản trị viên | React, TypeScript, Vite; khám phá khóa học, học trực tuyến, làm bài thi và quản lý nền tảng              |
| Emobile                | Ứng dụng học tập trên thiết bị di động                      | Flutter, Dart, Riverpod; truy cập khóa học, học liệu, tiến độ và kết quả học tập                         |
| AuthenticationModule   | Quản lý danh tính và truy cập                               | ASP.NET Core; đăng ký, đăng nhập, Google OAuth, phiên đăng nhập và hồ sơ tài khoản                       |
| CourseManagementModule | Quản lý nội dung và hoạt động học tập                       | ASP.NET Core; khóa học, chương, bài học, ghi danh, ngân hàng câu hỏi và bài thi                          |
| PaymentModule          | Xử lý giao dịch và báo cáo doanh thu                        | ASP.NET Core; đơn hàng, voucher, thanh toán QR, webhook và thống kê doanh thu                            |
| SystemManagementModule | Cung cấp nghiệp vụ quản trị và các dịch vụ dùng chung       | ASP.NET Core, SignalR; danh mục, phân quyền, chat, thông báo, API trợ giảng và migration dữ liệu         |
| AIModule               | Cung cấp trợ giảng AI theo khóa học                         | Python, FastAPI; chuẩn bị học liệu, lập chỉ mục vector, truy xuất ngữ cảnh và trả lời có nguồn tham khảo |
| Infra-cicd             | Quản lý hạ tầng triển khai                                  | Docker Compose, Nginx; cấu hình chạy dịch vụ, định tuyến, sao lưu và phục hồi dữ liệu                    |
