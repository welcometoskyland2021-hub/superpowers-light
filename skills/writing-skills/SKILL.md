---
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Writing Skills

**Skills = TDD for process documentation.** Personal skills live in `~/.claude/skills` (Claude Code) or `~/.agents/skills/` (Codex).

**REQUIRED BACKGROUND:** superpowers:test-driven-development. Official guidance: anthropic-best-practices.md.

## What is a Skill?

Reusable technique, pattern, tool, or reference guide. NOT a narrative about solving a problem once.

## When to Create

**Create when:** not intuitively obvious, reusable across projects, broadly applicable, benefits others.

**Don't create for:** one-off solutions, well-documented standards, project-specific conventions (use CLAUDE.md), mechanically enforceable constraints.

## Skill Types

- **Technique:** concrete method with steps (condition-based-waiting, root-cause-tracing)
- **Pattern:** way of thinking about problems (flatten-with-flags, test-invariants)
- **Reference:** API docs, syntax guides, tool documentation

## Directory Structure

```
skills/
  skill-name/
    SKILL.md              # Main reference (required)
    supporting-file.*     # Only if needed
```

Flat namespace. Separate files for heavy reference (100+ lines) or reusable tools. Keep everything else inline.

## SKILL.md Structure

**Frontmatter (YAML):** `name` + `description` required (max 1024 chars total; see [spec](https://agentskills.io/specification)).
- `name`: letters, numbers, hyphens only
- `description`: third-person, starts with "Use when...", triggers/symptoms only, NEVER summarize workflow

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [specific triggering conditions and symptoms]
---

# Skill Name

## Overview
Core principle in 1-2 sentences.

## When to Use
Bullet list with SYMPTOMS and use cases. When NOT to use.

## Core Pattern
Before/after code comparison.

## Quick Reference
Table or bullets for scanning.

## Implementation
Inline code or link to file.

## Common Mistakes
What goes wrong + fixes.
```

## Claude Search Optimization (CSO)

### 1. Rich Description Field

**CRITICAL: Description = When to Use, NOT What the Skill Does.** Summarizing workflow in description causes Claude to follow the summary and skip the full skill body.

```yaml
# BAD: Summarizes workflow
description: Use when executing plans - dispatches subagent per task with code review between tasks

# GOOD: Just triggering conditions
description: Use when executing implementation plans with independent tasks in the current session
```

**Content rules:**
- Concrete triggers, symptoms, situations
- Describe the *problem* not language-specific symptoms
- Technology-agnostic unless skill is technology-specific
- Third person, NEVER summarize workflow

### 2. Keyword Coverage

Use words Claude would search: error messages, symptoms, synonyms, tool names.

### 3. Descriptive Naming

Verb-first, active voice, gerunds for processes: `creating-skills`, `condition-based-waiting`.

### 4. Token Efficiency

**Target:** getting-started <150 words, frequently-loaded <200 words, others <500 words.

**Techniques:** reference `--help` instead of documenting flags; cross-reference other skills; compress examples; eliminate redundancy.

### 5. Cross-Referencing

- `**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
- Never use `@` links (force-loads 200k+ context)

## File Organization

- **Self-contained:** Everything in SKILL.md
- **With tool:** SKILL.md + reusable script/template
- **With heavy reference:** SKILL.md + multiple reference files

## The Iron Law

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

Applies to NEW skills AND EDITS. Write before testing? Delete. Edit without testing? Same violation.

**No exceptions:** not for "simple additions", not for "just a section", not for "documentation updates". Don't keep untested changes as "reference". Delete means delete.

## Testing All Skill Types

**Discipline-enforcing** (TDD, verification): test with academic questions + pressure scenarios + combined pressures. Success = follows rule under maximum pressure.

**Technique** (how-to): test application + variations + missing info gaps. Success = applies technique to new scenario.

**Pattern** (mental models): test recognition + application + counter-examples. Success = identifies when/how to apply.

**Reference** (docs/APIs): test retrieval + application + gap coverage. Success = finds and applies info correctly.

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "Obviously clear" | Clear to you != clear to agents. Test it. |
| "Just a reference" | References have gaps. Test retrieval. |
| "Testing is overkill" | Untested skills always have issues. 15 min saves hours. |
| "I'll test if problems emerge" | Problems = agents can't use skill. Test BEFORE deploying. |
| "Too tedious" | Less tedious than debugging bad skill in production. |
| "I'm confident" | Overconfidence guarantees issues. Test anyway. |
| "Academic review enough" | Reading != using. Test application. |
| "No time" | Untested deployment wastes more time later. |

## RED-GREEN-REFACTOR for Skills

**RED:** Run pressure scenario WITHOUT skill. Document choices, rationalizations (verbatim), effective pressures.

**GREEN:** Write skill addressing those specific rationalizations. Run same scenarios WITH skill. Agent should comply.

**REFACTOR:** New rationalization found? Add explicit counter. Re-test until bulletproof. See @testing-skills-with-subagents.md for complete methodology.

## Anti-Patterns

- **Narrative example:** "In session 2025-10-03..." -- too specific, not reusable
- **Multi-language dilution:** example-js, example-py, example-go -- mediocre quality, maintenance burden
- **Code in flowcharts:** can't copy-paste, hard to read
- **Generic labels:** helper1, step3 -- labels need semantic meaning

## STOP: Before Moving to Next Skill

After writing ANY skill, STOP and complete deployment. Do NOT batch-create without testing each. Untested skills = untested code.

## Skill Creation Checklist (TDD Adapted)

**Use TodoWrite for EACH item.**

**RED Phase:**
- [ ] Create pressure scenarios (3+ combined pressures for discipline skills)
- [ ] Run WITHOUT skill - document baseline verbatim
- [ ] Identify rationalization patterns

**GREEN Phase:**
- [ ] Name: letters, numbers, hyphens only
- [ ] YAML frontmatter: `name` + `description` (max 1024 chars)
- [ ] Description: "Use when..." + triggers/symptoms, third person
- [ ] Keywords throughout for search
- [ ] Clear overview with core principle
- [ ] Address specific baseline failures
- [ ] One excellent example (not multi-language)
- [ ] Run WITH skill - verify compliance

**REFACTOR Phase:**
- [ ] Identify NEW rationalizations
- [ ] Add explicit counters (discipline skills)
- [ ] Build rationalization table
- [ ] Create red flags list
- [ ] Re-test until bulletproof

**Quality:**
- [ ] Flowchart only if decision non-obvious
- [ ] Quick reference table
- [ ] Common mistakes section
- [ ] No narrative storytelling

**Deployment:**
- [ ] Commit + push
- [ ] Consider contributing via PR
