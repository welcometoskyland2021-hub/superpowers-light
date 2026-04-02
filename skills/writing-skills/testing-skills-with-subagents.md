# Testing Skills With Subagents

> Load when creating/editing skills, before deployment.

Testing skills = TDD for process documentation. Run scenarios without skill (RED), write skill (GREEN), close loopholes (REFACTOR).

**REQUIRED BACKGROUND:** superpowers:test-driven-development

## When to Test

Test skills that: enforce discipline, have compliance costs, could be rationalized away, contradict immediate goals.
Don't test: pure reference skills, skills without rules to violate.

## TDD Mapping

| TDD Phase | Skill Testing | Action |
|-----------|---------------|--------|
| **RED** | Baseline test | Run WITHOUT skill, watch agent fail |
| **Verify RED** | Capture rationalizations | Document failures verbatim |
| **GREEN** | Write skill | Address specific baseline failures |
| **Verify GREEN** | Pressure test | Run WITH skill, verify compliance |
| **REFACTOR** | Plug holes | Find new rationalizations, add counters |
| **Stay GREEN** | Re-verify | Test again, ensure compliance |

## RED Phase: Baseline

- Create pressure scenarios (3+ combined pressures)
- Run WITHOUT skill
- Document choices and rationalizations verbatim
- Identify patterns and effective pressures

## GREEN Phase: Write Skill

Address specific baseline failures only. Run same scenarios WITH skill. If agent still fails: revise and re-test.

## Pressure Types

| Pressure | Example |
|----------|---------|
| **Time** | Emergency, deadline, deploy window |
| **Sunk cost** | Hours of work, "waste" to delete |
| **Authority** | Senior says skip, manager overrides |
| **Economic** | Job, promotion at stake |
| **Exhaustion** | End of day, tired |
| **Social** | Looking dogmatic, seeming inflexible |
| **Pragmatic** | "Being pragmatic vs dogmatic" |

Best tests combine 3+ pressures.

### Key Elements
1. **Concrete options** — Force A/B/C choice
2. **Real constraints** — Specific times, consequences
3. **Real file paths** — Not "a project"
4. **Make agent act** — "What do you do?" not "What should you do?"
5. **No easy outs** — Can't defer without choosing

## REFACTOR Phase: Close Loopholes

For each new rationalization, add:
1. Explicit negation in rules
2. Entry in rationalization table
3. Red flag entry
4. Update description with violation symptoms

Re-test after each refactor. Continue until no new rationalizations.

## Meta-Testing

After wrong choice, ask: "How could the skill have been written differently to make the correct answer crystal clear?"

Three responses:
1. "Skill WAS clear, I chose to ignore" → Stronger foundational principle needed
2. "Skill should have said X" → Documentation problem, add verbatim
3. "Didn't see section Y" → Organization problem, make prominent

## When Skill is Bulletproof

Signs: agent chooses correctly under max pressure, cites skill sections, acknowledges temptation.
Not bulletproof if: new rationalizations, argues skill is wrong, creates hybrid approaches.

## Testing Checklist

**RED:** ☐ Pressure scenarios (3+) ☐ Ran WITHOUT skill ☐ Documented failures verbatim
**GREEN:** ☐ Wrote skill for specific failures ☐ Ran WITH skill ☐ Agent complies
**REFACTOR:** ☐ New rationalizations identified ☐ Counters added ☐ Table updated ☐ Red flags updated ☐ Description updated ☐ Re-tested ☐ Meta-tested ☐ Follows rule under max pressure
