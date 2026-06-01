# Validation

## Proof Strategy

Before `HR-001` is complete, the scaffold must prove that web, API, auth
boundary, database connection and design system foundation can run without
implementing product behavior.

## Test Plan

| Layer | Cases |
| --- | --- |
| Unit | Config validation, auth context parsing, shared contract schemas |
| Integration | NestJS health route, authenticated `/v1/me`, Prisma MySQL connection |
| E2E | Next.js page renders, Clerk auth gate works, web can call API smoke endpoint |
| Platform | Required env vars documented and startup fails clearly when missing |
| Performance | Health endpoint responds quickly in local smoke test |
| Logs/Audit | API emits structured request log without private learner text |

## Fixtures

- Clerk test user.
- Local MySQL database.
- Seed internal `users` row or deterministic Clerk-to-user sync path.
- No real AI provider fixture required for this story.

## Commands

Add exact commands after scaffold exists.

```text
npm run lint
npm run typecheck
npm run test
npm run test:e2e
```

## Acceptance Evidence

Add results after verification.
