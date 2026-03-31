# Goal Backlog

Goals waiting to be worked on. Move to `CURRENT-GOAL.md` when ready to start.

---

## Phase 1: Foundation

- [ ] **Project setup** — scaffold, routing, DB connection, auth skeleton
- [ ] **Data model** — finalize schema for Standards, Clients, Assessments

## Phase 2: Knowledge Base Module

- [ ] **Standards ingestion** — load golden standards into DB (import from markdown or manual entry)
- [ ] **Standards browser UI** — list, filter, search standards by category
- [ ] **Standard detail view** — full control detail, guidance, evidence requirements

## Phase 3: Client Workspace Module

- [ ] **Client CRUD** — create/edit/view clients
- [ ] **Assessment creation** — create an assessment for a client (snapshots the active standards)
- [ ] **Control evaluation UI** — mark each control: Not Started / Met / Gap / Exception
- [ ] **Evidence attachment** — add notes and links to each control evaluation
- [ ] **Journey timeline** — see a client's progress over time across assessments

## Phase 4: Reporting

- [ ] **Assessment summary** — % met, gap count, exceptions
- [ ] **Gap report** — exportable list of gaps with recommendations
- [ ] **Client comparison** — compare multiple clients against the standard

## Phase 5: Polish

- [ ] **User roles** — viewer vs editor vs admin
- [ ] **Notifications** — remind owners of outstanding gaps
- [ ] **Audit log** — who changed what and when

---

## Ideas Parking Lot

> Not committed to these yet, but worth tracking

- AI-assisted gap analysis (Claude API integration)
- Shareable assessment links for clients to self-assess
- Integration with Azure Policy / Advisor data
