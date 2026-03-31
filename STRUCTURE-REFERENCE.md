# 📂 Complete Folder Structure Reference

Your complete vibe coding setup. Use this as a quick reference.

---

## Directory Tree

```
Azure Cloud Assessment/
│
├── 📖 README.md                          ← Overview of the structure (read first!)
├── 📖 QUICKSTART.md                      ← Get started in 5 minutes
├── 📖 BEST-PRACTICES.md                  ← Examples & patterns
├── 📖 STRUCTURE-REFERENCE.md             ← This file
│
├── 🧠 CLAUDE-CONTEXT.md                  ← Your project's "brain"
│                                           Update this frequently
│
├── 📁 src/                               ← Your actual code
│   ├── auth/
│   ├── api/
│   ├── utils/
│   └── ...your modules...
│
├── 📁 docs/                              ← Permanent documentation
│   ├── README.md                         ← Project overview
│   ├── ARCHITECTURE.md                   ← System design
│   ├── API.md                            ← API endpoints
│   ├── DATABASE.md                       ← Schema & queries
│   ├── REQUIREMENTS.md                   ← Business requirements
│   └── ...other docs...
│
├── 📁 prompts/                           ← Prompt templates
│   ├── PROMPT-TEMPLATES.md               ← 8 ready-to-use templates
│   ├── code-review.md                    ← Template: code reviews
│   ├── debugging.md                      ← Template: bug fixing
│   ├── architecture.md                   ← Template: design decisions
│   └── ...your saved prompts...
│
├── 📁 context/                           ← Saved conversations & sessions
│   ├── CONVERSATION-TEMPLATE.md          ← Session template
│   ├── session-1-setup.md                ← Your first session
│   ├── bug-authentication-fix.md         ← Debugging sessions
│   ├── architecture-decisions.md         ← Major decisions
│   └── ...session notes...
│
├── 📁 tests/                             ← Test files
│   ├── test_auth.py
│   ├── test_api.py
│   ├── conftest.py
│   └── ...test files...
│
├── 📁 examples/                          ← Reference implementations
│   ├── rest-api-pattern.md               ← Example: REST API structure
│   ├── clean-validators.md               ← Example: validator pattern
│   ├── pagination-pattern.md             ← Example: pagination
│   └── ...code examples...
│
└── 📁 scripts/                           ← Automation scripts
    ├── setup.sh                          ← Project setup
    ├── deploy.py                         ← Deployment script
    └── ...utility scripts...
```

---

## File Purposes at a Glance

### 📖 Documentation Files (Root)

| File | Purpose | Update Frequency | Who Reads It |
|------|---------|------------------|------------|
| `README.md` | Project overview & structure guide | Once + reference | You & Claude |
| `QUICKSTART.md` | Get started guide | Once | New team members |
| `BEST-PRACTICES.md` | Examples & patterns | Reference | You & Claude |
| `CLAUDE-CONTEXT.md` | Active project info | Daily | You & Claude |

### 📂 src/ - Your Code

```
Purpose: All your application code
Organization: By feature/module
Example:
  src/
  ├── auth/          → Authentication logic
  ├── api/           → API routes/endpoints
  ├── models/        → Data models
  ├── services/      → Business logic
  └── utils/         → Helper functions
```

### 📂 docs/ - Documentation

```
Purpose: Permanent project knowledge
Example files:
  ├── ARCHITECTURE.md     → System design & decisions
  ├── API.md             → API documentation
  ├── DATABASE.md        → DB schema
  ├── REQUIREMENTS.md    → What we're building
  └── DEPLOYMENT.md      → How to deploy
```

### 📂 prompts/ - Prompt Templates

```
Purpose: Reusable conversation templates with Claude
Starting templates (provided):
  ├── PROMPT-TEMPLATES.md
  │   ├── Code Review Template
  │   ├── Debugging Template
  │   ├── Architecture Template
  │   ├── Feature Request Template
  │   └── ...6 more templates...

Your saved templates:
  ├── my-code-review.md
  ├── my-performance-check.md
  └── ...patterns that worked well...
```

### 📂 context/ - Working Sessions

```
Purpose: Save conversations, bugs, and learnings
Template: CONVERSATION-TEMPLATE.md
Examples:
  ├── session-1-setup.md
  ├── session-2-auth.md
  ├── bug-database-fix.md
  ├── architecture-jwt-decision.md
  └── ...work in progress...

Naming convention:
  - session-[date]-[feature].md
  - bug-[issue]-[date].md
  - decision-[topic]-[date].md
```

### 📂 tests/ - Test Suite

```
Purpose: All test files
Organization: Mirror src/ structure
Example:
  ├── test_auth.py
  ├── test_api.py
  ├── test_models.py
  └── conftest.py (pytest config)
```

### 📂 examples/ - Reference Code

```
Purpose: Patterns & examples you want to reuse
Examples:
  ├── rest-api-pattern.md
  ├── pagination.py
  ├── clean-error-handling.py
  ├── async-patterns.md
  └── ...libraries/patterns you like...
```

### 📂 scripts/ - Automation

```
Purpose: Setup, deployment, dev utilities
Examples:
  ├── setup.sh           → Initialize project
  ├── run-tests.sh       → Run test suite
  ├── deploy.py          → Deploy to production
  └── migrate-db.py      → Database migrations
```

---

## How to Add Files

