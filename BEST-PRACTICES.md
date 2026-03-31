# Vibe Coding Best Practices & Examples

Learn by example how to effectively use your vibe coding structure with Claude.

---

## 📚 Real-World Scenarios

### Scenario 1: Building an API Endpoint

**Your Folder Setup**:
```
src/
├── api/
│   ├── __init__.py
│   ├── routes.py          ← You're here
│   └── schemas.py
docs/
├── API.md
└── REQUIREMENTS.md
prompts/
└── code-review.md
```

**Your Workflow**:

1. **Write Initial Code** (`src/api/routes.py`):
   ```python
   @app.post("/notes")
   def create_note(note: CreateNoteSchema):
       # Your implementation
       pass
   ```

2. **Review with Claude** - Use `prompts/code-review.md`:
   ```
   # Code Review Request

   **Context**: Building a note creation endpoint for a REST API

   **Constraints**: 
   - Must validate user input
   - Performance: < 100ms response time
   - Code style: PEP 8

   **Code**:
   [Your code]

   **Questions**:
   1. Is error handling correct?
   2. Could this be more efficient?
   ```

3. **Get Feedback**: Claude suggests improvements
   ```
   "Consider adding validation for title length,
   database transaction handling, and returning 
   proper status codes..."
   ```

4. **Update Code**: Apply suggestions

5. **Document Learning** in `CLAUDE-CONTEXT.md`:
   ```markdown
   ## Recent Learnings
   - Always use database transactions for create operations
   - Validate input at schema level, not route level
   - Return 201 for successful POST, not 200
   ```

---

### Scenario 2: Debugging a Test Failure

**Your Folder Setup**:
```
tests/
├── test_auth.py           ← Test is failing here
├── test_integration.py
└── conftest.py
context/
└── debug-[date].md        ← Save investigation here
```

**Your Workflow**:

1. **Create Debug File** (`context/debug-auth-2024.md`):
   ```markdown
   # Debugging: Auth Test Failure
   
   **What should happen**: User login returns JWT token
   
   **What's happening**: Test returns 401 Unauthorized
   
   **Error**: 
   ```
   AssertionError: assert 401 == 200
   ```

2. **Share with Claude**:
   ```
   # Debugging Help
   
   **Error message**:
   Test expects 200 but gets 401 Unauthorized
   
   **Relevant test code**:
   [Your test code]
   
   **Relevant route code**:
   [Your route code]
   ```

3. **Get Investigation Help**: Claude spot-checks the code

4. **Apply Fix**: Make the necessary changes

5. **Document in CLAUDE-CONTEXT.md**:
   ```markdown
   ## Known Issues

   | Issue | Status | Resolution |
   |-------|--------|-----------|
   | Auth test 401 error | Fixed | Added mock for auth service |
   ```

---

### Scenario 3: Architecture Decision

**Your Folder Setup**:
```
docs/
├── ARCHITECTURE.md        ← Document decision here
└── DESIGN.md
CLAUDE-CONTEXT.md          ← Track the decision
```

**Your Workflow**:

1. **Identify Decision**:
   ```
   "Should I use REST API or GraphQL?"
   ```

2. **Use Template** from `prompts/PROMPT-TEMPLATES.md`:
   ```markdown
   # Architecture Decision Needed
   
   **Problem Statement**:
   Need to choose API approach for note-taking app
   
   **Option A: REST API**
   Pros: Simple, well-known, fast
   Cons: Multiple endpoints, over/under-fetching
   
   **Option B: GraphQL**
   Pros: Flexible queries, single endpoint
   Cons: Learning curve, caching complexity
   ```

3. **Share with Claude**: Get unbiased analysis

4. **Make Decision & Document**:
   ```markdown
   # Architecture Decision Record
   
   **Decision**: REST API
   **Rationale**: Team familiar with REST, 
   simpler for MVP, can migrate to GraphQL later
   **Date**: 2024-03-30
   ```

5. **Update CLAUDE-CONTEXT.md**:
   ```markdown
   ## Key Decisions
   | Decision | Reason |
   |----------|--------|
   | REST API | Simpler for MVP, known patterns |
   ```

---

### Scenario 4: Refactoring Code

**Your Folder Setup**:
```
src/
├── utils/
│   └── validators.py      ← Code getting messy
examples/
└── clean-validators.md    ← Save pattern here
```

**Your Workflow**:

1. **Identify Need**:
   ```
   "My validators.py has 200 lines and terrible readability"
   ```

2. **Share Full Context** with Claude:
   ```markdown
   # Refactoring Request
   
   **Goal**: Improve readability and maintainability
   
   **Current code**:
   [Full validators.py]
   
   **Constraints**:
   - Must maintain backward compatibility
   - Team uses validation pattern X
   ```

3. **Get Refactoring Suggestions**: Claude provides restructured version

4. **Apply Changes** gradually (don't replace all at once)

5. **Save Pattern** to `examples/validator-pattern.md`:
   ```markdown
   # Clean Validator Pattern
   
   **Key principles**:
   - One validator per concern
   - Reusable validation blocks
   - Clear error messages
   
   **Example**:
   [Working refactored code]
   ```

6. **Update Learnings**:
   ```markdown
   ## Recent Learnings
   - Use composition over inheritance for validators
   - Separate validation logic from error handling
   ```

---

## 🎯 Communication Patterns That Work

### ✅ GREAT: Specific Context + Code + Question

```
I'm optimizing database queries. Currently using N+1 pattern.

