# Tiếp Nhận Đặc Tả: Web App Học Tiếng Anh

Ngày: 2026-06-01

## Nguồn

- Yêu cầu từ người dùng: Xây dựng một web app để học tiếng Anh. Từ một đoạn văn
  tiếng Việt, app cần giúp viết lại bằng tiếng Anh và bổ sung các chức năng học
  tập khác.
- File đính kèm: không có.
- Tham chiếu bên ngoài: không có.

## Tóm Tắt Dự Án

Xây dựng một sản phẩm học tiếng Anh trên trình duyệt dành cho người học Việt Nam
muốn diễn đạt suy nghĩ tiếng Việt của mình bằng tiếng Anh tự nhiên. Vòng lặp cốt
lõi là:

1. Người học viết hoặc dán một đoạn văn tiếng Việt.
2. Ứng dụng viết lại đoạn đó bằng tiếng Anh theo cấp độ và ngữ cảnh đã chọn.
3. Ứng dụng giải thích bản viết lại, ngữ pháp, từ vựng và cách diễn đạt tự
   nhiên.
4. Người học luyện viết lại, nhận sửa lỗi và lưu tài liệu ôn tập.

Sản phẩm không phải là từ điển tổng quát hay công cụ dịch thụ động. Mục tiêu là
biến mỗi lần viết lại thành một bài học viết chủ động.

## Tài Liệu Sản Phẩm Cần Có

| File | Mục đích | Phần nguồn |
| --- | --- | --- |
| `docs/product/overview.md` | Tầm nhìn sản phẩm, nhóm người dùng, phạm vi, MVP và ngoài phạm vi | Prompt người dùng và thảo luận lập kế hoạch |
| `docs/product/learning-workflows.md` | Luồng học chính và trạng thái học | Luồng viết lại, luyện tập, ôn tập |
| `docs/product/ai-feedback.md` | Đầu ra AI kỳ vọng, chấm điểm, giải thích và quy tắc an toàn | Hành vi viết lại và sửa lỗi |
| `docs/product/progress-data.md` | Bản ghi học tập, flashcard, lịch sử và khái niệm phân tích tiến bộ | Các chức năng học tập bổ sung |

## Epic Dự Kiến

| Epic | Mô tả | Trạng thái |
| --- | --- | --- |
| E01 Rewrite Studio | Viết lại tiếng Việt sang tiếng Anh theo cấp độ, sắc thái và giải thích từng câu | chưa tách story |
| E02 Luyện Viết | Người học viết tiếng Anh trước, nhận sửa lỗi và so sánh bản chỉnh sửa | chưa tách story |
| E03 Ôn Từ Vựng | Trích xuất từ vựng, cụm từ, flashcard và lịch ôn tập từ mỗi bài học | chưa tách story |
| E04 Theo Dõi Tiến Bộ | Theo dõi bài nộp, lỗi lặp lại, mức nhớ từ vựng và điểm viết | chưa tách story |
| E05 Hỗ Trợ Nói | Luyện phát âm tùy chọn từ các câu tiếng Anh đã sinh | hoãn |

## Câu Hỏi Kiến Trúc

- Stack runtime: đã chọn Next.js cho frontend và NestJS cho backend.
- Bề mặt sản phẩm: web app trên trình duyệt trước; PWA là tùy chọn sau.
- Lưu trữ: đã chọn MySQL, ORM đề xuất là Prisma.
- UI system: shadcn/ui với design system riêng trong `packages/ui`.
- Authentication: đã chọn Clerk.
- Provider bên ngoài: provider AI để viết lại, phản hồi, chấm điểm và sinh bài
  tập chưa chọn; provider giọng nói chỉ cần nếu phát âm vào phạm vi.
- Mục tiêu triển khai: chưa chọn. Ứng viên: Vercel cho web, một Node hosting
  platform cho API và managed MySQL.
- Mô hình bảo mật: rewrite stateless có thể không cần đăng nhập trong prototype,
  nhưng mọi hành vi lưu dữ liệu học cá nhân phải yêu cầu Clerk auth.
- Decision liên quan: `docs/decisions/0006-english-learning-application-stack.md`.

## Dạng Validation

| Lớp | Bằng chứng kỳ vọng |
| --- | --- |
| Unit | Prompt builder, chuẩn hóa điểm, nhãn CEFR, lịch flashcard và rule parser |
| Integration | Contract API cho viết lại/sửa lỗi, parse phản hồi AI, lưu trữ và xử lý rate/error |
| E2E | Luồng trình duyệt: gửi đoạn tiếng Việt, xem bản viết lại, luyện viết tiếng Anh, lưu bài học, ôn flashcard |
| Platform | Smoke test triển khai, cấu hình môi trường và kiểm tra khóa provider |
| Release | Ví dụ seed, nội dung privacy, giới hạn sử dụng và quan sát lỗi AI |

## Quyết Định Còn Mở

- MVP có cần tài khoản người dùng không, hay có thể bắt đầu bằng lịch sử
  local/session.
- Chọn stack đầu tiên trước khi scaffold code ứng dụng.
- Chọn provider AI đầu tiên và quyết định có lưu nguyên văn output hay không.
- Đoạn tiếng Việt nguồn và bản nháp của người học có được xem là nội dung nhạy
  cảm cần kiểm soát retention trong MVP hay không.
- Phát âm thuộc MVP hay phase sau.

## Story Có Thể Chạy Theo Thứ Tự

| Thứ tự | Story | Mục tiêu |
| --- | --- | --- |
| 1 | `US-001` | Tạo Xưởng viết lại nền tảng với input tiếng Việt, chọn ngữ cảnh/độ khó và bản tiếng Anh |
| 2 | `US-002` | Thêm giải thích bản viết lại |
| 3 | `US-003` | Thêm chế độ người học viết tiếng Anh trước |
| 4 | `US-004` | Trích xuất từ vựng và cụm từ hữu ích |
| 5 | `US-005` | Lưu lịch sử bài học |
| 6 | `US-006` | Tạo thẻ ôn tập từ vựng và lỗi sai |
| 7 | `US-007` | Hiển thị dashboard tiến bộ |
| 8 | `US-008` | Đề xuất bài tập cá nhân hóa cơ bản |

Story luyện nói/phát âm chưa được tạo làm story triển khai vì cần microphone,
provider giọng nói và review privacy riêng. Khi được chọn, nó nên đi theo lane
high-risk.

## Thay Đổi Harness

Đặc tả này tạo product contract đầu tiên cho repo. Các công việc tiếp theo nên
tạo story packet từ các epic dự kiến, thay vì mở rộng file intake này thành một
master specification dài hạn.
