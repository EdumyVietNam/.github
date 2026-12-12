# Kế hoạch viết lại profile/README.md

## 1. Định hướng biên tập

README sẽ là trang sản phẩm của EDUMY trên GitHub, định vị một dịch vụ học trực tuyến hoàn chỉnh, sẵn sàng phục vụ học viên, giảng viên và người quản trị. Người đọc cần thấy giá trị sử dụng, trải nghiệm chính và điểm bắt đầu sử dụng dịch vụ.

Định vị biên tập đã chốt: sản phẩm ready to service. Không đưa bối cảnh khóa luận, trường học, giảng viên hướng dẫn, lời cảm ơn, giới thiệu cá nhân hay nhóm thực hiện vào README. PDF chỉ là nguồn tra cứu nội bộ; không xuất hiện như tài liệu học thuật tham chiếu trên trang sản phẩm.

- Ngôn ngữ: tiếng Việt; giữ tên công nghệ và thuật ngữ quen thuộc như Web, Mobile, API, RAG.
- Giọng văn: trực tiếp, tích cực, mô tả happy path bằng hành động cụ thể.
- Đối tượng: học viên tìm nơi học, giảng viên muốn cung cấp khóa học, đối tác và lập trình viên muốn tìm hiểu nền tảng.
- Cách diễn đạt: dùng hiện tại, chủ động như “Khám phá khóa học”, “Học theo từng bài”, “Xây dựng khóa học”; bỏ cách kể “đề tài xây dựng”, “nhóm đã thực hiện”, “kết quả đạt được”, “demo” và “thử nghiệm”.
- Độ dài mục tiêu: khoảng 900–1.200 từ, 7 phần chính.
- Phân bổ tương đối: 60% giới thiệu và trải nghiệm, 30% kỹ thuật, 10% ảnh minh họa. Đây là ưu tiên biên tập, không phải tỷ lệ chiều cao trang bắt buộc.
- README giới thiệu không chứa bảng tiến độ, tỷ lệ hoàn thành, kết quả audit, lỗi, hạn chế hay backlog.
- Trình bày năng lực sản phẩm bằng lợi ích và hành động cụ thể. Các số liệu, cam kết SLA, huy hiệu uptime và liên kết sử dụng phải có căn cứ thực tế trước khi công bố.

**Quyết định về kỹ thuật:** Có giới thiệu. Dành một phần đủ rõ cho kiến trúc và một bảng công nghệ ngắn; giải thích công nghệ phục vụ trải nghiệm nào. Không cần liệt kê toàn bộ dependency, endpoint, cấu hình triển khai hoặc hướng dẫn cài đặt trong trang profile.

## 2. Căn cứ nội dung đã đọc

| Nguồn | Cách sử dụng khi viết |
| --- | --- |
| `profile/README.md` hiện tại | Tra cứu tên các phân hệ; thay toàn bộ cấu trúc báo cáo audit bằng dàn ý giới thiệu bên dưới |
| `/home/quangnhathung/HungQuang_WorkSpace/Edumy/final/CNTT-KLCN071.pdf`, mở đầu và chương 2 | Chọn mục tiêu, đối tượng và hành trình nghiệp vụ |
| PDF, mục 3.1, trang in 73 trở đi | Kiến trúc client–server, bốn backend ASP.NET Core và PostgreSQL dùng chung |
| PDF, mục 3.3, trang in 146–154 | Giới thiệu trợ giảng theo khóa học, truy xuất học liệu và dẫn nguồn bằng RAG |
| PDF, mục 3.4, trang in 155 trở đi | Tìm màn hình ứng viên; đối chiếu với ứng dụng trước khi dùng làm ảnh sản phẩm thực tế |
| PDF, mục 5.6 | Tóm tắt quy trình đóng gói, phát hành và triển khai |
| `FE/EWebsite/package.json` | Đã đối chiếu React 19, TypeScript, Vite, SignalR client |
| `FE/Emobile/pubspec.yaml` | Đã đối chiếu Flutter/Dart, Riverpod, Dio, GoRouter |
| `BE/SystemManagementModule/Presentation.SystemManagement.API/Presentation.SystemManagement.API.csproj` và `Presentation.Context/Presentation.Context.csproj` | Đã đối chiếu .NET 8 và EF Core/Npgsql |
| `AIModule/pyproject.toml` và `AIModule/README.md` | Đã đối chiếu Python 3.12, FastAPI và thành phần RAG; dùng mã tích hợp hiện tại để chốt chi tiết kết nối khi viết |

Các đường dẫn ngoài repository ở trên là nguồn tham khảo nội bộ cho người biên soạn. README công khai sẽ dùng liên kết GitHub và ảnh được lưu trong repository.

README audit cũ và README của AIModule có mô tả ở các thời điểm khác nhau. Khi viết, ưu tiên kiểm tra mã hiện tại cho tên module, luồng gọi AI và công nghệ; không sao chép kết luận cũ thành thông điệp giới thiệu.

## 3. Dàn ý README đề xuất

