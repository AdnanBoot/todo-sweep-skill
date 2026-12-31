---
name: todo-sweep
description: Sweep a repo for TODO, FIXME, HACK and XXX comments and print a grouped report. Use when the user asks what is unfinished, what is left to do, or wants a quick debt check before a release.
---

# todo-sweep

Find every unfinished-work marker in the repository and report it grouped by file, so the user sees what is left to do before they ship.

## When to use

- The user asks "what's left", "what's unfinished", "any TODOs", or wants a pre-release debt check.
- After a big change, to catch markers the change left behind.
- Do NOT run it as part of every task; only when asked, or before a release the user is preparing.

## How to sweep

1. Search the working tree for the markers `TODO`, `FIXME`, `HACK`, `XXX`, and `NOTE:` (only `NOTE:` with a colon, to skip plain prose). Search inside comments of any language: `#`, `//`, `/* */`, `<!-- -->`, and `%` are all fine — match the marker text itself, not the comment style.
2. Skip generated and vendored paths: `.git/`, `node_modules/`, `vendor/`, `dist/`, `build/`, `__pycache__/`, `.venv/`, `target/`, and any minified file (`*.min.js`, `*.min.css`).
3. Read the file around each hit (a few lines) and keep only real markers: a marker must sit in a comment or a string that reads like a note to a future reader. Drop hits inside quoted example text or documentation that merely mentions the word.
4. Group the survivors by file, in file order, with `file:line` and the marker text trimmed to one line. Count per file and print a total at the end.

## Output format

Print exactly this shape, nothing else:

```
TODO sweep: <N> markers in <M> files

<file> (<count>)
  <line>: <marker text>
  ...

Total: <N>
```

If there are no markers, print one line: `TODO sweep: clean, 0 markers.`

## Rules

- Never edit, move, or delete a marker while sweeping. Report only.
- If a marker names a person, a date, or a ticket, keep that in the line — it is the context that makes the marker actionable.
- Keep the sweep fast: one search pass over the tree, then read only the files that matched.
