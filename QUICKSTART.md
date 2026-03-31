# 🚀 Quick Start Guide - Vibe Coding with Claude

Get started with your vibe coding workflow in 5 minutes.

---

## Step 1: Initialize Your Project (2 minutes)

1. **Open** `CLAUDE-CONTEXT.md`
2. **Fill in**:
   - Project Goal
   - Tech Stack
   - Success Criteria
3. **Save** it

**Example**:
```markdown
## Project Overview

### Goal
Build a REST API for a note-taking app using FastAPI

### Success Criteria
- [ ] Users can create, read, update, delete notes
- [ ] Notes persist in PostgreSQL
- [ ] API returns proper error codes
- [ ] 90% test coverage
```

---

## Step 2: Create Your First Work Session (1 minute)

1. **Create** a file: `context/session-1-setup.md`
2. **Copy** the template from `context/CONVERSATION-TEMPLATE.md`
3. **Fill in**: Today's date and what you're working on

---

## Step 3: Start Coding with Claude

### Your First Conversation with Claude

**Paste this into Claude**:

```
# Starting Vibe Coding Session

Here's my project context:

[Copy-paste relevant sections from CLAUDE-CONTEXT.md]

## My first task:
[Describe what you want to build]

## What I need:
1. Architecture recommendation
2. Starter code
3. Next steps

---

**Note**: I'll be using a structured workflow. After you provide suggestions, 
I'll implement them and report back with questions or updates.
```

### After Claude Responds:
1. **Save the key insights** to `CLAUDE-CONTEXT.md`
2. **Save any code** Claude generates to `/src`
3. **Save the conversation** to your session file in `/context`
4. **Ask follow-up questions** in the same thread

---

## Step 4: Iterate (Ongoing)

**For each coding task**:

1. **Share context**:
   ```
   I'm working on [feature]. Here's my current context:
   [Paste relevant CLAUDE-CONTEXT.md or reference the file]
   ```

2. **Share code**:
   ```
   Here's the relevant code from src/[path]:
   [Paste code]
   ```

3. **Ask specific question**:
   ```
   I notice [issue]. Should I [Option A] or [Option B]?
   ```

4. **Document decision**:
   ```
   Update CLAUDE-CONTEXT.md → Recent Learnings section
   Update session file → What worked section
   ```

---

## Essential Workflow Patterns

### Pattern A: Code Review Loop

```
1. Write code → Save to src/
2. Share with Claude: "Review this and suggest improvements"
3. Get feedback
4. Implement improvements
5. Save what worked to CLAUDE-CONTEXT.md
6. Move to next feature
```

### Pattern B: Architecture Review

```
1. Sketch idea in CLAUDE-CONTEXT.md → Architecture section
2. Share with Claude: "Is this the right approach?"
3. Get pros/cons of alternatives
4. Pick approach
5. Update CLAUDE-CONTEXT.md with decision
6. Build it
```

### Pattern C: Bug Investigation

```
1. Encounter bug
2. Create file: context/bug-[date].md
3. Paste: error message, relevant code, what you tried
4. Share with Claude: "Help me debug this"
5. Try Claude's suggestions
6. Save resolution to CLAUDE-CONTEXT.md
```

### Pattern D: Feature Request

```
1. Fill out prompts/PROMPT-TEMPLATES.md → Feature Implementation template
2. Share with Claude
3. Get implementation plan
4. Build step-by-step
5. Save completed code + learnings
```

---

## When to Save Things

| Item | Save To | When |
|------|---------|------|
| New insight | `CLAUDE-CONTEXT.md` | After understanding it |
| Bug fix solution | `CLAUDE-CONTEXT.md` Known Issues | After it works |
| Successful prompt | `prompts/` | After getting great results |
| Important conversation | `context/session-[name].md` | End of work session |
| Code generated | `src/` | As you build |
| Architecture decision | `docs/` + `CLAUDE-CONTEXT.md` | When decision is made |

---

## Your First Week

### Day 1: Initialize
- [ ] Fill `CLAUDE-CONTEXT.md` completely
- [ ] Create `docs/REQUIREMENTS.md` or `docs/ARCHITECTURE.md`
- [ ] Have first Claude conversation about project setup

### Day 2-3: Build Foundation
- [ ] Get architecture approved by Claude
- [ ] Build skeleton/scaffolding
- [ ] Save successful patterns to `prompts/`

### Day 4-7: Iterate
- [ ] Implement features using vibe coding workflow
- [ ] Save conversations and learnings regularly
- [ ] Refine `CLAUDE-CONTEXT.md` as you learn

---

## Pro Tips for Maximum Effectiveness

### 💡 Context is Everything
```
BAD: "How do I handle errors?"
GOOD: "I'm building a note API. When users try to delete a note that doesn't exist, 
should I return 404 or 410? Here's my current error handling..."
```

### 💡 Be Iterative
```
NOT VIBE: Ask for complete 500-line implementation
VIBE: Ask for 50-line skeleton → Get review → Expand incrementally
```

### 💡 Keep Sessions Short
```
NOT VIBE: Have a 2-hour brainstorm and forget what was discussed
VIBE: 20-minute focused sessions, save learnings immediately
```

### 💡 Reuse Patterns
```
Save effective prompts to prompts/ → Use them repeatedly
Save common code structures to examples/ → Reference patterns
```

### 💡 Think Out Loud
```
Claude loves when you share your thinking: "I'm considering X, but worried about Y"
This leads to better suggestions than just asking "what should I do?"
```

---

## Folder Reference

| Folder | Put Here | Example |
|--------|----------|---------|
| `/src` | Your code | `auth/login.py`, `api/routes.py` |
| `/docs` | Documentation | `REQUIREMENTS.md`, `API.md` |
| `/prompts` | Prompt templates | `code-review.md`, `debugging.md` |
| `/context` | Saved conversations | `session-1.md`, `bug-authentication.md` |
| `/tests` | Tests | `test_auth.py`, `test_integration.py` |
| `/scripts` | Automation | `setup.sh`, `deploy.py` |
| `/examples` | Reference code | `rest-api-pattern.md`, `db-query.py` |

---

## Next Steps

1. **Today**: Fill in `CLAUDE-CONTEXT.md` for your project
2. **Tomorrow**: Have your first vibe coding session with Claude
3. **This week**: Build 1-2 features using the structured workflow
4. **By next week**: Have 3+ saved prompts and solid context in place

---

## Questions?

- **"How do I decide what goes in `/context` vs `/docs`?"**
  - `/docs`: Permanent project knowledge (architecture, APIs, requirements)
  - `/context`: Temporary working notes (conversations, debugging sessions)

- **"Should I save every conversation?"**
  - Save conversations about: bug fixes, architecture decisions, learnings
  - Skip: Simple "write me this function" conversations

- **"How often should I update CLAUDE-CONTEXT.md?"**
  - After each major insight or decision
  - End of work day (quick scan & update needed sections)
  - Weekly review (full review)

---

🎉 **You're all set! Start with Step 1 above and begin building with Claude.**
