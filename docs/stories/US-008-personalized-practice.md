# US-008 Bài Tập Cá Nhân Hóa Cơ Bản

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

8

## Phụ Thuộc

- `US-003`
- `US-006`
- `US-007`

## Hợp Đồng Sản Phẩm

Ứng dụng có thể đề xuất bài tập ngắn dựa trên lỗi lặp lại, từ vựng trả lời sai
hoặc ngữ cảnh học gần đây của người học.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/ai-feedback.md`
- `docs/product/progress-data.md`

## Tiêu Chí Chấp Nhận

- Ứng dụng đề xuất ít nhất một bài tập từ dữ liệu học đã có.
- Bài tập có thể là điền vào chỗ trống, viết lại câu, nối nghĩa hoặc sửa lỗi.
- Đề xuất nêu lý do ngắn gọn, ví dụ "vì bạn thường sai mạo từ".
- Ứng dụng không đưa kết luận dài hạn nếu chỉ có một bài học.
- Người học có thể hoàn thành bài tập và nhận feedback.

## Ngoài Phạm Vi

- Chưa cần lộ trình học đầy đủ.
- Chưa cần mô hình recommendation phức tạp.
- Chưa cần thông báo chủ động.

## Ghi Chú Thiết Kế

- Command: sinh bài tập cá nhân hóa.
- Query: đọc bài tập đề xuất.
- API: personalized practice endpoint nếu dùng backend.
- Bảng dữ liệu: dùng lessons, mistakes, review cards và vocabulary items.
- Quy tắc domain: cá nhân hóa phải dựa trên bằng chứng lặp lại hoặc được đánh
  dấu là gợi ý tạm thời.
- Bề mặt UI: practice suggestions và exercise view.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Rule chọn nguồn bài tập và guard dữ liệu ít |
| Integration | API sinh bài tập từ dữ liệu học đã lưu |
| E2E | Người dùng nhận bài tập đề xuất và hoàn thành một bài |
| Platform | Không cần proof riêng ngoài provider AI |
| Release | Seed data tạo được bài tập có lý do rõ ràng |

## Thay Đổi Harness

Không có.

## Bằng Chứng

Chưa có bằng chứng implementation.
