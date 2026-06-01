# 0006 English Learning Application Stack

Date: 2026-06-01

## Status

Accepted

## Context

The English learning product now needs a concrete technical direction before
implementation stories can start. The requested stack is:

- Backend: NestJS.
- Database: MySQL.
- Frontend: Next.js with shadcn/ui.
- Authentication: Clerk.
- Frontend design system: project-owned tokens and component rules.

This decision touches auth, data model, external provider behavior, public API
shape, and multiple application surfaces. It is therefore high-risk from the
Harness intake perspective even though this change is documentation-only.

Official documentation checked for design assumptions:

- Next.js App Router documentation: `https://nextjs.org/docs/app`.
- NestJS authentication documentation:
  `https://docs.nestjs.com/security/authentication`.
- NestJS database documentation: `https://docs.nestjs.com/techniques/database`.
- Clerk Next.js SDK documentation: `https://clerk.com/docs/reference/nextjs/overview`.
- Clerk manual JWT verification documentation:
  `https://clerk.com/docs/backend-requests/manual-jwt`.
- shadcn/ui theming documentation: `https://ui.shadcn.com/docs/theming`.
- Prisma MySQL quickstart:
  `https://www.prisma.io/docs/getting-started/prisma-orm/quickstart/mysql`.
- Prisma supported databases documentation:
  `https://docs.prisma.io/docs/orm/core-concepts/supported-databases`.

Implementation must verify the exact package versions and API details again
when code is scaffolded.

## Decision

Use a TypeScript monorepo-style application shape with:

- `apps/web`: Next.js App Router frontend.
- `apps/api`: NestJS backend API.
- `packages/ui`: project design system wrappers around shadcn/ui primitives.
- `packages/contracts`: shared DTO schemas and API contract types where useful.

Use MySQL as the relational system of record. Use Prisma as the first ORM choice
for schema, migrations, typed queries, and NestJS integration unless an
implementation story records a different decision.

Use Clerk as the identity provider. The frontend owns sign-in/sign-up UX through
Clerk components or Clerk-compatible routes. The backend treats Clerk as the
source of identity and verifies authenticated requests before mapping the Clerk
subject to an internal `users` row.

Use shadcn/ui as the accessible component primitive source, but keep product
visual identity in project-owned tokens and wrapper components rather than
editing generated primitives ad hoc.

## Alternatives Considered

1. Single Next.js full-stack app with API routes only. Rejected because the
   product is expected to grow AI workflows, persistence, auth guards, and
   backend domain services that are cleaner in NestJS.
2. PostgreSQL instead of MySQL. Rejected because the requested database is
   MySQL.
3. NextAuth/Auth.js instead of Clerk. Rejected because the requested auth
   provider is Clerk.
4. Raw CSS components instead of shadcn/ui. Rejected because shadcn/ui provides
   a faster accessible primitive baseline while still allowing product-owned
   design tokens.

## Consequences

Positive:

- Backend and frontend boundaries are explicit.
- Clerk centralizes identity while the application keeps its own learning data.
- MySQL gives stable relational modeling for lessons, mistakes, vocabulary, and
  review cards.
- shadcn/ui accelerates UI delivery without forcing a generic visual style.
- Shared DTO schemas reduce API drift between Next.js and NestJS.

Tradeoffs:

- Two app surfaces require more setup than a single Next.js app.
- Clerk introduces an external auth dependency and provider-specific validation
  requirements.
- MySQL schema changes require migration discipline before user data exists.
- shadcn/ui components must be wrapped consistently or visual drift will appear
  quickly.

## Follow-Up

- Create the architecture foundation story before `US-001`.
- Verify Clerk token/session validation details during implementation.
- Choose deployment topology before production: same platform for web/api or
  separate hosting.
- Decide AI provider in a later architecture decision.
