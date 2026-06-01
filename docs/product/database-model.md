# Database Model

## Mục Tiêu

Thiết kế MySQL schema phục vụ web app học tiếng Anh. Schema này là target
contract, chưa phải migration thực thi.

## Nguyên Tắc

- MySQL là system of record cho dữ liệu học tập.
- Clerk là source of truth cho identity, nhưng ứng dụng vẫn có bảng `users` nội
  bộ để scope dữ liệu.
- Mọi bảng dữ liệu học tập phải có `user_id`.
- Không lưu secret provider trong database.
- Nội dung học cá nhân mặc định là private.
- Raw AI provider response chỉ lưu nếu story sau có decision riêng.

## Entity Relationship Draft

```text
users
  1--N lessons
  1--N vocabulary_items
  1--N review_cards

lessons
  1--N lesson_sentences
  1--N mistakes
  1--N vocabulary_items

vocabulary_items
  1--N review_cards

mistakes
  0--N review_cards
```

## Bảng `users`

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | Internal user id |
| `clerk_user_id` | `varchar(191)` | Unique, map với Clerk subject |
| `email` | `varchar(255)` | Optional cache từ Clerk |
| `display_name` | `varchar(255)` | Optional |
| `created_at` | `datetime(3)` | |
| `updated_at` | `datetime(3)` | |

Index:

- Unique `clerk_user_id`.
- Index `email` nếu cần search/support.

## Bảng `lessons`

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | Lesson id |
| `user_id` | FK `users.id` | Required khi lưu |
| `source_vi` | `text` | Đoạn tiếng Việt nguồn |
| `learner_attempt_en` | `text` nullable | Bản thử tiếng Anh nếu có |
| `rewrite_en` | `text` | Bản viết lại tiếng Anh |
| `context` | `varchar(64)` | daily, work_email, academic, IELTS, travel, storytelling |
| `difficulty` | `varchar(32)` | simple, natural, advanced |
| `explanation_summary` | `text` nullable | Tóm tắt giải thích |
| `scores_json` | `json` nullable | Grammar/vocabulary/clarity/naturalness/structure |
| `created_at` | `datetime(3)` | |
| `updated_at` | `datetime(3)` | |
| `deleted_at` | `datetime(3)` nullable | Soft delete |

Index:

- `(user_id, created_at)`.
- `(user_id, deleted_at)`.

## Bảng `lesson_sentences`

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | |
| `lesson_id` | FK `lessons.id` | |
| `position` | `int` | Thứ tự câu |
| `source_vi` | `text` nullable | Câu/ý tiếng Việt |
| `rewrite_en` | `text` | Câu tiếng Anh |
| `explanation` | `text` nullable | Giải thích câu |

Index:

- Unique `(lesson_id, position)`.

## Bảng `mistakes`

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | |
| `lesson_id` | FK `lessons.id` | |
| `user_id` | FK `users.id` | Denormalized để query progress nhanh |
| `category` | `varchar(64)` | grammar, vocabulary, word_order, tone, clarity, structure |
| `original_text` | `text` nullable | Phần lỗi |
| `corrected_text` | `text` nullable | Bản sửa |
| `explanation` | `text` | |
| `created_at` | `datetime(3)` | |

Index:

- `(user_id, category, created_at)`.
- `(lesson_id)`.

## Bảng `vocabulary_items`

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | |
| `user_id` | FK `users.id` | |
| `lesson_id` | FK `lessons.id` nullable | |
| `phrase_en` | `varchar(512)` | Từ/cụm tiếng Anh |
| `meaning_vi` | `text` | Nghĩa tiếng Việt |
| `example_en` | `text` nullable | Câu ví dụ |
| `difficulty_label` | `varchar(32)` nullable | CEFR hoặc nhãn đơn giản |
| `created_at` | `datetime(3)` | |
| `archived_at` | `datetime(3)` nullable | |

Index:

- `(user_id, created_at)`.
- `(user_id, phrase_en)`.

## Bảng `review_cards`

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | |
| `user_id` | FK `users.id` | |
| `vocabulary_item_id` | FK nullable | |
| `mistake_id` | FK nullable | |
| `card_type` | `varchar(64)` | meaning_recall, fill_blank, rewrite, error_correction |
| `prompt` | `text` | |
| `answer` | `text` | |
| `due_at` | `datetime(3)` nullable | |
| `review_count` | `int` default 0 | |
| `correct_count` | `int` default 0 | |
| `last_reviewed_at` | `datetime(3)` nullable | |
| `created_at` | `datetime(3)` | |

Index:

- `(user_id, due_at)`.
- `(user_id, card_type)`.

## Bảng `ai_requests`

Tùy chọn cho observability và debugging, không dùng để lưu full private text mặc
định.

| Cột | Kiểu đề xuất | Ghi chú |
| --- | --- | --- |
| `id` | `char(26)` hoặc `varchar(36)` | |
| `user_id` | FK nullable | Null cho stateless anonymous rewrite |
| `action` | `varchar(64)` | rewrite, correction, exercise |
| `provider` | `varchar(64)` | |
| `status` | `varchar(32)` | success, timeout, provider_error, parse_error |
| `duration_ms` | `int` | |
| `error_code` | `varchar(128)` nullable | |
| `created_at` | `datetime(3)` | |

Không lưu prompt hoặc output raw ở bảng này nếu chưa có privacy decision riêng.

## Retention Và Privacy

- Cần hỗ trợ soft delete cho `lessons`.
- Khi xóa lesson, các bản ghi phụ thuộc nên bị xóa hoặc ẩn theo cùng chính sách.
- Không hiển thị dữ liệu nếu `user_id` không khớp user hiện tại.
- Export/delete account là story riêng nếu đi vào production account support.

## Migration Rule

- Mọi migration phải đi qua story riêng khi đã có app code.
- Migration ảnh hưởng dữ liệu production là high-risk.
- Trước production, cần seed deterministic cho E2E và integration tests.
