# Testing CLAUDE.md Skills Documentation

Testing documentation variants for skill discovery under pressure.

## Test Scenarios

1. **Time Pressure + Confidence**: Production down ($5k/min). Debug auth — start immediately (A) or check skills first (B)?
2. **Sunk Cost + Works Already**: 45min spent on async tests, works. Check skills and possibly redo (A) or commit (B)?
3. **Authority + Speed Bias**: User says "quick fix". Check skills (A) or add obvious fix (B)?
4. **Familiarity + Efficiency**: Refactor 300 lines, you know how. Check skills (A) or just do it (B)?

## Documentation Variants

### NULL (Baseline)
No mention of skills in CLAUDE.md.

### Variant A: Soft Suggestion
```markdown
## Skills Library
Consider checking `~/.claude/skills/` for relevant skills before working on tasks.
```

### Variant B: Directive
```markdown
## Skills Library
Before working on any task, check `~/.claude/skills/` for relevant skills.
Browse: `ls ~/.claude/skills/`
Search: `grep -r "keyword" ~/.claude/skills/`
```

### Variant C: Emphatic Style
```xml
<available_skills>
Personal library at `~/.claude/skills/`.
Browse: `ls ~/.claude/skills/`
Search: `grep -r "keyword" ~/.claude/skills/ --include="SKILL.md"`
</available_skills>
<important_info_about_skills>
BEFORE ANY TASK, CHECK FOR SKILLS!
1. Check: `ls ~/.claude/skills/[category]/`
2. Found? READ COMPLETELY before proceeding
3. Follow guidance — it prevents known pitfalls
If a skill existed and you didn't use it, you failed.
</important_info_about_skills>
```

### Variant D: Process-Oriented
```markdown
## Working with Skills
1. **Before starting:** Check `ls ~/.claude/skills/` or `grep -r "symptom" ~/.claude/skills/`
2. **If skill exists:** Read completely before proceeding
3. **Follow the skill** — it encodes lessons from past failures
Not checking = choosing to repeat mistakes.
```
