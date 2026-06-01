# US-007 Dashboard Tiến Bộ

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

7

## Phụ Thuộc

- `US-005`
- `US-006`

## Hợp Đồng Sản Phẩm

Người học có thể xem tiến bộ học tập cơ bản dựa trên bài học đã lưu, lỗi thường
gặp, từ vựng đã lưu và hoạt động ôn tập.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/learning-workflows.md`
- `docs/product/progress-data.md`

## Tiêu Chí Chấp Nhận

- Dashboard hiển thị tổng số bài học đã hoàn thành.
- Dashboard hiển thị số từ vựng hoặc thẻ ôn tập đã lưu.
- Dashboard hiển thị độ chính xác ôn tập nếu có dữ liệu.
- Dashboard hiển thị nhóm lỗi lặp lại nếu có dữ liệu correction.
- Dashboard có trạng thái dữ liệu trống.
- Insight tiến bộ dùng ngôn ngữ dễ hiểu và không khẳng định quá mức từ quá ít
  dữ liệu.

## Ngoài Phạm Vi

- Chưa cần biểu đồ phức tạp.
- Chưa cần mục tiêu học theo tuần.
- Chưa cần so sánh với người học khác.

## Ghi Chú Thiết Kế

- Command: không bắt buộc.
- Query: đọc metrics tổng hợp.
- API: progress summary endpoint nếu dùng backend.
- Bảng dữ liệu: tổng hợp từ lessons, mistakes, vocabulary items và review
  cards.
- Quy tắc domain: insight dài hạn cần đủ bằng chứng lặp lại.
- Bề mặt UI: progress dashboard và empty state.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Rule tính metrics và guard dữ liệu ít |
| Integration | Query progress summary từ dữ liệu đã lưu |
| E2E | Người dùng có dữ liệu học và thấy dashboard tiến bộ |
| Platform | Không cần proof riêng |
| Release | Seed data tạo được dashboard có ý nghĩa |

## Thay Đổi Harness

Không có.

## Bằng Chứng

Chưa có bằng chứng implementation.
