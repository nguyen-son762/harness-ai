# Overview

## Current Behavior

The repository currently contains Harness docs, product specs, and story
packets. There is no application implementation, no selected runtime scaffold,
no database schema, and no auth integration.

## Target Behavior

The repo has a safe architecture foundation for implementing `US-001` onward:

- Next.js web app exists.
- NestJS API exists.
- MySQL/Prisma baseline exists.
- Clerk auth boundary is defined and minimally wired.
- shadcn/ui design system foundation exists.
- Validation commands exist for scaffold smoke checks.

## Affected Users

- Learner: indirectly affected because future learning data becomes tied to
  authenticated ownership.
- Developer/agent: directly affected by app structure and implementation rules.

## Affected Product Docs

- `docs/product/technical-architecture.md`
- `docs/product/database-model.md`
- `docs/product/frontend-design-system.md`
- `docs/product/spec-intake-2026-06-01-english-learning.md`
- `docs/decisions/0006-english-learning-application-stack.md`

## Non-Goals

- Do not implement AI rewrite behavior.
- Do not build lesson persistence beyond foundation.
- Do not build dashboard/review/history features.
- Do not implement pronunciation.
