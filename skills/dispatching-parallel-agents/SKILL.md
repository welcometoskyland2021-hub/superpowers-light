---
name: dispatching-parallel-agents
description: Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Dispatching Parallel Agents

Dispatch one agent per independent problem domain. Let them work concurrently.

## When to Use

```dot
digraph when_to_use {
    "Multiple failures?" [shape=diamond];
    "Are they independent?" [shape=diamond];
    "Single agent investigates all" [shape=box];
    "One agent per problem domain" [shape=box];
    "Can they work in parallel?" [shape=diamond];
    "Sequential agents" [shape=box];
    "Parallel dispatch" [shape=box];

    "Multiple failures?" -> "Are they independent?" [label="yes"];
    "Are they independent?" -> "Single agent investigates all" [label="no - related"];
    "Are they independent?" -> "Can they work in parallel?" [label="yes"];
    "Can they work in parallel?" -> "Parallel dispatch" [label="yes"];
    "Can they work in parallel?" -> "Sequential agents" [label="no - shared state"];
}
```

**Use when:** 3+ test files failing with different root causes, independent subsystems broken, no shared state.

## The Pattern

### 1. Identify Independent Domains
Group failures by what's broken. Each domain independent.

### 2. Create Focused Agent Tasks
Each agent gets: specific scope, clear goal, constraints, expected output format.

### 3. Dispatch in Parallel
```typescript
Task("Fix agent-tool-abort.test.ts failures")
Task("Fix batch-completion-behavior.test.ts failures")
Task("Fix tool-approval-race-conditions.test.ts failures")
```

### 4. Review and Integrate
Read summaries → verify no conflicts → run full test suite → integrate.

## Agent Prompt Structure

1. **Focused** — one clear problem domain
2. **Self-contained** — all context needed
3. **Specific output** — what to return

## Common Mistakes

- **Too broad** ("Fix all tests") → **Specific** ("Fix agent-tool-abort.test.ts")
- **No context** ("Fix race condition") → **Context** (paste error messages, test names)
- **No constraints** → **Constraints** ("Fix tests only", "Don't change production code")
- **Vague output** ("Fix it") → **Specific** ("Return summary of root cause and changes")

## Verification

After agents return: review summaries, check for conflicts, run full suite, spot-check for systematic errors.
