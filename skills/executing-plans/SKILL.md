---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Executing Plans

Load plan, review critically, execute all tasks, report when complete.

**Announce:** "I'm using the executing-plans skill to implement this plan."

**Note:** Superpowers works better with subagent support. If available, use superpowers:subagent-driven-development instead.

## The Process

### Step 1: Load and Review Plan
1. Read plan file
2. Review critically — identify questions or concerns
3. Concerns? Raise with partner before starting
4. No concerns? Create TodoWrite and proceed

### Step 2: Execute Tasks
For each task: mark in_progress → follow steps exactly → run verifications → mark completed.

### Step 3: Complete Development
After all tasks verified:
- **REQUIRED:** Use superpowers:finishing-a-development-branch

## When to Stop

**STOP immediately when:** blocker hit, plan has critical gaps, instruction unclear, verification fails repeatedly.

Ask for clarification rather than guessing. Never start on main/master without explicit user consent.

## Integration

**Required:** superpowers:using-git-worktrees, superpowers:writing-plans, superpowers:finishing-a-development-branch
