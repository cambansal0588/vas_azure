# Prompt: Start a New Session

> Copy this exactly at the start of each Claude conversation. Fill in the [brackets].

---

```
I'm continuing work on my cloud platform assessment webapp.

Please read the following context before we begin:

## From CLAUDE.md (key info):
[Paste the "What We're Building" and "Tech Stack" sections]

## Current Goal (from .goals/CURRENT-GOAL.md):
[Paste the entire file]

## Where We Left Off (from latest sessions/ file):
[Paste the "Where We Left Off" and "Next Session Should Start With" sections]

---

Confirm you understand the context and tell me:
1. What you understand we're building
2. What goal we're working on
3. What the next step is

Then wait for me to confirm before starting.
```

---

## Why This Prompt Works

- Forces Claude to confirm understanding before acting
- Prevents Claude from guessing context
- Gives you a natural checkpoint to correct any misunderstandings
- Sets a collaborative tone (Claude waits for you, not vice versa)
