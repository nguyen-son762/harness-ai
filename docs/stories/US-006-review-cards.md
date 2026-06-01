# US-006 Thẻ Ôn Tập Từ Vựng Và Lỗi Sai

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

6

## Phụ Thuộc

- `US-004`
- `US-005`

## Hợp Đồng Sản Phẩm

Người học có thể ôn lại từ vựng, cụm từ hoặc lỗi sai đã lưu thông qua các thẻ
ôn tập đơn giản.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/learning-workflows.md`
- `docs/product/progress-data.md`

## Tiêu Chí Chấp Nhận

- Người học thấy danh sách thẻ ôn tập từ các mục đã lưu.
- Thẻ hỗ trợ ít nhất một kiểu prompt: nhớ nghĩa, điền vào chỗ trống hoặc sửa
  lỗi.
- Người học có thể đánh dấu trả lời đúng/sai hoặc đã nhớ/chưa nhớ.
- Trạng thái ôn tập của thẻ được cập nhật.
- UI có trạng thái không có thẻ để ôn.

## Ngoài Phạm Vi

- Chưa cần spaced repetition phức tạp.
- Chưa cần thuật toán cá nhân hóa nâng cao.
- Chưa cần notification nhắc học.

## Ghi Chú Thiết Kế

- Command: cập nhật kết quả ôn tập của thẻ.
- Query: đọc danh sách thẻ cần ôn.
- API: review cards endpoint nếu dùng backend.
- Bảng dữ liệu: `review_cards` hoặc cấu trúc tương đương nếu dùng database.
- Quy tắc domain: mỗi thẻ phải truy ngược được về lesson hoặc vocabulary item.
- Bề mặt UI: review queue, card view và action đúng/sai.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Rule tạo thẻ và cập nhật trạng thái ôn tập |
| Integration | Đọc danh sách thẻ và cập nhật kết quả ôn |
| E2E | Người dùng mở ôn tập, trả lời một thẻ và thấy trạng thái cập nhật |
| Platform | Không cần proof riêng |
| Release | Seed data có thể tạo hàng đợi ôn tập |

## Thay Đổi Harness

Không có.

## Bằng Chứng

Chưa có bằng chứng implementation.
