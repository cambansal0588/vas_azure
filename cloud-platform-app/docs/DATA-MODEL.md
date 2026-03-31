# Data Model

> Last updated: 2026-03-30. Update as the model evolves. Record WHY decisions were made.

---

## Core Entities

### Standard (Golden Standard)
Represents one control or requirement in the golden standards framework.

```
Standard {
  id
  code            // e.g., "ID-01", "NET-03"
  category        // e.g., "Identity & Access Management", "Networking", "Security"
  title           // short name
  description     // full requirement text
  guidance        // how to implement / achieve this standard
  evidenceItems   // JSON array of strings — what evidence proves compliance
  severity        // "Critical" | "High" | "Medium" | "Low"
  tags            // JSON array of strings — for filtering
  version         // standards version string (default "1.0")
  isActive        // soft-delete flag
  createdAt
  updatedAt
}
```

**32 standards** are pre-loaded across 6 categories:
- Identity & Access Management (5 controls)
- Networking (5 controls)
- Security (6 controls)
- Governance (6 controls)
- Operations (5 controls)
- Data & Compliance (5 controls)

### Client
An organisation being assessed.

```
Client {
  id
  name
  industry        // optional
  notes           // free-text description
  createdAt
  updatedAt
}
```

### Workspace
A client's dedicated area. One client = one workspace.

```
Workspace {
  id
  clientId
  name            // auto-set to "{client name} Workspace"
  description     // optional
  createdAt
  updatedAt
}
```

### Assessment
A point-in-time evaluation of a client against a set of standards.

```
Assessment {
  id
  workspaceId
  name               // e.g., "Q1 2026 Cloud Assessment"
  description        // optional context
  type               // "Full" | "Targeted"
  selectedCategories // JSON array of category names; null means all (Full)
  endDate            // target completion date; optional
  standardsVersion   // snapshot of which standards version was used (default "1.0")
  status             // "Draft" | "Active" | "Completed"
  createdAt
  completedAt        // set when status → Completed
  updatedAt
}
```

**Assessment types:**
- **Full** — all 32 controls across all 6 categories are included
- **Targeted** — architect selects specific categories; only those controls are included

When an assessment is created, one `ControlEvaluation` record per matching `Standard` is bulk-created automatically (status = `NotStarted`).

### ControlEvaluation
The result of evaluating one Standard within one Assessment. Created automatically by `createAssessmentAction`.

```
ControlEvaluation {
  id
  assessmentId
  standardId
  ownerId         // optional — which user is responsible
  status          // "NotStarted" | "Met" | "Partial" | "NotMet" | "NA"
  response        // user's written description of their implementation
  evidenceLinks   // JSON array of URLs proving compliance
  dueDate         // optional — per-control deadline
  updatedAt
}
```

**Verdict values:**

| Status | Meaning | Score |
|--------|---------|-------|
| `NotStarted` | Not yet reviewed | Excluded from score |
| `Met` | Control is fully satisfied | 100% of weight |
| `Partial` | Control is partially satisfied | 50% of weight |
| `NotMet` | Control is not satisfied | 0% of weight |
| `NA` | Not applicable to this client | Excluded from denominator |

---

## Relationships

```
Client (1) ──── (1) Workspace
Workspace (1) ── (many) Assessment
Assessment (1) ─ (many) ControlEvaluation
ControlEvaluation (many) ─ (1) Standard
User (1) ──────── (many) ControlEvaluation [optional owner]
```

---

## Scoring Model

Weighted scoring based on severity. Formula applied per-category and overall.

**Weights:**

| Severity | Points |
|----------|--------|
| Critical | 4 |
| High | 3 |
| Medium | 2 |
| Low | 1 |

**Formula:**

```
applicable = evaluations where status != "NA"
maxPoints  = sum(weight[severity]) for applicable
earned     = sum(
               weight if Met,
               weight * 0.5 if Partial,
               0 if NotMet
             ) for applicable
score%     = round((earned / maxPoints) * 100)
```

**Score bands:**
- ≥ 80% — Green (strong posture)
- 60–79% — Amber (needs attention)
- < 60% — Red (significant gaps)

Scoring logic lives in `webapp/src/lib/scoring.ts` and is reused by both the questionnaire progress bar and the report page.

---

## Open Questions

- [ ] Should a client be able to have multiple workspaces (e.g., one per region)?
- [ ] How do we handle standards versioning — re-assess against new version or fork?
- [ ] Do we need user/team concept for multi-user access to a workspace?
- [ ] File upload for evidence, or links only?
