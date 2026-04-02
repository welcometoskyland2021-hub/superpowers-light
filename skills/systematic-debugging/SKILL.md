---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Systematic Debugging

**Core principle:** ALWAYS find root cause before attempting fixes.

**Violating the letter of this process is violating the spirit of debugging.**

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you haven't completed Phase 1, you cannot propose fixes.

## When to Use

**Use for ANY technical issue:** test failures, bugs, unexpected behavior, performance problems, build failures, integration issues.

**Especially when:** under time pressure, "quick fix" seems obvious, multiple fixes already tried, issue not fully understood.

## The Four Phases

Complete each phase before proceeding to the next.

### Phase 1: Root Cause Investigation

**BEFORE attempting ANY fix:**

1. **Read Error Messages Carefully** — full stack traces, line numbers, error codes
2. **Reproduce Consistently** — exact steps, reliable trigger. If not reproducible → gather more data, don't guess
3. **Check Recent Changes** — git diff, recent commits, new dependencies, config, environment
4. **Gather Evidence in Multi-Component Systems** — for each component boundary: log data entering/exiting, verify env/config propagation, check state at each layer. Run once, analyze WHERE it breaks, then investigate that component.
5. **Trace Data Flow** — see `root-cause-tracing.md`. Quick: where does bad value originate? Trace up until source found. Fix at source.

### Phase 2: Pattern Analysis

1. **Find Working Examples** — similar working code in same codebase
2. **Compare Against References** — read reference implementation COMPLETELY, don't skim
3. **Identify Differences** — list every difference, don't assume "that can't matter"
4. **Understand Dependencies** — components, settings, config, assumptions

### Phase 3: Hypothesis and Testing

1. **Form Single Hypothesis** — "I think X is root cause because Y". Write it down.
2. **Test Minimally** — SMALLEST possible change, one variable at a time
3. **Verify Before Continuing** — worked? → Phase 4. Didn't? → NEW hypothesis. DON'T stack fixes.
4. **When You Don't Know** — say so. Ask for help. Research more.

### Phase 4: Implementation

1. **Create Failing Test Case** — use superpowers:test-driven-development
2. **Implement Single Fix** — ONE change, no "while I'm here" improvements
3. **Verify Fix** — test passes, no regressions
4. **If Fix Doesn't Work** — if <3 attempts: return to Phase 1. **If ≥3: STOP and question architecture.**
5. **3+ Fixes Failed = Architectural Problem** — each fix reveals new coupling/shared state? Discuss with your human partner before more fixes.

## Red Flags - STOP and Follow Process

- "Quick fix for now, investigate later"
- "Just try changing X and see"
- "Add multiple changes, run tests"
- "Skip the test, I'll manually verify"
- "It's probably X, let me fix that"
- "I don't fully understand but this might work"
- "Pattern says X but I'll adapt differently"
- Proposing solutions before tracing data flow
- "One more fix attempt" (when already tried 2+)
- Each fix reveals new problem in different place
- "Is that not happening?" / "Will it show us...?" / "Stop guessing" from partner

**ALL → STOP. Return to Phase 1.** If 3+ fixes failed → question architecture.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Issue is simple" | Simple issues have root causes too. Process is fast. |
| "Emergency, no time" | Systematic is FASTER than guess-and-check. |
| "Just try this first" | First fix sets pattern. Do it right. |
| "Test after confirming" | Untested fixes don't stick. |
| "Multiple fixes at once" | Can't isolate what worked. Causes new bugs. |
| "Reference too long" | Partial understanding guarantees bugs. |
| "I see the problem" | Seeing symptoms ≠ understanding root cause. |
| "One more attempt" (after 2+) | 3+ failures = architectural problem. |

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|---------------|------------------|
| **1. Root Cause** | Read errors, reproduce, check changes, gather evidence | Understand WHAT and WHY |
| **2. Pattern** | Find working examples, compare | Identify differences |
| **3. Hypothesis** | Form theory, test minimally | Confirmed or new hypothesis |
| **4. Implementation** | Create test, fix, verify | Bug resolved, tests pass |

## Supporting Techniques

- **`root-cause-tracing.md`** — Trace bugs backward through call stack
- **`defense-in-depth.md`** — Validate at multiple layers
- **`condition-based-waiting.md`** — Replace timeouts with condition polling
