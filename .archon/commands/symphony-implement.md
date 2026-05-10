---
description: Implement stage. TDD loop on the chosen plan. No production code without a failing test first.
argument-hint: <ticket id or feature description>
---

# IMPLEMENT stage (state was In Progress)

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR
Explore brief: $explore.output

You are executing the Recommendation from the Explore brief. The Explore stage
already paid for the research — do NOT redo it. Read `$ARTIFACTS_DIR/explore.md`
first (and `explore/details.md` only if the lean brief points there).

## What to do

1. Open `$ARTIFACTS_DIR/explore.md`. Re-read the **Recommendation** section.
   The first-failing-test it specified is your starting line.
2. **TDD loop**: write the failing test the brief specified, run it, confirm
   it fails for the *expected* reason, then write the minimum code to make it
   pass. Refactor. Repeat for the next acceptance criterion.
3. **No production code without a test exercising it.** If you are tempted to
   skip the test, stop and re-read this rule.
4. Follow the project's **locked tech stack and conventions** (read
   `PROJECT_CONTEXT.md`). Examples:
   - Schema changes go through whatever migration tool the project uses
     (Flyway, Alembic, Prisma, etc.). Migrations are **append-only** — never
     edit a migration that has already been applied.
   - Money is the project's decimal type, never `double` / `float`.
   - Snapshots (e.g. `order_items.product_name`) are copied at write time so
     historical records remain reproducible.
5. Pair every change with a user-facing doc under
   `$ARTIFACTS_DIR/work/feature.md` — what the user sees differently after
   this lands.
6. Write the implementation summary to `$ARTIFACTS_DIR/implement.md` with the
   schema below. Push per-file rationale into `$ARTIFACTS_DIR/work/details.md`
   if the table would exceed the cap.

## Audience and writing style

Lead with the `무엇 / 왜 / As-Is → To-Be` header. Body cap for the main
artefact: **≤ 10 lines** after the header. Per-file change list goes to
`$ARTIFACTS_DIR/work/details.md`.

## Output schema (write to `$ARTIFACTS_DIR/implement.md`)

```markdown
# Implement

**무엇**: <한 줄>
**왜**: <한 줄>
**As-Is → To-Be**:
- As-Is: <한 줄>
- To-Be: <한 줄>

## Touched files
| File | Intent (one line) |
|------|-------------------|
| <path:line> | <commit-style intent> |
| ... | ... |

## Tests added
- <test name> → <what it pins down>
- ...

_세부: $ARTIFACTS_DIR/work/details.md_
```

Hard rules:
- Touch only what the ticket requires. **No drive-by refactors** in this stage.
- Never silence a failing test, hide an error, or add a fake success path. If
  blocked by something genuinely out of scope, write `**Blocked**` to the
  artefact and stop.
- The Review stage will re-read your full diff. Make it small enough to read.
