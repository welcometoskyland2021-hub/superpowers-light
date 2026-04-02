# Root Cause Tracing

Trace backward through call chain to find original trigger. Fix at source, not symptom.

## When to Use

```dot
digraph when_to_use {
    "Bug appears deep in stack?" [shape=diamond];
    "Can trace backwards?" [shape=diamond];
    "Fix at symptom point" [shape=box];
    "Trace to original trigger" [shape=box];
    "Also add defense-in-depth" [shape=box];

    "Bug appears deep in stack?" -> "Can trace backwards?" [label="yes"];
    "Can trace backwards?" -> "Trace to original trigger" [label="yes"];
    "Can trace backwards?" -> "Fix at symptom point" [label="no - dead end"];
    "Trace to original trigger" -> "Also add defense-in-depth";
}
```

## The Tracing Process

1. **Observe the Symptom** — note the error
2. **Find Immediate Cause** — what code directly causes this?
3. **Ask: What Called This?** — trace up the call chain
4. **Keep Tracing Up** — what value was passed? Where did it come from?
5. **Find Original Trigger** — fix at source

## Adding Stack Traces

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', { directory, cwd: process.cwd(), stack });
  await execFileAsync('git', ['init'], { cwd: directory });
}
```

Use `console.error()` in tests (logger may be suppressed). Log BEFORE dangerous operation. Include directory, cwd, env vars. Run and grep output.

## Key Principle

```dot
digraph principle {
    "Found immediate cause" [shape=ellipse];
    "Can trace one level up?" [shape=diamond];
    "Trace backwards" [shape=box];
    "Is this the source?" [shape=diamond];
    "Fix at source" [shape=box];
    "Add validation at each layer" [shape=box];
    "Bug impossible" [shape=doublecircle];

    "Found immediate cause" -> "Can trace one level up?";
    "Can trace one level up?" -> "Trace backwards" [label="yes"];
    "Trace backwards" -> "Is this the source?";
    "Is this the source?" -> "Trace backwards" [label="no"];
    "Is this the source?" -> "Fix at source" [label="yes"];
    "Fix at source" -> "Add validation at each layer";
    "Add validation at each layer" -> "Bug impossible";
}
```

**NEVER fix just where error appears.** Trace back to original trigger.

## Stack Trace Tips

- **In tests:** `console.error()` not logger
- **Before operation:** Log before, not after failure
- **Include context:** directory, cwd, env vars, timestamps
- **Capture stack:** `new Error().stack`
