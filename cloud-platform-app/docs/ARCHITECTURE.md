# Architecture

> Last updated: 2026-03-30. Keep this updated as architectural decisions are made.

---

## System Overview

```
[Browser]
    │
    ▼
[Next.js 16 App Router]
    ├── Server Components (data fetching, rendering)
    ├── Client Components (interactivity, forms)
    ├── Server Actions (mutations — no separate API layer)
    └── Auth.js v5 (session middleware on /dashboard/*)
            │
            ▼
    [Prisma 7 + SQLite (dev) / PostgreSQL (prod)]
            │
    [better-sqlite3 driver adapter]
```

---

## Module Breakdown

### Knowledge Base Module
**Status: Complete**

Stores and serves the 32 golden standards across 6 categories.

Routes:
- `/dashboard/knowledge-base` — Browse all standards, grouped by category, with severity badges
- `/dashboard/knowledge-base/[code]` — Full detail view: description, guidance, evidence requirements

Data: `Standard` model. Seeded from markdown files in `knowledge-base/standards/` via `prisma/seed-standards.ts`.

### Client Workspace Module
**Status: Complete**

Per-client assessment lifecycle: Create Client → Create Assessment → Fill Questionnaire → View Report.

Routes:
```
/dashboard/clients                                         Client list
/dashboard/clients/new                                     Create client form
/dashboard/clients/[id]                                    Client workspace (assessment list)
/dashboard/clients/[id]/assessments/new                    2-step assessment wizard
/dashboard/clients/[id]/assessments/[assessmentId]         Questionnaire (per-category)
/dashboard/clients/[id]/assessments/[assessmentId]/report  Summary report
```

**Assessment wizard (2 steps):**
1. Details — name, description, end date
2. Scope — Full (all 32 controls) or Targeted (select categories). Hidden inputs carry state to form submit.

On submit, `createAssessmentAction`:
1. Creates `Assessment` record
2. Queries `Standard` table filtered by selected categories
3. Bulk-creates one `ControlEvaluation` per standard (status = `NotStarted`)
4. Redirects to questionnaire

**Questionnaire page:**
- Server component renders structure and passes evaluation data to client `EvaluationCard` components
- Each `EvaluationCard` manages its own local state (verdict, response, evidence links)
- Verdict buttons call `updateEvaluationAction` directly via `useTransition` (optimistic feel)
- Response + evidence saved via "Save response" button
- Progress bar shows answered / total controls

**Report page:**
- Server component — no client interactivity except "Mark Complete" form
- Sections: headline score, category breakdown table, gap list (NotMet + Partial), evidence status
- "Mark Assessment Complete" button calls `completeAssessmentAction` → redirects back to report with Completed status

### Scoring Model
Pure functions in `webapp/src/lib/scoring.ts`. Weighted by severity (Critical=4, High=3, Medium=2, Low=1). Partial = 50% of weight. NA excluded from denominator. See `DATA-MODEL.md` for full formula.

---

## Decision Log

| # | Decision | Choice | Alternatives Considered | Reason |
|---|----------|--------|------------------------|--------|
| 1 | Framework | Next.js 16 (TypeScript) | Remix, SvelteKit | Full-stack in one repo, runs locally, deploys to Azure |
| 2 | Database | SQLite (dev) → PostgreSQL (prod) | Supabase, Azure SQL | SQLite for zero-config local dev; same Prisma schema, swap driver for prod |
| 3 | ORM | Prisma 7 | Drizzle, raw SQL | Type-safe queries, migration support, relational model fits |
| 4 | Auth | Auth.js v5 (NextAuth beta) | Supabase Auth, custom JWT | Credentials now → Azure AD/Entra SSO later, same library |
| 5 | UI | shadcn/ui + Tailwind v4 | MUI, Chakra | Unstyled, accessible, copy-paste, no version lock-in |
| 6 | Mutations | Next.js Server Actions | REST API routes, tRPC | Co-located with pages, no extra API layer, native form integration |
| 7 | Inline saves | `useTransition` + direct server action call | `useActionState`, React Query | Simpler for per-card updates; no form submission needed |
| 8 | Scoring | Weighted severity scoring | Equal-weight, CVSS-style | Severity already modelled on Standard; weights give meaningful differentiation |
| 9 | Hosting (later) | Azure Container Apps | Vercel, Azure App Service | Scales to 50+ users, aligns with Azure-first positioning |

---

## Key Non-Functional Requirements

- [x] Auth: Credentials (email/password) now → Azure AD Entra SSO later
- [x] Scale: Handful of users initially → 50+ architects later
- [x] Hosting: Local (`localhost`) now → Azure Container Apps later
- [x] Local DB: SQLite (no Docker required for dev)
- [ ] Define: data residency requirements (Azure region?)
- [ ] Define: compliance requirements (ISO27001? GDPR?)

---

## Local Development Setup

```bash
# Prerequisites
node >= 18

# Install dependencies
cd cloud-platform-app/webapp
npm install

# Generate Prisma client
npx prisma generate

# Apply schema to SQLite
node scripts/apply-schema.js   # or: npx prisma db push

# Seed admin user
npx tsx prisma/seed.ts

# Seed standards (32 golden standards)
npx tsx prisma/seed-standards.ts

# Start dev server
npm run dev
# → http://localhost:3000
# → Login with the seed credentials (see webapp/prisma/seed.ts)
```

---

## File Structure (Key Files)

```
cloud-platform-app/
  webapp/
    prisma/
      schema.prisma          — Data model
      dev.db                 — SQLite database (local)
      seed.ts                — Admin user seed
      seed-standards.ts      — Standards seed from markdown files
    src/
      app/
        (auth)/login/        — Login page + server action
        dashboard/
          layout.tsx         — Auth guard + sidebar
          nav.tsx            — Client-side sidebar nav
          knowledge-base/    — Standards browser
          clients/           — Client workspace module
      lib/
        db.ts                — Prisma singleton (BetterSqlite3 adapter)
        auth.ts              — NextAuth v5 config
        scoring.ts           — Weighted scoring utility
      generated/prisma/      — Prisma client (auto-generated, do not edit)
  knowledge-base/
    standards/               — Markdown source files for the 32 standards
  docs/
    ARCHITECTURE.md          — This file
    DATA-MODEL.md            — Entity reference + scoring formula
```
