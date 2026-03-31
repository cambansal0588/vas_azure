# Current Goal

**Last Updated**: 2026-03-30
**Session**: 003

---

## Active Goal

**Goal**: Agentic features — COMPLETE. Pending: end-to-end testing with real API key.

---

## Definition of Done — Agentic Features ✅

- [x] Schema: `AgentJob`, `AgentSuggestion` models + AI fields on `Assessment`/`ControlEvaluation`
- [x] `src/lib/anthropic.ts` — Anthropic singleton (API key required)
- [x] `src/lib/file-parsers.ts` — PDF, DOCX, PNG/JPG/WEBP, TXT, MD
- [x] Agent 1: `agent-questionnaire.ts` + `/api/agents/questionnaire`
- [x] Agent 2: `agent-documents.ts` + upload/run/status/cancel API Routes
- [x] Assessment wizard updated to 3 steps with AI context + architecture description
- [x] Questionnaire page: AI ordering, context blurbs, N/A suggestions, AutofillPanel
- [x] Autofill diff review page with per-card and bulk Accept/Reject
- [x] Build passes clean — 19 routes

## Pending

- [ ] End-to-end test with real API key (set `ANTHROPIC_API_KEY` as Windows user env var)
- [ ] Agent 1: verify tailored questionnaire quality on a real client
- [ ] Agent 2: test with a real architecture document (PDF or DOCX)

---

## What's Working End-to-End

1. Login → `admin@example.com / password123`
2. Knowledge Base → 32 standards across 6 categories
3. Create client → workspace auto-created
4. New Assessment wizard → 3 steps → Step 3: AI-Tailored or Standard
5. AI-Tailored: calls Agent 1, re-orders controls, adds context blurbs, flags likely N/As
6. Questionnaire: fill verdicts + responses; AI Auto-fill panel for document upload
7. Upload documents → Agent 2 analyses → diff review → Accept/Reject suggestions
8. Report: weighted score, category breakdown, gap list, evidence status, Mark Complete

---

## Critical Setup Note

**ANTHROPIC_API_KEY must be set as a Windows environment variable** (not in `.env`):
```powershell
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-...", "User")
```
Get key at: console.anthropic.com → API Keys → Create key
Restart terminal after setting.

Claude Code's OAuth token **cannot** be used — the Anthropic API returns 401 for OAuth auth.

---

## Next Goal Options (pick one)

1. **User management** — invite team members, assign evaluations to owners
2. **Export** — PDF/Word report export
3. **Standards management** — admin UI to add/edit/version standards
4. **Azure AD SSO** — swap credentials provider for Entra ID
5. **Production deployment** — Dockerise + deploy to Azure Container Apps
6. **Agent improvements** — streaming progress, chunked document processing for large files

---

## Notes

- DB: SQLite at `webapp/prisma/dev.db` — do NOT commit
- All `npm` commands from `cloud-platform-app/webapp/`
- Uploaded files saved to `webapp/uploads/{assessmentId}/` — gitignored
- Prisma 7 requires `PrismaBetterSqlite3` adapter — see `src/lib/db.ts`
