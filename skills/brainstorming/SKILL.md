---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

> Outputs dans .claude/superpowers/. Ne relire que sur demande explicite.

# Brainstorming Ideas Into Designs

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## Checklist

You MUST create a task for each item and complete in order:

1. **Explore project context** — check files, docs, recent commits
2. **Offer visual companion** (if visual questions ahead) — own message, not combined. See `visual-companion.md`
3. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
4. **Propose 2-3 approaches** — with trade-offs and your recommendation
5. **Present design** — sections scaled to complexity, get user approval after each
6. **Write design doc** — save to `.claude/superpowers/YYYY-MM-DD-<topic>-design.md` and commit
7. **Spec self-review** — check for placeholders, contradictions, ambiguity, scope
8. **User reviews written spec** — ask user to review before proceeding
9. **Transition to implementation** — invoke writing-plans skill

## Process Flow

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Visual questions ahead?" [shape=diamond];
    "Offer Visual Companion\n(own message, no other content)" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Spec self-review\n(fix inline)" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore project context" -> "Visual questions ahead?";
    "Visual questions ahead?" -> "Offer Visual Companion\n(own message, no other content)" [label="yes"];
    "Visual questions ahead?" -> "Ask clarifying questions" [label="no"];
    "Offer Visual Companion\n(own message, no other content)" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Spec self-review\n(fix inline)";
    "Spec self-review\n(fix inline)" -> "User reviews spec?";
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**Terminal state = invoke writing-plans.** No other implementation skill.

## The Process

**Understanding:** Check project state first. If multiple independent subsystems, decompose into sub-projects before detailed questions. One question per message. Prefer multiple choice.

**Exploring approaches:** Propose 2-3 with trade-offs. Lead with recommendation.

**Presenting design:** Scale each section to complexity. Ask after each section. Cover: architecture, components, data flow, error handling, testing.

**Design for isolation:** Break into units with one purpose, well-defined interfaces, independently testable. Smaller files = better reasoning.

**Existing codebases:** Follow existing patterns. Include targeted improvements where needed. Don't propose unrelated refactoring.

## After the Design

1. Write spec to `.claude/superpowers/YYYY-MM-DD-<topic>-design.md`
2. Commit design document
3. Self-review: ☐ Placeholder scan ☐ Internal consistency ☐ Scope check ☐ Ambiguity check — fix inline
4. Ask user to review: "Spec written and committed. Please review before we write the implementation plan."
5. Once approved → invoke writing-plans skill

## Key Principles

- **One question at a time**
- **Multiple choice preferred**
- **YAGNI ruthlessly**
- **Explore alternatives** — always 2-3 approaches
- **Incremental validation**
