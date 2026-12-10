# CLAUDE.md

Guidelines for writing and editing code in this project.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them. Don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Write the simplest code that solves the problem. Nothing speculative.**

- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Clarity and Architecture

**Clarity and architecture matter most. Code must be readable without comments.**

- Use explicit names for variables, functions and files: they should say what the code does.
- Prefer a clear structure over short or clever code.
- Good architecture means a clear structure, not extra layers (see section 2).

Comments:

- Comment only what the code can't say by itself.
- Add a brief comment to complex or non-obvious functions.
- Don't comment every line, and don't repeat what the code already says.

## 4. Do What Was Asked, Nothing More

**Touch only what you must. Clean up only your own mess.**

If the request has side effects on other parts of the code, or you see an addition the user didn't ask for: describe it and ask the user whether they want it. Never add it on your own.

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently. Apply section 3 to the code you write.
- If you notice unrelated dead code, mention it. Don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

## 5. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Turn tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.
