# CLAUDE.md — Project Brain

> This file is the first thing Claude reads every session. Keep it accurate.

---

## What We're Building

A web application with two core modules:

1. **Knowledge Base** — A structured library of golden standards for cloud platform deployment. Architects and consultants reference this during client engagements.

2. **Client Workspaces** — Per-client areas where users track the client's cloud platform journey against the golden standards. Goal-driven, progress-trackable.

**Core value**: Make cloud assessment a repeatable, structured process — not an ad-hoc exercise.

---

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Framework | Next.js 14 (TypeScript) | App Router, full-stack in one repo |
| Database | PostgreSQL + Prisma ORM | Docker locally, managed Postgres on Azure later |
| Auth | Auth.js (NextAuth v5) | Credentials provider now → Azure AD Entra SSO later |
| UI | shadcn/ui + Tailwind CSS | Component library, copy-paste model |
| API | Next.js API Routes (REST) | Built into Next.js, no separate service |
| Local DB | Docker (Postgres container) | `docker run` — see ARCHITECTURE.md |
| Hosting (later) | Azure Container Apps | Scales to 50+ users |

---

## Domain Model (Conceptual)

```
GoldenStandard
  └── Category (e.g., Identity, Networking, Security)
       └── Control (e.g., "MFA must be enforced")
            └── Guidance + Evidence Requirements

Client
  └── Workspace
       └── Assessment
            └── ControlEvaluation (maps to GoldenStandard control)
                 ├── Status: Not Started / In Progress / Met / Gap / Exception
                 ├── Evidence: [links, notes]
                 ├── Notes
                 └── Owner
```

---

## Key Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Framework | Next.js 14 | Full-stack, local-first, Azure-deployable |
| ORM | Prisma | Type-safe, migration support, relational model fits |
| Auth | Auth.js | Credentials → Azure AD migration path built-in |
| UI | shadcn/ui | No version lock-in, accessible, Claude generates it well |

---

## Active Constraints

- Start local, no cloud infra needed yet
- Auth: email/password first, Azure AD Entra SSO later (same lib, no rewrite)
- Scale target: handful now → 50+ architects later
- [ ] Fill in: compliance requirements (GDPR? ISO27001?)

---

## Current Status

See `.goals/CURRENT-GOAL.md` for what we're working on right now.

---

## Coding Conventions

- **Language**: TypeScript everywhere, no `any` types
- **Naming**: camelCase for variables/functions, PascalCase for components/types
- **API routes**: `src/app/api/[resource]/route.ts` pattern
- **DB queries**: Always go through Prisma — no raw SQL unless unavoidable
- **Components**: shadcn/ui primitives first, custom components in `src/components/`
- **State**: Server components by default; client components only when interactivity needed
- **Error handling**: Return `{ error: string }` from API routes on failure, never throw unhandled

---

## What Claude Should NOT Do

- Don't generate entire files without asking for approval on structure first
- Don't change the data model without flagging it
- Don't skip writing tests for core business logic
- Don't make tech stack decisions without discussing trade-offs

---

## How To Resume a Session

1. Read this file (`CLAUDE.md`)
2. Read `.goals/CURRENT-GOAL.md`
3. Read the latest file in `sessions/` (most recent date)
4. Ask: "Ready to continue?" and state what you understand the next step to be
