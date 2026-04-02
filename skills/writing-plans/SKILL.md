---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Writing Plans

Write comprehensive implementation plans assuming zero codebase context. Document: which files to touch, code, testing, docs, how to test. Bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

**Announce:** "I'm using the writing-plans skill to create the implementation plan."

**Save to:** `.claude/superpowers/YYYY-MM-DD-<feature-name>.md`

## File Structure

Map files before defining tasks. Each file: one responsibility, well-defined interface. Smaller focused files > large files. Follow existing patterns in codebases.

## Task Granularity

Each step = one action (2-5 minutes):
- "Write the failing test"
- "Run it to make sure it fails"
- "Implement minimal code to pass"
- "Run tests and verify"
- "Commit"

## Plan Document Header

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans

**Goal:** [One sentence]
**Architecture:** [2-3 sentences]
**Tech Stack:** [Key technologies]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

- [ ] **Step 1: Write the failing test**
```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**
Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**
```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**
Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**
```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## No Placeholders

**Never write:**
- "TBD", "TODO", "implement later"
- "Add appropriate error handling"
- "Write tests for the above" (without actual test code)
- "Similar to Task N" (repeat the code)
- Steps without code blocks for code changes
- References to undefined types/functions

## Self-Review

After writing plan:
1. **Spec coverage:** Each spec requirement → task that implements it? List gaps.
2. **Placeholder scan:** Search for "No Placeholders" patterns above. Fix.
3. **Type consistency:** Names/signatures match across tasks? Fix mismatches.

Fix inline. If spec requirement has no task, add it.

## Execution Handoff

**"Plan saved to `.claude/superpowers/<filename>.md`. Two options:**
1. **Subagent-Driven (recommended)** — fresh subagent per task, review between tasks
2. **Inline Execution** — execute in this session with checkpoints

**Which approach?"**

- Subagent → **REQUIRED:** superpowers:subagent-driven-development
- Inline → **REQUIRED:** superpowers:executing-plans
