---
name: using-git-worktrees
description: Use when starting feature work that needs isolation from current workspace or before executing implementation plans - creates isolated git worktrees with smart directory selection and safety verification
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Using Git Worktrees

Isolated workspaces sharing same repo. Systematic directory selection + safety verification.

**Announce:** "I'm using the using-git-worktrees skill to set up an isolated workspace."

## Directory Selection Process

### 1. Check Existing Directories
```bash
ls -d .worktrees 2>/dev/null     # Preferred (hidden)
ls -d worktrees 2>/dev/null      # Alternative
```
If found → use it. Both exist → `.worktrees` wins.

### 2. Check CLAUDE.md
```bash
grep -i "worktree.*director" CLAUDE.md 2>/dev/null
```
If preference specified → use without asking.

### 3. Ask User
No directory, no CLAUDE.md preference → offer: `.worktrees/` (project-local, hidden) or `~/.config/superpowers/worktrees/<project>/` (global).

## Safety Verification

**Project-local directories MUST be gitignored:**
```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```
If NOT ignored → add to .gitignore, commit, proceed.

Global directory → no verification needed.

## Creation Steps

1. **Detect project:** `project=$(basename "$(git rev-parse --show-toplevel)")`
2. **Create worktree:** `git worktree add "$path" -b "$BRANCH_NAME"` → `cd "$path"`
3. **Run setup:** auto-detect (package.json → npm install, Cargo.toml → cargo build, requirements.txt → pip install, go.mod → go mod download)
4. **Verify baseline:** run tests. If fail → report, ask whether to proceed.
5. **Report:** "Worktree ready at <path>. Tests passing (<N> tests). Ready to implement <feature>."

## Quick Reference

| Situation | Action |
|-----------|--------|
| `.worktrees/` exists | Use it (verify ignored) |
| `worktrees/` exists | Use it (verify ignored) |
| Both exist | Use `.worktrees/` |
| Neither exists | Check CLAUDE.md → Ask user |
| Not ignored | Add to .gitignore + commit |
| Tests fail baseline | Report + ask |

## Red Flags

**Never:** create without verifying ignored (project-local), skip baseline tests, proceed with failing tests without asking, assume directory location.
**Always:** follow priority (existing > CLAUDE.md > ask), verify ignored, auto-detect setup, verify clean baseline.

## Integration

**Called by:** brainstorming, subagent-driven-development, executing-plans
**Pairs with:** finishing-a-development-branch
