# US-002 Giải Thích Bản Viết Lại

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

2

## Phụ Thuộc

- `US-001`

## Hợp Đồng Sản Phẩm

Sau khi có bản viết lại tiếng Anh, người học có thể xem giải thích ngắn gọn về
ngữ pháp, từ vựng, độ tự nhiên và sắc thái của bản viết lại.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/learning-workflows.md`
- `docs/product/ai-feedback.md`

## Tiêu Chí Chấp Nhận

- Kết quả viết lại hiển thị phần giải thích riêng.
- Giải thích chỉ tập trung vào các điểm quan trọng của đoạn hiện tại.
- Khi có thể, ứng dụng mapping ý tiếng Việt sang câu hoặc cụm tiếng Anh tương
  ứng.
- Giải thích nêu ít nhất một điểm về ngữ pháp hoặc cấu trúc.
- Giải thích nêu ít nhất một điểm về từ vựng hoặc cách diễn đạt tự nhiên.
- Nếu AI không chắc cách hiểu, output phải thể hiện sự không chắc chắn thay vì
  khẳng định sai.

## Ngoài Phạm Vi

- Chưa cần chấm điểm.
- Chưa cần lưu giải thích vào lịch sử.
- Chưa cần sinh bài tập.

## Ghi Chú Thiết Kế

- Command: yêu cầu viết lại kèm giải thích.
- Query: đọc phần giải thích của kết quả hiện tại.
- API: response cần có field tách biệt cho `rewrite` và `explanation`.
- Bảng dữ liệu: chưa cần nếu chưa lưu lịch sử.
- Quy tắc domain: giải thích phải ngắn, cụ thể và không làm lệch nghĩa gốc.
- Bề mặt UI: panel giải thích nằm cạnh hoặc dưới bản viết lại.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Parser/normalizer cho response giải thích |
| Integration | API trả về rewrite và explanation với shape hợp lệ |
| E2E | Người dùng sinh bản viết lại và thấy phần giải thích |
| Platform | Không cần proof riêng ngoài story nền tảng |
| Release | Seed example có explanation đủ ngắn và đúng trọng tâm |

## Thay Đổi Harness

Không có.

## Bằng Chứng

Chưa có bằng chứng implementation.
