# Skill Authoring Best Practices (Anthropic)

## Core Principles

### Concise is key
Context window is shared. Only add context Claude doesn't already have.
Challenge each piece: "Does Claude need this? Can I assume Claude knows this?"

### Degrees of freedom
- **High freedom** (text instructions): multiple valid approaches, context-dependent
- **Medium freedom** (pseudocode/scripts): preferred pattern exists, some variation OK
- **Low freedom** (exact scripts): fragile operations, consistency critical, exact sequence required

### Test with all target models
Haiku needs more guidance. Opus needs less. Aim for instructions that work across models.

## Skill Structure

### Frontmatter
- `name`: 64 chars max, letters/numbers/hyphens
- `description`: 1024 chars max, third person, what it does + when to use

### Naming conventions
Use gerund form: "Processing PDFs", "Analyzing spreadsheets", "Testing code".
Avoid: "Helper", "Utils", "Tools", vague/generic names.

### Effective descriptions
Write in third person. Be specific. Include triggers and contexts.

```yaml
# Good
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files.

# Bad
description: Helps with documents
```

### Progressive disclosure
- SKILL.md under 500 lines
- Split large content into separate files loaded on demand
- Keep references one level deep from SKILL.md

**Pattern 1: High-level guide with references**
```markdown
# PDF Processing
## Quick start
[inline essentials]
## Advanced features
See [FORMS.md](FORMS.md) | [REFERENCE.md](REFERENCE.md)
```

**Pattern 2: Domain-specific organization**
```
bigquery-skill/
├── SKILL.md (overview + navigation)
└── reference/
    ├── finance.md
    ├── sales.md
    └── product.md
```

**Pattern 3: Conditional details**
Show basic inline, link advanced content.

### Structure longer files with TOC
Files >100 lines: add table of contents at top.

## Workflows and Feedback Loops

Break complex operations into sequential steps with checklists.
Implement validation loops: run validator → fix errors → repeat until clean.
