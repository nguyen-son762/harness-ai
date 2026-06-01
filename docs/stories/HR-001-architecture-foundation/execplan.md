# Exec Plan

## Goal

Thiết kế và scaffold nền tảng architecture cho web app học tiếng Anh dùng
NestJS, MySQL, Next.js, shadcn/ui và Clerk.

## Scope

In scope:

- Monorepo/app structure.
- NestJS backend foundation.
- Next.js frontend foundation.
- MySQL/Prisma schema foundation.
- Clerk auth boundary.
- shadcn/ui design system foundation.
- Shared contract package direction.
- Validation plan cho scaffold.

Out of scope:

- Implement rewrite AI behavior.
- Chọn AI provider.
- Production deployment.
- Speech/pronunciation.
- Full account deletion/export workflow.

## Risk Classification

Risk flags:

- Auth.
- Authorization.
- Data model.
- External systems.
- Public contracts.
- Cross-platform.
- Multi-domain.
- Weak proof because app code does not exist yet.

Hard gates:

- Auth.
- Authorization.
- External provider behavior.

## Work Phases

1. Confirm stack and package manager.
2. Scaffold monorepo shape.
3. Scaffold Next.js app and design system foundation.
4. Scaffold NestJS API and health endpoint.
5. Add MySQL/Prisma baseline without domain migrations beyond user mapping.
6. Add Clerk auth boundary for frontend and backend.
7. Add shared contract package.
8. Run smoke validation.
9. Update Harness story status and evidence.

## Stop Conditions

Pause for human confirmation if:

- Clerk auth flow requires a different deployment topology.
- MySQL provider or ORM choice changes.
- Any production data migration is introduced.
- Validation requirements need to be weakened.
- AI provider selection is pulled into this story.
