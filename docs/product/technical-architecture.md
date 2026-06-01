# Kiến Trúc Kỹ Thuật

## Mục Tiêu

Thiết kế nền tảng web app học tiếng Anh với backend NestJS, database MySQL,
frontend Next.js, shadcn/ui và authentication Clerk.

Tài liệu này là product/architecture contract cho implementation. Nó chưa tạo
code, chưa tạo migration và chưa khóa chi tiết package version.

## Stack Đã Chọn

| Lớp | Lựa chọn |
| --- | --- |
| Frontend | Next.js App Router |
| UI primitives | shadcn/ui |
| Design system | `packages/ui` với token và wrapper component riêng |
| Backend | NestJS |
| Database | MySQL |
| ORM | Prisma, trừ khi decision sau thay đổi |
| Authentication | Clerk |
| API contract | JSON REST trước, có thể thêm OpenAPI sau |
| AI provider | Chưa chọn |

## Monorepo Shape Đề Xuất

```text
apps/
  web/
    app/
    components/
    features/
    lib/

  api/
    src/
      main.ts
      modules/
      common/
      auth/
      database/

packages/
  ui/
    components/
    tokens/
    styles/

  contracts/
    src/
      rewrite.ts
      lessons.ts
      vocabulary.ts
      review.ts
      progress.ts

  config/
    eslint/
    typescript/
```

Không tạo toàn bộ folder trước khi story cần đến. Khi scaffold, tạo slice nhỏ
nhất phục vụ story đang chạy.

## Boundary Tổng Thể

```text
Next.js web
  -> gọi NestJS API bằng JSON
  -> gửi Clerk session token khi cần auth

NestJS API
  -> xác thực token qua Clerk/JWKS hoặc SDK phù hợp
  -> map Clerk subject sang internal user
  -> xử lý use case
  -> đọc/ghi MySQL qua Prisma
  -> gọi AI provider qua infrastructure adapter

MySQL
  -> lưu dữ liệu học tập của ứng dụng
  -> không lưu secret provider
```

## Backend NestJS

### Module Đề Xuất

| Module | Trách nhiệm |
| --- | --- |
| `AuthModule` | Verify Clerk token, map identity, guard route |
| `UsersModule` | Hồ sơ user nội bộ và mapping Clerk user id |
| `RewriteModule` | Viết lại tiếng Việt sang tiếng Anh |
| `CorrectionModule` | Sửa bản tiếng Anh người học tự viết |
| `LessonsModule` | Lưu và đọc lịch sử bài học |
| `VocabularyModule` | Từ vựng/cụm từ được trích xuất và lưu |
| `ReviewModule` | Thẻ ôn tập và kết quả ôn |
| `ProgressModule` | Metrics và insight tiến bộ |
| `AiModule` | Adapter gọi AI provider, retry, timeout, parse response |
| `DatabaseModule` | Prisma client, transaction helpers |
| `ObservabilityModule` | Request log, error log, metrics cơ bản |

### Layering

- Controller chỉ parse request, gọi application service và trả response.
- Application service chứa use case.
- Domain rule thuần nằm trong service hoặc value object không phụ thuộc NestJS.
- Infrastructure adapter gọi Prisma, Clerk, AI provider.
- DTO phải validate trước khi vào application layer.

### Auth Flow

1. User đăng nhập ở Next.js qua Clerk.
2. Frontend gọi NestJS API kèm session token theo cơ chế Clerk hỗ trợ.
3. NestJS guard verify token.
4. Guard tạo request user context gồm `clerkUserId` và internal `userId` nếu đã
   sync.
5. Use case chỉ dùng internal `userId` cho dữ liệu học tập.

### API Endpoint Draft

| Method | Path | Auth | Mục đích |
| --- | --- | --- | --- |
| `POST` | `/v1/rewrite` | optional trong prototype, required khi lưu | Sinh bản viết lại |
| `POST` | `/v1/corrections` | optional trong prototype, required khi lưu | Sửa bản tiếng Anh người học |
| `POST` | `/v1/lessons` | required | Lưu bài học |
| `GET` | `/v1/lessons` | required | Danh sách lịch sử |
| `GET` | `/v1/lessons/:id` | required | Chi tiết bài học |
| `POST` | `/v1/vocabulary-items` | required | Lưu mục từ vựng |
| `GET` | `/v1/review-cards/due` | required | Danh sách thẻ cần ôn |
| `POST` | `/v1/review-cards/:id/answer` | required | Ghi kết quả ôn |
| `GET` | `/v1/progress/summary` | required | Dashboard tiến bộ |

Prototype có thể cho phép rewrite stateless chưa đăng nhập, nhưng mọi hành vi
lưu dữ liệu phải yêu cầu auth.

## Frontend Next.js

### App Router Groups

```text
app/
  (marketing)/
    page.tsx

  (learn)/
    rewrite/
      page.tsx
    history/
      page.tsx
    review/
      page.tsx
    progress/
      page.tsx

  (auth)/
    sign-in/
    sign-up/
```

### Frontend Feature Boundaries

| Feature | Pages/components |
| --- | --- |
| Rewrite Studio | Vietnamese input, selector, result panel |
| Explanation | Explanation panel, sentence mapping |
| Practice | English attempt input, comparison view |
| Vocabulary | Vocabulary item list, save action |
| History | Lesson list, lesson detail |
| Review | Review queue, review card |
| Progress | Metric cards, insight panel |

### Data Fetching Rule

- Server components can load authenticated read data when Clerk auth context is
  available.
- Client components own interactive form state and optimistic UI.
- API clients should live in `apps/web/lib/api` and use shared contract schemas
  from `packages/contracts` when available.
- Do not call MySQL directly from Next.js. All application data access goes
  through NestJS API.

## Clerk Auth Boundary

Clerk owns:

- Sign-in.
- Sign-up.
- Session management.
- Identity provider integration.

Application owns:

- Internal user row.
- Learning data authorization.
- Row ownership checks.
- Privacy and retention behavior.

Required rules:

- Never trust user id from request body.
- Every persisted learning record must be scoped to internal `userId`.
- Backend must reject access to another user's lesson, vocabulary, review card,
  or progress data.
- Webhook handling for Clerk user lifecycle should be added only when needed and
  treated as high-risk.

## Observability

Backend should emit one JSON request log per API call with:

- `timestamp`
- `level`
- `request_id`
- `user_id` when authenticated
- `action`
- `duration_ms`
- `status_code`
- `message`

AI calls should also record provider, latency, timeout/error category, and parse
status without logging full private learner text by default.

## Deployment Shape

Initial deployment can be:

- Next.js web on Vercel.
- NestJS API on a Node hosting platform.
- MySQL managed database.

Do not lock deployment until scaffold and environment constraints are known.

## Implementation Order

1. `HR-001`: architecture foundation and scaffold.
2. `US-001`: stateless rewrite studio.
3. `US-002`: explanation output.
4. `US-003`: writing practice.
5. `US-004`: vocabulary extraction.
6. `US-005`: persistence and lesson history.
7. `US-006`: review cards.
8. `US-007`: progress dashboard.
9. `US-008`: personalized practice.
