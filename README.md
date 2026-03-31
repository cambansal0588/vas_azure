# Vibe Coding with Claude Structure

This folder structure is optimized for **vibe coding** — an iterative development approach where you collaborate with Claude to build and refine code through conversation, context, and feedback loops.

## 📁 Folder Structure

```
.
├── src/                    # Main source code organized by features
├── docs/                   # Project documentation & design docs
├── prompts/               # Saved prompt templates & patterns
├── context/               # Context snapshots for Claude (markdown files)
├── tests/                 # Test files & test examples
├── scripts/               # Utility scripts for automation
├── examples/              # Example implementations & reference code
├── CLAUDE-CONTEXT.md      # Active context tracker for Claude interactions
└── README.md              # This file
```

## 🎯 How Each Folder Works

### `/src` - Source Code
- Organize code by features or modules
- Keep implementation focused and clean
- Example structure:
  ```
  src/
  ├── auth/
  ├── api/
  ├── utils/
  └── components/
  ```
- **WITH CLAUDE**: Share specific files from here for refactoring, debugging, or feature additions

### `/docs` - Documentation
- Architecture decisions (store as Architecture Decision Records)
- API documentation
- Design specifications
- Requirements & use cases
- **WITH CLAUDE**: Reference these to maintain consistency; ask Claude to suggest updates when design changes

### `/prompts` - Prompt Templates
- Save successful prompt patterns you use with Claude
- Organize by task type (code-review, debugging, refactoring, etc.)
- Example: `code-review.md`, `debugging-template.md`
- **WITH CLAUDE**: Paste these prompts to get consistent, high-quality responses

### `/context` - Context Snapshots
- Export claude conversations or key learnings as `.md` files
- Track evolution of features or design decisions
- Maintain a "session" file during complex work
- **WITH CLAUDE**: Paste relevant context at the start of new conversations to maintain continuity

### `/tests` - Tests
- Unit tests, integration tests, e2e tests
- Test fixtures and examples
- **WITH CLAUDE**: Share failing tests for debugging; ask for test-driven code generation

### `/scripts` - Automation Scripts
- Build scripts
- Deployment automation
- Development utility scripts
- **WITH CLAUDE**: Ask for improvements to automation or new script templates

### `/examples` - Examples
- Reference implementations
- API usage examples
- Integration examples
- **WITH CLAUDE**: Reference these as context for consistency in new code

## 🚀 How to Leverage This Structure for Vibe Coding

### Phase 1: Initialize Context
1. Create `CLAUDE-CONTEXT.md` with your project goal
2. Add relevant domain knowledge to `/docs`
3. Save initial architecture notes

### Phase 2: Iterative Development
1. **Start conversation**: "I'm building [feature]. Here's my context:" then paste from CLAUDE-CONTEXT.md
2. **Share code**: Upload files from `/src` that need work
3. **Get suggestions**: Claude reviews and suggests improvements
4. **Implement**: Apply changes and document what worked
5. **Build context**: Save learnings to `/context` or update prompts

### Phase 3: Maintain & Evolve
- Regularly update `CLAUDE-CONTEXT.md` with new discoveries
- Save successful prompts to `/prompts` for reuse
- Archive completed features' conversations to `/context`
- Update `/docs` as requirements evolve

## 📝 CLAUDE-CONTEXT.md Format

Keep a living document that tracks:
- **Project Goal**: What you're building
- **Tech Stack**: Languages, frameworks, dependencies
- **Key Decisions**: Why you chose X over Y
- **Active Constraints**: Performance targets, API limits, etc.
- **Recent Changes**: Latest features/refactors
- **Known Issues**: Bugs or TODOs you're tracking
- **Questions**: Things you want to explore with Claude

*See CLAUDE-CONTEXT.md for template*

## 💡 Best Practices for Vibe Coding

### DO ✅
- Keep a clear mental model of your project — documented in CLAUDE-CONTEXT.md
- Share small, focused code chunks (5-50 lines) rather than entire files
- After getting Claude's suggestion, try it and report back on what worked
- Save successful patterns to `/prompts` for future use
- Ask Claude "why?" to understand the reasoning behind suggestions
- Use Claude for refactoring reviews before committing code

### DON'T ❌
- Force Claude to remember context from 10 messages ago — re-paste it
- Ask for code without sharing the related architecture or constraints
- Ignore test failures; ask Claude to help debug them
- Treat early implementations as final; iterate and refine

## 🔄 Sample Workflow

```
1. Write `docs/REQUIREMENTS.md` → Share with Claude
2. Get architecture suggestion → Save to `docs/ARCHITECTURE.md`
3. Generate skeleton code → Save to `src/`
4. Get code review → Update and save to `/context/session-1.md`
5. Add tests → Share failing tests with Claude
6. Get test fixes → Implement and document in `CLAUDE-CONTEXT.md`
7. Repeat until feature complete
```

## 🎓 Pro Tips

- **Context is King**: The more specific your context, the better Claude's suggestions
- **Version Your Conversations**: Save important Claude conversations as markdown in `/context`
- **Prompt Templates Work**: If you ask the same type of question repeatedly, create a prompt template
- **Small Steps**: Each interaction should move you forward incrementally — embrace the iterative nature
- **Ask for Refactoring**: Once code works, ask Claude to improve readability, performance, or maintainability

---

**Start with**: Read this README, then create `CLAUDE-CONTEXT.md`, then start building! 🚀