### When to create in `/src`:
```
✅ Use this folder for:
- Application code
- Business logic
- Data models
- API endpoints

❌ Don't put here:
- Documentation
- Conversations
- Tests (those go in `/tests`)
- Examples (those go in `/examples`)
```

### When to create in `/docs`:
```
✅ Use this folder for:
- Architecture decisions (permanent)
- API documentation
- Database schema
- Requirements & specs (permanent)
- Deployment guides

❌ Don't put here:
- Code (goes in `/src`)
- Conversations (goes in `/context`)
```

### When to add to `/context`:
```
✅ Save these:
- Claude conversations (especially bug fixes)
- Debugging sessions
- Architecture decisions with reasoning
- Problem-solving sessions
- Failed attempts & learnings

❌ Don't save:
- Simple one-off questions
- Things already documented in `/docs`
- Code (put in `/src`)
```

### When to create in `/examples`:
```
✅ Save patterns & code:
- API patterns that worked
- Database query patterns
- Testing patterns
- Third-party library usage
- Architecture patterns

❌ Don't put here:
- Production code (goes in `/src`)
- Documentation (goes in `/docs`)
- Your app-specific code
```

---

## Workflow: From Idea to Saved Knowledge

```
1. IDEA
   "I need to build feature X"
   ↓
2. CLAUDE-CONTEXT.md
   Update project status, add requirements
   ↓
3. CONVERSATION
   Share with Claude, discuss approach
   ↓
4. SAVE SESSION
   Create context/session-[date]-x.md
   Document key decisions
   ↓
5. BUILD
   Implement in src/
   ↓
6. TEST & REFINE
   Save tests in tests/
   Share test results with Claude
   ↓
7. SAVE PATTERN
   If it's reusable, save to examples/
   Or save prompt to prompts/
   ↓
8. ARCHIVE
   Move completed session to docs/
   Update CLAUDE-CONTEXT.md
   ↓
9. NEXT FEATURE
   Rinse and repeat
```

---

## Quick Navigation

**Want to...**

| Goal | Look In |
|------|----------|
| Start a new project | `QUICKSTART.md` |
| Understand structure | `README.md` |
| Learn best practices | `BEST-PRACTICES.md` |
| Check project status | `CLAUDE-CONTEXT.md` |
| Update architecture | `docs/ARCHITECTURE.md` |
| Find code pattern | `examples/` |
| Review past decision | `docs/` or `context/` |
| Save prompt template | `prompts/` |
| Add test | `tests/` |
| Write API doc | `docs/API.md` |
| Track current work | `context/session-*.md` |

---

## Naming Conventions

### Session Files
```
✅ GOOD:
- session-2024-03-30-auth.md
- session-setup.md
- session-1-database.md

❌ AVOID:
- my-notes.md
- work.md
- todo.md
```

### Bug/Issue Files
```
✅ GOOD:
- bug-auth-login-401.md
- issue-db-connection-timeout.md
- fix-pagination-off-by-one.md

❌ AVOID:
- bug.md
- issue.md
- problem.md
```

### Prompt Files
```
✅ GOOD:
- code-review-template.md
- debugging-api-errors.md
- architecture-decision.md

❌ AVOID:
- prompt.md
- template.md
- claude-question.md
```

---

## Organization Tips

### Keep `/context` Tidy
```
Archive every 2 weeks:
- Completed sessions → Move to docs/ with name like:
  docs/completed/session-auth-implementation-march.md

Keep active:
- Current work sessions
- Open issues being debugged
```

### Keep `/prompts` Useful
```
Every month:
- Review prompts you've saved
- Remove ones you never use
- Remove ones that didn't work
- Keep: patterns that consistently give great results
```

### Keep `/examples` Reference
```
Before adding example:
- Is this pattern unique to your project? 
  → If yes, keep it
  → If no, maybe link to external resource instead

Clean up:
- Remove outdated patterns
- Update examples when better patterns emerge
```

---

## Storage Strategy

### What to Keep Forever
```
✅ docs/ARCHITECTURE.md - Decisions live here
✅ docs/REQUIREMENTS.md - Always reference
✅ src/ - Your codebase
✅ tests/ - Test coverage
✅ examples/ - Best patterns
```

### What to Archive Periodically
```
📦 Completed context/session-*.md → docs/archive/
📦 Resolved bugs → docs/bugfixes/
📦 Old prompts → prompts/archive/
```

### What to Discard
```
🗑️  Duplicate prompts
🗑️  Broken session notes
🗑️  Outdated examples
🗑️  Failed experiments (unless lessons saved)
```

---

## Integration with Claude

When you start a Claude conversation, share from:

```
1. CLAUDE-CONTEXT.md
   → Current project status, constraints, tech stack

2. Relevant code from src/
   → Only the 30-50 lines you need help with

3. Relevant session from context/
   → If continuing previous work

4. Prompt template from prompts/
   → To get consistent, high-quality responses

5. Examples from examples/
   → To show patterns you want to follow
```

---

## Your Next Steps

1. ✅ **You created the structure** ← You are here
2. ⏭️ **Read `README.md`** - Understand the overall approach
3. ⏭️ **Read `QUICKSTART.md`** - Get started in 5 minutes
4. ⏭️ **Fill `CLAUDE-CONTEXT.md`** - Define your project
5. ⏭️ **Start your first vibe coding session!**

---

**This structure is yours to customize!**
- Add more folders as needed
- Create specific templates that work for you
- Archive old content to keep things fresh

The goal: A system that helps you maintain context and iterate effectively with Claude. 🚀
