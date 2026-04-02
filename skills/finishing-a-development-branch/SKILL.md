---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured options for merge, PR, or cleanup
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Finishing a Development Branch

Verify tests → Present options → Execute choice → Clean up.

**Announce:** "I'm using the finishing-a-development-branch skill to complete this work."

## Step 1: Verify Tests

Run test suite. If tests fail → show failures, stop. Cannot proceed until tests pass.

## Step 2: Determine Base Branch

```bash
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

## Step 3: Present Options

```
Implementation complete. What would you like to do?
1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work
```

## Step 4: Execute Choice

**Option 1: Merge Locally**
```bash
git checkout <base-branch> && git pull && git merge <feature-branch>
# Verify tests on merged result
git branch -d <feature-branch>
```
Then cleanup worktree.

**Option 2: Push and Create PR**
```bash
git push -u origin <feature-branch>
gh pr create --title "<title>" --body "$(cat <<'EOF'
## Summary
<bullets>
## Test Plan
- [ ] <steps>
EOF
)"
```
Then cleanup worktree.

**Option 3: Keep As-Is** — report location, don't cleanup.

**Option 4: Discard** — require typed 'discard' confirmation, then:
```bash
git checkout <base-branch> && git branch -D <feature-branch>
```
Then cleanup worktree.

## Step 5: Cleanup Worktree

For Options 1, 2, 4: `git worktree remove <path>`
For Option 3: keep worktree.

## Quick Reference

| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | ✓ | - | - | ✓ |
| 2. Create PR | - | ✓ | ✓ | - |
| 3. Keep as-is | - | - | ✓ | - |
| 4. Discard | - | - | - | ✓ (force) |

## Red Flags

**Never:** proceed with failing tests, merge without test verification, delete work without confirmation, force-push without explicit request.
**Always:** verify tests, present exactly 4 options, require typed confirmation for discard.

## Integration

**Called by:** subagent-driven-development, executing-plans
**Pairs with:** using-git-worktrees
