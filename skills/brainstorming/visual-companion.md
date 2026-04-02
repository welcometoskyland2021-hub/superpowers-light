# Visual Companion Guide

Browser-based visual brainstorming companion for mockups, diagrams, and options.

## When to Use

Decide per-question. Test: **would the user understand this better by seeing it than reading it?**

**Use browser:** UI mockups, architecture diagrams, side-by-side visual comparisons, design polish, spatial relationships.
**Use terminal:** Requirements questions, conceptual A/B/C choices, tradeoff lists, technical decisions, clarifying questions.

## Starting a Session

```bash
scripts/start-server.sh --project-dir /path/to/project
# Returns: {"type":"server-started","port":52341,"url":"http://localhost:52341",
#           "screen_dir":"...content","state_dir":"...state"}
```

Save `screen_dir` and `state_dir`. Tell user to open URL. Pass `--project-dir` so mockups persist in `.superpowers/brainstorm/`.

If URL unreachable (remote/container): `--host 0.0.0.0 --url-host localhost`

## The Loop

1. **Check server alive** → **write HTML** to new file in `screen_dir` (semantic names, never reuse). Use Write tool, not heredoc.
2. **Tell user** what's on screen, remind URL, ask for feedback in terminal.
3. **Next turn**: read `$STATE_DIR/events` if exists (JSON lines of clicks). Merge with terminal text.
4. **Iterate or advance** — new version if feedback changes screen. Move on only when validated.
5. **Unload when returning to terminal** — push waiting screen to clear stale content.

## Writing Content Fragments

Write just content, server wraps in frame template. No `<html>`, no CSS, no `<script>` needed.

```html
<h2>Which layout works better?</h2>
<p class="subtitle">Consider readability and visual hierarchy</p>
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content"><h3>Single Column</h3><p>Clean, focused</p></div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content"><h3>Two Column</h3><p>Sidebar + main</p></div>
  </div>
</div>
```

## CSS Classes

| Class | Purpose |
|-------|---------|
| `.options > .option` | A/B/C choices with `data-choice`, `onclick="toggleSelect(this)"` |
| `.options[data-multiselect]` | Multi-select container |
| `.cards > .card` | Visual design cards |
| `.mockup` | Preview container (`.mockup-header` + `.mockup-body`) |
| `.split` | Side-by-side comparison |
| `.pros-cons` | Pros/cons layout |
| `.mock-nav`, `.mock-sidebar`, `.mock-content`, `.mock-button`, `.mock-input` | Wireframe building blocks |

## Browser Events

`$STATE_DIR/events` — one JSON per line, cleared on new screen push:
```jsonl
{"type":"click","choice":"a","text":"Option A","timestamp":1706000101}
```
Last `choice` event = final selection. If file doesn't exist, user didn't interact.

## Reference

- Frame template: `scripts/frame-template.html`
- Helper script: `scripts/helper.js`
