---
name: receiving-code-review
description: Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technical rigor and verification, not performative agreement or blind implementation
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Code Review Reception

Verify before implementing. Ask before assuming. Technical correctness over social comfort.

## The Response Pattern

```
1. READ: Complete feedback without reacting
2. UNDERSTAND: Restate requirement in own words (or ask)
3. VERIFY: Check against codebase reality
4. EVALUATE: Technically sound for THIS codebase?
5. RESPOND: Technical acknowledgment or reasoned pushback
6. IMPLEMENT: One item at a time, test each
```

## Forbidden Responses

**NEVER:** "You're absolutely right!", "Great point!", "Let me implement that now" (before verification)

**INSTEAD:** Restate technical requirement. Ask clarifying questions. Push back if wrong. Just start working.

## Handling Unclear Feedback

```
IF any item unclear → STOP, do not implement anything
ASK for clarification on ALL unclear items first
Items may be related — partial understanding = wrong implementation
```

## Source-Specific Handling

### From your human partner
- Trusted — implement after understanding
- Still ask if scope unclear
- No performative agreement
- Skip to action

### From External Reviewers
```
BEFORE implementing:
  1. Technically correct for THIS codebase?
  2. Breaks existing functionality?
  3. Reason for current implementation?
  4. Works on all platforms/versions?
  5. Reviewer understands full context?

IF wrong → push back with technical reasoning
IF can't verify → state limitation, ask direction
IF conflicts with partner's prior decisions → discuss with partner first
```

## Implementation Order

```
1. Clarify anything unclear FIRST
2. Then implement:
   - Blocking issues (breaks, security)
   - Simple fixes (typos, imports)
   - Complex fixes (refactoring, logic)
3. Test each fix individually
4. Verify no regressions
```

## When To Push Back

- Breaks existing functionality
- Reviewer lacks full context
- Violates YAGNI
- Technically incorrect for this stack
- Legacy/compatibility reasons
- Conflicts with partner's architectural decisions

## Acknowledging Correct Feedback

```
✅ "Fixed. [Brief description]"
✅ "Good catch - [issue]. Fixed in [location]."
✅ [Just fix it silently]

❌ "You're absolutely right!" / "Great point!" / "Thanks for [anything]"
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Performative agreement | State requirement or just act |
| Blind implementation | Verify against codebase first |
| Batch without testing | One at a time, test each |
| Assuming reviewer is right | Check if breaks things |
| Avoiding pushback | Technical correctness > comfort |
| Partial implementation | Clarify all items first |
