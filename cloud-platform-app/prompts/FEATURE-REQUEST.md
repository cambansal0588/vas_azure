# Prompt: Build a Feature

> Use this when asking Claude to implement something new.

---

```
Feature: [Name of the feature]

## What it should do
[Describe behavior from the user's perspective — what they see/do/get]

## Where it fits in the app
[Which module: Knowledge Base or Client Workspace? Which page/component?]

## Data involved
[Which entities from the data model? Any new fields needed?]

## Acceptance criteria
- [ ] [Specific, testable thing that must be true when done]
- [ ] [Another criterion]
- [ ] [Another criterion]

## Constraints
- Do NOT change the data model without discussing first
- Match the existing code style in [relevant file]
- Write tests for business logic

## Start by
1. Show me the plan (component tree / function list) before writing code
2. Wait for my approval
3. Build incrementally — smallest working piece first
```
