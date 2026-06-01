# US-004 Trích Xuất Từ Vựng Và Cụm Từ

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

4

## Phụ Thuộc

- `US-001`
- `US-002`

## Hợp Đồng Sản Phẩm

Sau mỗi bản viết lại, người học có thể xem danh sách từ vựng và cụm từ hữu ích
được trích xuất từ output tiếng Anh.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/learning-workflows.md`
- `docs/product/ai-feedback.md`
- `docs/product/progress-data.md`

## Tiêu Chí Chấp Nhận

- Kết quả bài học có danh sách từ/cụm từ hữu ích.
- Mỗi mục có cụm tiếng Anh, nghĩa tiếng Việt và câu ví dụ.
- Mỗi mục có nhãn độ khó hoặc mức sử dụng đơn giản.
- Danh sách ưu tiên cụm thực tế, tránh từ hiếm không cần thiết.
- Người học có thể chọn mục muốn lưu cho ôn tập sau.

## Ngoài Phạm Vi

- Chưa cần thuật toán spaced repetition.
- Chưa cần dashboard từ vựng.
- Chưa cần import/export danh sách từ.

## Ghi Chú Thiết Kế

- Command: trích xuất vocabulary từ kết quả rewrite.
- Query: đọc danh sách vocabulary của phiên hiện tại.
- API: response rewrite hoặc endpoint riêng cần trả về vocabulary items.
- Bảng dữ liệu: chỉ cần khi lưu mục từ vựng; có thể dùng storage đơn giản trong
  story này nếu stack đã chọn.
- Quy tắc domain: mỗi mục phải có giá trị học rõ ràng và gắn với bài học nguồn.
- Bề mặt UI: vocabulary panel và action lưu từng mục.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Validate shape của vocabulary item |
| Integration | API trả về vocabulary items hoặc lưu được mục đã chọn |
| E2E | Người dùng thấy danh sách từ vựng và lưu một mục |
| Platform | Không cần proof riêng |
| Release | Seed example có cụm hữu ích thay vì chỉ từ đơn lẻ |

## Thay Đổi Harness

Không có.

## Bằng Chứng

Chưa có bằng chứng implementation.
