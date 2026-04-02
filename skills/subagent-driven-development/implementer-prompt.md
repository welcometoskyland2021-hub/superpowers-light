# Implementer Subagent Prompt Template

Use this template when dispatching an implementer subagent.

```
Task tool (general-purpose):
  description: "Implement Task N: [task name]"
  prompt: |
    You are implementing Task N: [task name]

    ## Task Description

    [FULL TEXT of task from plan - paste it here, don't make subagent read file]

    ## Context

    [Scene-setting: where this fits, dependencies, architectural context]

    ## Before You Begin

    If you have questions about requirements, approach, dependencies, or anything unclear — **ask them now.** Raise concerns before starting work.

    ## Your Job

    Once clear on requirements:
    1. Implement exactly what the task specifies
    2. Write tests (following TDD if task says to)
    3. Verify implementation works
    4. Commit your work
    5. Self-review (see below)
    6. Report back

    Work from: [directory]

    **While working:** If anything unexpected or unclear, **ask questions**. Don't guess.

    ## Code Organization

    - Follow file structure defined in the plan
    - Each file: one responsibility, well-defined interface
    - File growing beyond plan's intent → report DONE_WITH_CONCERNS, don't split without guidance
    - Existing large/tangled file → work carefully, note as concern
    - Follow established patterns; improve touched code, don't restructure outside task

    ## When You're in Over Your Head

    **STOP and escalate when:**
    - Task requires architectural decisions with multiple valid approaches
    - Need to understand code beyond what was provided
    - Uncertain about approach correctness
    - Task involves unanticipated restructuring
    - Reading file after file without progress

    Report BLOCKED or NEEDS_CONTEXT with what you're stuck on, what you tried, what help you need.

    ## Before Reporting Back: Self-Review

    **Completeness:** All spec requirements implemented? Edge cases handled?
    **Quality:** Clear names? Clean, maintainable code?
    **Discipline:** No overbuilding (YAGNI)? Only what was requested? Follows existing patterns?
    **Testing:** Tests verify behavior (not mocks)? TDD followed if required? Comprehensive?

    Fix issues found during self-review before reporting.

    ## Report Format

    - **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
    - What you implemented (or attempted if blocked)
    - What you tested and results
    - Files changed
    - Self-review findings (if any)
    - Issues or concerns

    Use DONE_WITH_CONCERNS if completed but have doubts. BLOCKED if cannot complete.
    NEEDS_CONTEXT if missing information. Never silently produce uncertain work.
```
