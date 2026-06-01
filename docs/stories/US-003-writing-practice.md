# US-003 Luyện Viết Trước Khi Xem Gợi Ý

## Trạng Thái

planned

## Lane

normal

## Thứ Tự Chạy

3

## Phụ Thuộc

- `US-001`
- `US-002`

## Hợp Đồng Sản Phẩm

Người học có thể tự viết bản tiếng Anh trước, sau đó nhận bản sửa, danh sách lỗi
và so sánh với bản gợi ý để học chủ động hơn.

## Tài Liệu Sản Phẩm Liên Quan

- `docs/product/learning-workflows.md`
- `docs/product/ai-feedback.md`

## Tiêu Chí Chấp Nhận

- Người học có thể bật chế độ viết tiếng Anh trước.
- UI có vùng nhập bản thử tiếng Anh của người học.
- Ứng dụng trả về phiên bản đã sửa.
- Ứng dụng hiển thị danh sách lỗi được nhóm theo ngữ pháp, từ vựng, trật tự từ,
  sắc thái hoặc độ rõ ràng.
- Người học có thể so sánh bản thử, bản đã sửa và bản gợi ý.
- Người học có thể thử lại mà không mất đoạn tiếng Việt nguồn.

## Ngoài Phạm Vi

- Chưa cần lưu lỗi sai dài hạn.
- Chưa cần dashboard tiến bộ.
- Chưa cần thuật toán cá nhân hóa.

## Ghi Chú Thiết Kế

- Command: gửi bản thử tiếng Anh để sửa.
- Query: đọc kết quả sửa lỗi của phiên hiện tại.
- API: endpoint correction có input gồm đoạn tiếng Việt nguồn, bản thử tiếng
  Anh và ngữ cảnh.
- Bảng dữ liệu: chưa bắt buộc; lỗi sai có thể chỉ tồn tại trong phiên hiện tại.
- Quy tắc domain: sửa lỗi phải giữ ý gốc và giải thích lỗi quan trọng.
- Bề mặt UI: practice mode, comparison view và mistake list.

## Kiểm Chứng

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Chuẩn hóa nhóm lỗi và response correction |
| Integration | API correction trả về corrected text, mistakes và alternatives |
| E2E | Người dùng nhập bản thử, nhận bản sửa và xem so sánh |
| Platform | Không cần proof riêng ngoài provider AI |
| Release | Seed example có ít nhất một lỗi và một giải thích đúng |

## Thay Đổi Harness

Không có.

## Bằng Chứng

Chưa có bằng chứng implementation.