Here's my current code:
[Code snippet]

Should I use:
A) Eager loading with SQLAlchemy joinedload
B) Batch loading in Python
C) Change the schema

Constraint: Most queries are simple single-object lookups.
```

### ❌ POOR: Vague Question Without Context

```
How do I make my database faster?
```

### ✅ GREAT: Error + What You Tried + Code

```
Getting "unique constraint violation" on user creation.

I've tried:
1. Checking for duplicates before insert
2. Using UPSERT

Here's my code:
[Code]

Here's my schema:
[Schema]

What am I missing?
```

### ❌ POOR: Just the Error

```
Getting constraint violation. Help!
```

---

## 📋 Checklist: Am I Using Vibe Coding Well?

- [ ] I have `CLAUDE-CONTEXT.md` filled out and updated weekly
- [ ] Each code interaction starts with context from CLAUDE-CONTEXT.md
- [ ] I save successful patterns to `prompts/`
- [ ] I document decisions in `CLAUDE-CONTEXT.md` and `docs/`
- [ ] I keep a session file in `context/` when doing complex work
- [ ] I share small code chunks (not entire files) with Claude
- [ ] I ask "why?" to understand Claude's reasoning
- [ ] I test Claude's suggestions before accepting them
- [ ] I save important conversations to `context/`
- [ ] I review the structure weekly and update as needed

**Score**:
- 8-10 ✅ You're doing great! Keep it up.
- 6-8 ⚠️ Missing a few practices. Focus on documentation.
- <6 📚 Start with CLAUDE-CONTEXT.md and session tracking.

---

## 🔄 Weekly Maintenance Checklist

Every Friday (or your chosen day):

- [ ] Review `CLAUDE-CONTEXT.md` → Update status sections
- [ ] Archive completed sessions from `context/` to `docs/`
- [ ] Review `prompts/` → Keep only useful templates
- [ ] Clean up `examples/` → Remove outdated code
- [ ] Write `docs/WEEKLY-SUMMARY.md` with progress

**Weekly Summary Template**:
```markdown
# Week of [Date]

## Completed
- [Feature 1]
- [Feature 2]

## Learned
- [Insight 1]
- [Insight 2]

## Next Week
- [Priority 1]
- [Priority 2]

## Updated
- Updated CLAUDE-CONTEXT.md: [sections]
- New prompts saved: [files]
```

---

## 🚨 Common Mistakes to Avoid

### ❌ Mistake 1: Not Updating CLAUDE-CONTEXT.md
```
Result: Every conversation with Claude feels like starting from scratch
```
### ✅ Fix: Update it every hour during active work

### ❌ Mistake 2: Pasting 1000 lines of code
```
Result: Claude gets overwhelmed, suggests generic solutions
```
### ✅ Fix: Share 30-50 line snippets with context

### ❌ Mistake 3: Not saving learnings
```
Result: Repeating same mistakes weeks later
```
### ✅ Fix: 5-minute save at end of each session

### ❌ Mistake 4: Treating recommendations as gospel
```
Result: Implementing wrong pattern for your context
```
### ✅ Fix: Always ask "why?" and think critically

### ❌ Mistake 5: Never iterating
```
Result: Stuck in analysis paralysis
```
### ✅ Fix: Ship early code, iterate based on feedback

---

## 🎓 Advanced Tips

### Tip 1: Context Inheritance
When starting a new feature, reference completed features:
```
"I'm building feature Y. It's similar to feature X which I completed.
Here's the code from feature X [paste]. 
Can we apply the same pattern?"
```

### Tip 2: Prompt Chaining
Use Claude's response as input for next question:
```
1. Ask: "What's the best way to architect this?"
2. Get: "Use pattern X with component Y"
3. Ask: "Okay, now write the code for component Y"
4. Get: "Here's the code..."
5. Ask: "How do I test this code?"
```

### Tip 3: Version Control Integration
Link commits to your sessions:
```
docs/WEEKLY-SUMMARY.md:
- "Refactored validators (commit abc123)"
- "Added GraphQL layer (session-date.md)"
```

### Tip 4: Reading Patterns
Save examples of things you want to replicate:
```
examples/
├── clean-error-handling.md
├── api-pagination-pattern.md
├── testing-async-code.md
```

---

## 🎬 Getting Started Today

1. **Right now**: Open `QUICKSTART.md` and follow steps 1-3
2. **In 10 minutes**: Have your first Claude conversation
3. **By end of day**: Save learnings to `CLAUDE-CONTEXT.md`
4. **Tomorrow**: Build your first feature using this workflow

---

**Remember**: Vibe coding is about maintaining context, iterating incrementally, and building a dialogue with Claude. The structure just makes it organized! 🚀