| Thứ tự | Phần | Nội dung và mức chi tiết |
| --- | --- | --- |
| 1 | EDUMY — Học tập và giảng dạy trực tuyến | Tên sản phẩm, thông điệp giá trị 2–3 câu; logo nhỏ; lời mời “Khám phá khóa học” và “Bắt đầu giảng dạy” trỏ tới địa chỉ dịch vụ đã xác minh |
| 2 | Một nền tảng cho học và giảng dạy | Ba nhóm người dùng: học viên học và theo dõi kết quả; giảng viên xây dựng nội dung và theo dõi hoạt động; quản trị viên tổ chức, duyệt và quản lý nền tảng |
| 3 | Hành trình học tập cùng EDUMY | Khám phá khóa học → đăng ký/đăng nhập → ghi danh/thanh toán → học bài → kiểm tra → xem kết quả và chứng chỉ theo điều kiện khóa học; đặt trợ giảng và trao đổi với giảng viên trong bối cảnh học tập |
| 4 | Những trải nghiệm nổi bật | Khoảng 5 nhóm: học liệu và tiến độ; đề thi và kết quả; trợ giảng RAG; trao đổi và thông báo; công cụ giảng dạy/quản trị. Mỗi nhóm 1–2 câu, tránh lặp hành trình ở phần 3 |
| 5 | Hình ảnh sản phẩm | Một khu vực gọn với 2 ảnh, tối đa 3; mỗi ảnh có chú thích ngắn, thể hiện màn hình có dữ liệu và thao tác thành công |
| 6 | Kiến trúc và công nghệ | Một sơ đồ Mermaid tổng quan, một bảng 6 hàng và đoạn giải thích RAG ngắn; khoảng 250–350 từ |
| 7 | Bắt đầu cùng EDUMY | Liên kết sử dụng Web và kênh liên hệ/hỗ trợ chính thức đã xác minh; chỉ thêm liên kết tải Mobile khi có bản phân phối thật. Đặt liên kết mã nguồn gọn ở cuối để lập trình viên tìm hiểu thêm |

Mẫu đoạn mở đầu để thống nhất giọng văn:

> Khám phá khóa học, học theo nhịp độ của bạn và theo dõi từng bước tiến bộ cùng EDUMY. Bài học, bài kiểm tra, trợ giảng AI và trao đổi với giảng viên được kết nối trong một không gian học tập trên Web và Mobile. Với giảng viên, EDUMY cung cấp công cụ xây dựng khóa học, tổ chức đánh giá và đồng hành cùng học viên.

## 4. Phạm vi phần kỹ thuật

| Lớp | Công nghệ dự kiến nêu | Ý nghĩa cần giải thích |
| --- | --- | --- |
| Website | React, TypeScript, Vite | Giao diện học tập, giảng dạy và quản trị trên trình duyệt |
| Mobile | Flutter, Dart | Trải nghiệm học trên thiết bị di động |
| Backend | ASP.NET Core .NET 8, EF Core | Bốn module: Authentication, Course Management, Payment, System Management |
| Dữ liệu | PostgreSQL, pgvector | Lưu dữ liệu nghiệp vụ và vector học liệu phục vụ truy xuất |
| Trợ giảng | Python, FastAPI, RAG; Ollama/Gemini theo cấu hình | Tìm nội dung liên quan trong khóa học để xây dựng câu trả lời có nguồn tham khảo |
| Tương tác và triển khai | SignalR; Docker Compose, Nginx, GitHub Actions, GHCR | Trao đổi/thông báo thời gian thực và quy trình đóng gói, phát hành ứng dụng |

Sơ đồ sẽ thể hiện Web/Mobile → Nginx → bốn backend → PostgreSQL dùng chung; nhánh backend nghiệp vụ → FastAPI → truy xuất học liệu và mô hình AI. Chốt mũi tên gọi AI theo mã hiện tại trước khi đưa vào README. Giữ khoảng 10–12 nút, gom chi tiết ngoài luồng chính.

Đoạn RAG chỉ cần giải thích: học liệu được phân đoạn và lập chỉ mục; câu hỏi được dùng để tìm các đoạn liên quan; mô hình tạo câu trả lời kèm nguồn tham khảo. Nêu đúng phạm vi học liệu được xử lý trong mã. Tránh gọi kiến trúc là microservices có database riêng, vì bốn backend đang dùng PostgreSQL chung.

## 5. Kế hoạch hình ảnh sản phẩm

Ảnh đóng vai trò minh họa cho nội dung. Ưu tiên hai ảnh màn hình thật:

| Ưu tiên | Màn hình | Nội dung cần thấy | Nguồn đối chiếu trong PDF |
| --- | --- | --- | --- |
| 1 | Không gian học tập Web | Nội dung bài học, danh sách bài/chương, tiến độ hoặc điều hướng bài | Hình 3.73–3.74, trang in 171 |
| 2 | Xây dựng khóa học hoặc tổng quan giảng viên | Nội dung khóa học hoặc số liệu học tập có dữ liệu mẫu rõ ràng | Nhóm màn hình giảng viên trong mục 3.4 |
| 3, tùy chọn | Mobile học tập hoặc kết quả/chứng chỉ | Một góc nhìn bổ sung cho hai ảnh trên | Nhóm giao diện Mobile hoặc chứng chỉ trong mục 3.4 |

