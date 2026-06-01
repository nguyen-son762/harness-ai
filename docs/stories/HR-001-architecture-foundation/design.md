# Design

## Domain Model

Initial domain names:

- `User`: internal application user mapped to Clerk identity.
- `Lesson`: saved learning session.
- `Mistake`: correction or repeated writing issue.
- `VocabularyItem`: saved phrase or word.
- `ReviewCard`: prompt for later review.
- `ProgressSummary`: computed metrics from stored learning data.

Rules:

- Persisted learning data must be scoped to internal `userId`.
- Backend never trusts user id supplied by client body.
- Anonymous rewrite can exist only as stateless prototype behavior.
- Any saved lesson, vocabulary item, review card, or progress view requires
  authenticated ownership.

## Application Flow

Target flow after scaffold:

1. User opens Next.js app.
2. Clerk manages auth UI/session.
3. Web calls NestJS API.
4. NestJS guard verifies Clerk identity.
5. NestJS maps Clerk subject to internal user.
6. Use case runs.
7. Prisma reads/writes MySQL.
8. API returns JSON response to web.

## Interface Contract

Initial API boundaries:

- `GET /health`: unauthenticated backend smoke check.
- `GET /v1/me`: authenticated identity mapping smoke check.
- Future `POST /v1/rewrite`: stateless or authenticated rewrite.
- Future learning routes require auth when they persist data.

Error shape should be consistent:

```json
{
  "error": {
    "code": "AUTH_REQUIRED",
    "message": "Authentication is required.",
    "requestId": "req_..."
  }
}
```

## Data Model

First scaffold can create only:

- `users` table for internal user mapping.

The target schema for later stories is in
`docs/product/database-model.md`. Do not create all domain tables until the
selected story needs them.

## UI / Platform Impact

Frontend foundation:

- Next.js App Router.
- Clerk auth pages or components.
- shadcn/ui initialized.
- Global CSS variables from `docs/product/frontend-design-system.md`.
- `packages/ui` wrapper entrypoint.

Backend foundation:

- NestJS app with config validation.
- Request logging.
- Clerk auth guard.
- Prisma database module.

## Observability

Backend request logs should include:

- `timestamp`
- `level`
- `request_id`
- `user_id` when authenticated
- `action`
- `duration_ms`
- `status_code`
- `message`

Do not log private learner text by default.

## Alternatives Considered

1. Single Next.js full-stack app. Rejected in decision `0006`.
2. Create every database table during scaffold. Rejected because Harness stories
   should introduce data model as behavior needs it.
3. Use shadcn components directly in feature code. Rejected because wrapper
   components protect design consistency.
