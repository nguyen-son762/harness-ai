# US-005 Lưu Lịch Sử Bài Học

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

5

## Phụ Thuộc

- `US-001`
- `US-002`

## Hợp Đồng Sản Phẩm

Người học có thể lưu một bài học đã hoàn thành và mở lại lịch sử để xem đoạn
tiếng Việt, bản tiếng Anh, giải thích và các mục học liên quan.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/learning-workflows.md`
- `docs/product/progress-data.md`

## Tiêu Chí Chấp Nhận

- Người học có thể lưu bài học sau khi sinh kết quả.
- Lịch sử hiển thị danh sách bài học đã lưu.
- Người học có thể mở lại một bài học đã lưu.
- Bài học đã lưu chứa đoạn tiếng Việt nguồn, ngữ cảnh, độ khó, bản viết lại và
  phần giải thích nếu có.
- UI xử lý trạng thái chưa có lịch sử.
- Dữ liệu cá nhân không được hiển thị công khai.

## Ngoài Phạm Vi

- Chưa cần tài khoản người dùng production.
- Chưa cần đồng bộ cloud nếu MVP chọn storage local/session.
- Chưa cần xóa lịch sử hàng loạt.

## Ghi Chú Thiết Kế

- Command: lưu bài học.
- Query: đọc danh sách bài học và chi tiết bài học.
- API: tùy stack; có thể bắt đầu local-only hoặc backend persistence.
- Bảng dữ liệu: `lessons` nếu dùng database.
- Quy tắc domain: bài học là dữ liệu riêng tư của người học.
- Bề mặt UI: save action, history list và lesson detail.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Validate lesson record tối thiểu |
| Integration | Lưu và đọc lại lesson đúng dữ liệu |
| E2E | Người dùng lưu bài học và mở lại từ lịch sử |
| Platform | Nếu có database, smoke check kết nối môi trường |
| Release | Privacy copy hoặc ghi chú dữ liệu riêng tư trước launch |

## Thay Đổi Harness

Story này có thể cần decision nếu chọn database hoặc mô hình tài khoản.

## Bằng Chứng

Chưa có bằng chứng implementation.