Quy trình chuẩn bị ảnh:

1. Tìm ảnh chụp gốc và đối chiếu với ứng dụng. Hình trong chương thiết kế của PDF và thư mục `Design/` chỉ là ứng viên cho đến khi xác nhận nguồn; không tự coi mockup là ảnh sản phẩm thật.
2. Nếu cần, chụp ứng dụng bằng dữ liệu demo. Chọn trạng thái đã tải đủ nội dung, chữ dễ đọc và thao tác thành công.
3. Dùng tài khoản demo; tránh để thông tin cá nhân hoặc giao dịch thật xuất hiện trong ảnh.
4. Xuất PNG/WebP, giữ nguyên nội dung giao diện; dùng kích thước vừa đủ đọc trên GitHub và hướng tới dưới 500 KB/ảnh.
5. Lưu vào `profile/assets/`, tên dự kiến `learning-workspace.webp`, `instructor-workspace.webp`, `mobile-learning.webp`. Đây là tên dự kiến, chưa phải asset đã tạo.
6. Nhúng bằng URL GitHub tuyệt đối trỏ tới đúng nhánh và repository `EdumyVietNam/.github`, thêm alt text và chú thích. Kiểm tra cả trang file README lẫn trang profile tổ chức.

Không dùng ảnh sinh bằng AI hoặc mockup để đại diện cho sản phẩm thực tế. Không đưa cả trang PDF vào gallery. Nếu trích ảnh từ PDF, lấy riêng vùng màn hình và xác nhận đó là giao diện ứng dụng đã chạy.

## 6. Trình tự thực hiện bản viết lại

1. Đối chiếu chức năng và luồng tích hợp từ mã hiện tại, tập trung vào các thông tin sẽ xuất hiện trong dàn ý; xác minh địa chỉ dịch vụ, đường dẫn khám phá khóa học/giảng dạy, kênh hỗ trợ và bản phân phối Mobile. Lấy liên kết mã nguồn từ remote thực tế. Chỉ đưa các điểm truy cập thật vào trang công khai.
2. Viết phần mở đầu, ba nhóm người dùng và hành trình học tập; dùng ngôn ngữ sản phẩm, mô tả happy path.
3. Viết các trải nghiệm nổi bật, tránh lặp thông tin và tránh tuyên bố vượt bằng chứng.
4. Viết phần kỹ thuật, dựng sơ đồ và bảng công nghệ theo mục 4.
5. Chuẩn bị và chọn 2 ảnh thật theo mục 5; chỉ thêm ảnh thứ ba nếu mang lại thông tin mới.
6. Thay nội dung `profile/README.md`, thêm ảnh vào `profile/assets/`; giữ kế hoạch này trong `docs/` để tra cứu biên tập.
7. Kiểm tra Markdown, liên kết, ảnh và Mermaid; đọc lại toàn văn trên chiều rộng desktop và mobile.

## 7. Tiêu chí hoàn tất bản viết lại

- Đoạn đầu trả lời rõ EDUMY là gì và phục vụ ai.
- Toàn trang thể hiện EDUMY là sản phẩm cung cấp dịch vụ, dùng giọng văn hiện tại và lời mời sử dụng rõ ràng.
- Không có bối cảnh khóa luận, trường, lời cảm ơn, giới thiệu nhóm/cá nhân hoặc cách kể quá trình thực hiện đề tài.
- Có điểm bắt đầu sử dụng dịch vụ và kênh liên hệ chính thức đã xác minh; liên kết mã nguồn đóng vai trò bổ sung.
- Các phần sản phẩm trình bày hành trình thành công, có học tập, giảng dạy và quản trị.
- Không còn tiêu đề báo cáo tình trạng, mốc khảo sát, tỷ lệ hoàn thành, bảng lỗi, hạn chế hay lộ trình khắc phục.
- Có phần kỹ thuật ngắn, sơ đồ đúng quan hệ dữ liệu và bảng công nghệ đã đối chiếu với mã.
- Có 2–3 ảnh sản phẩm thực tế đã kiểm tra nguồn, lưu trong repository và hiển thị đúng trên GitHub.
- Các liên kết công khai trỏ tới repository/tài liệu thật; không có đường dẫn máy cá nhân, liên kết placeholder hoặc huy hiệu trạng thái không có căn cứ.
- Nội dung tiếng Việt nhất quán, không quảng cáo bằng số liệu hiệu năng, người dùng hoặc độ chính xác chưa được đo.
- Dung lượng nội dung và gallery giữ đúng ưu tiên: giới thiệu sản phẩm là phần chính, kỹ thuật hỗ trợ tìm hiểu dự án, ảnh là phần nhỏ.

**Đầu ra của bước lập kế hoạch:** tài liệu này. Bước viết lại sẽ tạo README mới và bộ ảnh theo các tiêu chí trên.
