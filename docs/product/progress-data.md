# Tiến Bộ Và Dữ Liệu Học Tập

## Mục Đích

Sản phẩm nên ghi nhớ đủ hoạt động học để giúp người học cải thiện theo thời
gian. Dữ liệu được lưu nên phục vụ ôn tập, cá nhân hóa và insight tiến bộ mà
không thu thập thông tin không cần thiết.

## Bản Ghi Cốt Lõi

### Bài Học

Bài học đại diện cho một phiên viết lại hoặc sửa lỗi đã hoàn thành.

Các trường cần định nghĩa khi implementation:

- Đoạn tiếng Việt nguồn.
- Bản thử tiếng Anh tùy chọn của người học.
- Bản viết lại tiếng Anh được sinh.
- Ngữ cảnh đã chọn.
- Độ khó đã chọn.
- Tóm tắt giải thích.
- Điểm số.
- Thời điểm tạo.
- Trạng thái lưu.

### Lỗi Sai

Lỗi sai đại diện cho một phần sửa lỗi hoặc một pattern tìm thấy trong bản thử
của người học.

Nhóm lỗi dự kiến:

- Ngữ pháp.
- Từ vựng.
- Trật tự từ.
- Sắc thái.
- Độ rõ ràng.
- Cấu trúc.

### Mục Từ Vựng

Mục từ vựng đại diện cho một từ, cụm từ hoặc cách diễn đạt được lưu từ bài học.

Các trường dự kiến:

- Cụm tiếng Anh.
- Nghĩa tiếng Việt.
- Câu ví dụ.
- Bài học nguồn.
- Nhãn độ khó.
- Trạng thái ôn tập.

### Thẻ Ôn Tập

Thẻ ôn tập là một prompt học được sinh từ mục từ vựng, lỗi sai hoặc mẫu câu.

Các loại thẻ dự kiến:

- Nhớ nghĩa.
- Điền vào chỗ trống.
- Viết lại câu.
- Sửa lỗi.

## Chỉ Số Tiến Bộ

Sản phẩm sau này nên tính:

- Tổng số bài học đã hoàn thành.
- Số bài học mỗi tuần.
- Điểm viết trung bình theo ngữ cảnh.
- Nhóm lỗi lặp lại nhiều nhất.
- Số từ vựng đã lưu.
- Độ chính xác khi ôn tập.
- Số thẻ đến hạn ôn.
- Chuỗi ngày học.

## Quy Tắc Cá Nhân Hóa

Ứng dụng có thể cá nhân hóa bài tập tương lai dựa trên:

- Nhóm lỗi lặp lại.
- Thẻ từ vựng trả lời sai.
- Ngữ cảnh ưa thích.
- Cấp độ mục tiêu đã chọn.
- Nội dung bài học gần đây.

Ứng dụng không nên cá nhân hóa quá mức từ một bài học duy nhất. Nên ưu tiên bằng
chứng lặp lại trước khi đưa ra kết luận dài hạn.

## Kỳ Vọng Privacy

Bài viết của người học có thể chứa nội dung cá nhân. Hành vi sản phẩm nên giả
định rằng đoạn văn, bản nháp, phần sửa lỗi và lịch sử bài học là riêng tư.

Trước khi hỗ trợ tài khoản production, cần quyết định:

- Người dùng có thể xóa lịch sử bài học hay không.
- Input/output AI được giữ trong bao lâu.
- Có lưu raw provider response hay không.
- Analytics có thể dùng metadata ẩn danh suy ra từ văn bản hay không.
- Có cần export dữ liệu học tập hay không.

## Phạm Vi Dữ Liệu MVP

MVP có thể bắt đầu với:

- Lịch sử bài học lưu local hoặc database.
- Mục từ vựng đã lưu.
- Nhóm lỗi cơ bản.
- Điểm số cơ bản.

MVP nên hoãn:

- Dữ liệu người học hiển thị cho giáo viên.
- Chia sẻ theo nhóm/lớp học.
- Hồ sơ công khai.
- Thuật toán spaced repetition phức tạp.
- Dashboard phân tích dài hạn.
