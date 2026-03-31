# Cloud Platform Assessment App

A webapp for managing cloud platform assessments against golden standards.

## Two Core Modules

1. **Knowledge Base** — Library of golden standards for cloud platform deployment
2. **Client Workspaces** — Per-client journey tracking and assessment management

---

## Folder Structure

```
cloud-platform-app/
│
├── CLAUDE.md                        ← START HERE every session (Claude's brain)
│
├── .goals/
│   ├── CURRENT-GOAL.md              ← What we're building RIGHT NOW
│   ├── BACKLOG.md                   ← Future goals in order
│   └── COMPLETED.md                 ← Done goals (with outcomes)
│
├── docs/
│   ├── DATA-MODEL.md                ← Entity definitions & relationships
│   ├── ARCHITECTURE.md              ← Tech decisions & system design
│   └── (USER-FLOWS.md when ready)   ← How users navigate the app
│
├── knowledge-base/
│   ├── standards/                   ← Golden standards source content (markdown)
│   └── templates/                   ← Templates for new standards
│
├── clients/
│   └── templates/                   ← Client workspace reference templates
│
├── sessions/
│   └── SESSION-TEMPLATE.md          ← Log what happened each session
│
├── prompts/
│   ├── START-SESSION.md             ← Use this at the start of every Claude session
│   └── FEATURE-REQUEST.md           ← Use this to request a new feature
│
├── src/                             ← Application code (scaffolded when stack decided)
│   ├── app/                         ← Pages / routes
│   ├── components/                  ← UI components
│   ├── lib/                         ← Business logic, utilities
│   └── db/                          ← Database schema, migrations, queries
│
├── tests/                           ← Tests
├── scripts/                         ← Import scripts, utilities
└── .env.example                     ← Environment variables template
```

---

## How to Work on This Project

### Starting a session
1. Open `CLAUDE.md` and `CURRENT-GOAL.md`
2. Open the latest file in `sessions/`
3. Use the template in `prompts/START-SESSION.md` to brief Claude

### During a session
- Build toward the current goal's Definition of Done
- Update `CURRENT-GOAL.md` with notes as you go

### Ending a session
- Fill in a new file in `sessions/` using `SESSION-TEMPLATE.md`
- Update `CURRENT-GOAL.md` with where you left off
- If goal complete: move it to `.goals/COMPLETED.md`, set next from `BACKLOG.md`

---

## Project Status

See `.goals/CURRENT-GOAL.md`
