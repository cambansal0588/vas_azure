# Completed Goals

---

### Goal: Project Scaffold + Auth
**Completed**: 2026-03-30
**Key outcomes**:
- Next.js 16, Prisma 7 (SQLite), Auth.js v5, shadcn/ui + Tailwind v4 stack set up
- Login page at `/login`, auth guard on `/dashboard/*`
- Seed: `admin@example.com / password123`
- DB at `webapp/prisma/dev.db`
- Prisma 7 requires `PrismaBetterSqlite3` adapter — `new PrismaClient()` without adapter fails

---

### Goal: Knowledge Base Module
**Completed**: 2026-03-30
**Key outcomes**:
- 32 golden standards seeded from markdown files across 6 categories
- `/dashboard/knowledge-base` — browse by category with severity badges
- `/dashboard/knowledge-base/[code]` — full detail: description, guidance, evidence items

---

### Goal: Client Workspace Module
**Completed**: 2026-03-30
**Key outcomes**:
- Full assessment lifecycle: Create Client → Create Assessment → Questionnaire → Report
- Assessment types: Full (32 controls) or Targeted (select categories)
- Weighted scoring: Critical=4, High=3, Medium=2, Low=1; Partial=50%; NA excluded
- Verdicts: Met / Partial / NotMet / NA
- Report: overall score, category breakdown, gap list, evidence status, Mark Complete
- Key files: `src/lib/scoring.ts`, `assessments/actions.ts`, `EvaluationCard.tsx`, `report/page.tsx`

---

### Goal: Agentic Features (Agent 1 + Agent 2)
**Completed**: 2026-03-30
**Key outcomes**:
- Agent 1: AI tailors questionnaire ordering, adds client-specific context blurbs, flags likely N/As
- Agent 2: Upload PDF/DOCX/images/text → AI extracts evidence → diff review → Accept/Reject
- Auth: `ANTHROPIC_API_KEY` as Windows user env var (OAuth token from Claude Code does NOT work)
- New routes: 5 API routes + `/autofill` diff review page
- New DB models: `AgentJob`, `AgentSuggestion`
- Build: 19 routes, clean
