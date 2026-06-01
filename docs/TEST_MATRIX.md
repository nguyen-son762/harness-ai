# Ma Trận Kiểm Thử

File này ánh xạ hành vi sản phẩm với bằng chứng kiểm chứng.

Không đánh dấu một row là đã implement cho đến khi có test hoặc bằng chứng
kiểm chứng tương ứng.

## Giá Trị Trạng Thái

| Trạng thái | Ý nghĩa |
| --- | --- |
| planned | Đã được chấp nhận là hành vi mong muốn, chưa implement |
| in_progress | Đang được xây dựng |
| implemented | Đã implement và có bằng chứng |
| changed | Contract đã thay đổi sau implementation trước đó |
| retired | Không còn thuộc product contract |

## Ma Trận

| Story | Contract | Unit | Integration | E2E | Platform | Trạng thái | Bằng chứng |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HR-001 | Nền tảng architecture/auth/database/design system | planned | planned | planned | planned | planned | `docs/stories/HR-001-architecture-foundation/validation.md` |
| US-001 | Xưởng viết lại nền tảng | planned | planned | planned | planned | planned | `docs/stories/US-001-rewrite-studio.md` |
| US-002 | Giải thích bản viết lại | planned | planned | planned | no | planned | `docs/stories/US-002-explain-rewrite.md` |
| US-003 | Luyện viết trước khi xem gợi ý | planned | planned | planned | no | planned | `docs/stories/US-003-writing-practice.md` |
| US-004 | Trích xuất từ vựng và cụm từ | planned | planned | planned | no | planned | `docs/stories/US-004-vocabulary-extraction.md` |
| US-005 | Lưu lịch sử bài học | planned | planned | planned | planned | planned | `docs/stories/US-005-lesson-history.md` |
| US-006 | Thẻ ôn tập từ vựng và lỗi sai | planned | planned | planned | no | planned | `docs/stories/US-006-review-cards.md` |
| US-007 | Dashboard tiến bộ | planned | planned | planned | no | planned | `docs/stories/US-007-progress-dashboard.md` |
| US-008 | Bài tập cá nhân hóa cơ bản | planned | planned | planned | no | planned | `docs/stories/US-008-personalized-practice.md` |

## Quy Tắc Bằng Chứng

- Bằng chứng unit bao phủ rule thuần ở domain và application.
- Bằng chứng integration bao phủ enforcement backend, toàn vẹn dữ liệu, hành vi
  provider, job hoặc service contract.
- Bằng chứng E2E bao phủ luồng trình duyệt người dùng nhìn thấy.
- Bằng chứng platform chỉ bao phủ shell, deployment, mobile, desktop hoặc runtime mà
  các lớp thấp hơn không chứng minh được.
- Một story có thể được implement mà không cần mọi cột proof nếu story packet
  giải thích lý do.
