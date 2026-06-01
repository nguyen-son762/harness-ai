# US-001 Xưởng Viết Lại Nền Tảng

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

1

## Hợp Đồng Sản Phẩm

Người học có thể nhập một đoạn văn tiếng Việt, chọn ngữ cảnh và độ khó, gửi yêu
cầu viết lại và nhận một bản tiếng Anh cơ bản giữ đúng ý định ban đầu.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/overview.md`
- `docs/product/learning-workflows.md`
- `docs/product/ai-feedback.md`

## Tiêu Chí Chấp Nhận

- Người học có thể nhập đoạn văn tiếng Việt.
- Người học có thể chọn ngữ cảnh mục tiêu.
- Người học có thể chọn độ khó: đơn giản, tự nhiên hoặc nâng cao.
- Ứng dụng trả về một bản viết lại tiếng Anh.
- Bản viết lại giữ đúng ý chính, không bịa thêm thông tin cá nhân.
- UI xử lý các trạng thái input trống, đang sinh, lỗi và thành công.

## Ngoài Phạm Vi

- Chưa cần giải thích từng câu.
- Chưa cần trích xuất từ vựng.
- Chưa cần lưu lịch sử bài học.
- Chưa cần chế độ người học viết tiếng Anh trước.

## Ghi Chú Thiết Kế

- Command: gửi yêu cầu viết lại.
- Query: đọc kết quả được sinh cho phiên hiện tại.
- API: endpoint viết lại không phụ thuộc provider cụ thể sau khi chọn stack.
- Bảng dữ liệu: chưa cần cho implementation stateless đầu tiên.
- Quy tắc domain: giữ đúng ý định người học, tôn trọng ngữ cảnh đã chọn, tôn
  trọng độ khó đã chọn và tránh bịa thông tin cá nhân.
- Bề mặt UI: trang Rewrite Studio với vùng nhập liệu, bộ chọn ngữ cảnh, bộ chọn
  độ khó, action sinh kết quả và panel kết quả.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Validate input, tạo request viết lại và chuẩn hóa output tối thiểu |
| Integration | API viết lại trả về response shape hợp lệ và xử lý lỗi provider |
| E2E | Người dùng nhập tiếng Việt, chọn ngữ cảnh/độ khó và thấy bản tiếng Anh |
| Platform | Smoke check cấu hình provider khi deploy |
| Release | Ví dụ seed xác nhận output shape tối thiểu trước launch |

## Thay Đổi Harness

Story này là lát cắt nền tảng để các story sau mở rộng thêm giải thích, luyện
viết, từ vựng và dữ liệu học tập.

## Bằng Chứng

Chưa có bằng chứng implementation.
