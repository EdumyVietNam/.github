# Ảnh và kiểm tra bản README

Tài liệu bảo trì nội bộ cho `profile/README.md`. Nguồn tham khảo không được đưa vào nội dung trang sản phẩm.

## Nguồn ảnh

Hai ảnh JPEG được trích nguyên bản từ `final/CNTT-KLCN071.pdf` trong workspace EDUMY, không dựng lại hoặc thay nội dung giao diện.

| Asset | Nguồn | Kích thước | Dung lượng |
| --- | --- | --- | --- |
| `profile/assets/learning-workspace.jpg` | Hình 3.73, trang in 171, trang PDF 196, image xref 1038 | 1430 × 623 | 88.880 byte |
| `profile/assets/instructor-workspace.jpg` | Hình 3.93, trang in 181, trang PDF 206, image xref 1068 | 1430 × 624 | 114.523 byte |

Đã xem trực tiếp cả hai ảnh, đối chiếu cấu trúc màn hình với các thành phần học tập và quản lý khóa học trong `FE/EWebsite/src/features/`. Danh mục khóa học công khai cũng đã được mở trên dịch vụ để đối chiếu tên nội dung và nhận diện EDUMY.

README sử dụng URL ảnh tuyệt đối theo nhánh `main` của repository `EdumyVietNam/.github` để dùng cho cả trang file và profile tổ chức. Cần phát hành README cùng thư mục `profile/assets/`.

## Kiểm tra ngày 12/12/2026

- Đọc lại nội dung: giọng văn sản phẩm, hành trình sử dụng thành công, không có bối cảnh học thuật, cảm ơn, báo cáo tình trạng hoặc danh sách hạn chế.
- Hai ảnh JPEG mở được, có alt text và chú thích; tổng dung lượng 203.403 byte. Gallery dùng `details` để giữ trang gọn.
- Bản xem trước cục bộ dùng Marked 15 và Mermaid 11: sơ đồ render thành SVG; ảnh tải đầy đủ ở viewport 1280 × 900 và 390 × 844; không tràn ngang toàn trang.
- Đã kiểm tra trực quan bản render; bảng và gallery hiển thị được trên mobile.
- Địa chỉ dịch vụ gốc trả HTTP 200; danh mục `/vi/courses` hiển thị dữ liệu thực trên trình duyệt.
- `/vi/register`, `/vi/help-center` và `/vi/profile/instructor-application` trả HTTP 200. Đường dẫn yêu cầu giảng viên chuyển người chưa đăng nhập tới login và giữ `returnUrl` đúng.
- Địa chỉ hỗ trợ được đối chiếu với liên kết email trong ứng dụng; các URL repository được lấy từ Git remote cục bộ.
- `git diff --check` không báo lỗi.

Kiểm tra render được thực hiện trên bản xem trước cục bộ với ảnh ánh xạ tới asset trong workspace. Việc hiển thị URL ảnh công khai trên GitHub sẽ có hiệu lực khi các file được đẩy lên nhánh `main`; bước này chưa thực hiện.
