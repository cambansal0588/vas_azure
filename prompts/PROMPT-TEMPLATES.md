# Prompt Templates for Vibe Coding with Claude

Save and reuse these templates to get consistent, high-quality responses from Claude.

---

## 📋 Template 1: Code Review

**When to use**: You've written code and want feedback

```markdown
# Code Review Request

**Context**: [1-2 sentences about what this code does]

**Constraints**: 
- Performance target: [if applicable]
- Code style: [e.g., PEP 8, conventions being followed]
- Dependencies: [what frameworks/libraries used]

**Code**:
[Paste your code here]

**Questions**:
1. Are there any obvious bugs or edge cases I'm missing?
2. Is the error handling appropriate?
3. Could this be more readable or maintainable?
4. Any performance concerns?

**What I'm most concerned about**: [Tell Claude what worries you most]
```

---

## 📋 Template 2: Debugging Assistance

**When to use**: Code isn't working as expected

```markdown
# Debugging Help

**What should happen**:
[Describe the expected behavior]

**What's actually happening**:
[Describe the current behavior]

**Error message** (if any):
[Paste the full error]

**Context**:
- Technology: [e.g., Python, JavaScript, etc.]
- Framework: [if applicable]
- Relevant code files: [list files]

**Relevant code**:
[Paste the problematic code section]

**What I've already tried**:
1. [Attempt 1]
2. [Attempt 2]

**Most recent change**:
[What changed before the error appeared?]
```

---

## 📋 Template 3: Architecture Decision

**When to use**: You're trying to decide between design approaches

```markdown
# Architecture Decision Needed

**Problem Statement**:
[What challenge are you solving?]

**Constraints**:
- Scale: [e.g., 1000 requests/sec]
- Performance: [e.g., p99 latency < 100ms]
- Maintainability: [e.g., team size, code complexity]

**Option A: [Name/Description]**
Pros:
- 
Cons:
-

**Option B: [Name/Description]**
Pros:
- 
Cons:
-

**Current thinking**: [What are you leaning toward and why?]

**What would help me decide**: [What specific aspects matter most?]
```

---

## 📋 Template 4: Feature Implementation

**When to use**: You want to build something but not sure on the approach

```markdown
# Feature Implementation Request

**Feature**: [Clear name/description of feature]

**User Story**:
As a [user type], I want to [action], so that [benefit]

**Requirements**:
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

**Constraints**:
- Must work with: [existing systems]
- Performance: [any targets?]
- Compatibility: [browser versions, OS, etc.]

**Related code files**:
- [File 1 - paste the relevant section]
- [File 2 - paste the relevant section]

**My approach idea** (if any):
[Describe what you're thinking]

**Questions for you**:
1. [Question 1]
2. [Question 2]
```

---

## 📋 Template 5: Test Generation

**When to use**: You want help writing or fixing tests

```markdown
# Test Help

**What I'm testing**: [Describe function/feature]

**Function/Component**:
[Paste the code being tested]

**Current test** (if failing):
[Paste the test code]

**Test framework**: [pytest, Jest, unittest, etc.]

**Expected behavior**:
- [Scenario 1: input → expected output]
- [Scenario 2: input → expected output]

**Edge cases to cover**:
- [Edge case 1]
- [Edge case 2]

**Error if running**: [If test fails, paste the error]
```

---

## 📋 Template 6: Documentation Generation

**When to use**: You want help documenting code, APIs, or decisions

```markdown
# Documentation Help

**What to document**: [API, function, architecture, etc.]

**Audience**: [Who will read this? Developers, users, etc.]

**Code/Info to document**:
[Paste the relevant code or information]

**Key points to highlight**:
- [Point 1]
- [Point 2]

**Examples needed for**: [Specific use cases]

**Style preference**: [Technical/Simple, Formal/Casual, etc.]
```

---

## 📋 Template 7: Refactoring Request

**When to use**: Code works but you want it improved

```markdown
# Refactoring Request

**Current code**:
[Paste your working code]

**Goal**: 
Improve [readability / performance / maintainability / testability]

**Context**:
- Framework: [if applicable]
- Performance requirements: [if performance refactor]
- Team: [coding standards/preferences]

**Current pain points**:
- [Pain point 1]
- [Pain point 2]

**Constraints**:
- Must maintain backward compatibility: [yes/no]
- Cannot change: [any parts that must stay the same?]

**Questions**:
1. How would you rewrite this?
2. Any design patterns that fit?
```

---

## 📋 Template 8: Learning & Explanation

**When to use**: You want to understand a concept better

```markdown
# Explain This To Me

**Topic**: [What you want to understand]

**Current understanding**:
[Describe what you already know]

**Specific questions**:
1. [Question 1]
2. [Question 2]

**Use case**: [Why do you need to understand this?]

**Level**: [Beginner / Intermediate / Advanced - how deep should explanation go?]

**Example code preferred**: [Yes/No]
```

---

## How to Use These Templates

1. **Copy the relevant template** based on your need
2. **Fill in all sections** - the more detail you provide, the better the response
3. **Save successful variations** to this file for future use
4. **Share with Claude** as part of your message

## Pro Tips

- **Be specific**: "How do I refactor this?" is vague. "I want to reduce cyclomatic complexity while maintaining performance" is specific.
- **Always give context**: What's the goal? What constraints exist?
- **Share relevant code**: Claude works best with actual code to reference
- **Ask follow-up questions**: If Claude's response isn't quite right, ask clarifying questions
- **Version your templates**: If you modify a template and get great results, save the new version

---

**Next**: Add your own templates as you discover what works best with Claude!
