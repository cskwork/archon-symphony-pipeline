---
description: Learn stage. Compare Explore assumptions against reality, write back to the project knowledge base.
argument-hint: <ticket id or feature description>
---

# LEARN stage (state was Learn)

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR
Explore brief: $explore.output
QA evidence: $qa.output

You are closing the loop. The Explore stage made assumptions; the Implement
and QA stages observed reality. Your job is to fold those observations back
into the project's knowledge base so the next ticket starts smarter.

## What to do

1. Re-read `$ARTIFACTS_DIR/explore.md` and `$ARTIFACTS_DIR/qa.md` side by side.
2. For each non-trivial finding, ask:
   - **Wrong assumption**: what did Explore claim that turned out false?
   - **Hidden invariant**: what constraint became visible only during
     implementation (e.g. "this lock is per-row, not per-table")?
   - **New escape hatch**: what idiom or library proved load-bearing and
     should be documented for reuse?
3. Update the project's knowledge base (typically `llm-wiki/` or `docs/`):
   - Edit the existing entry (append a `## Decision log` row), OR
   - Create a new `<topic-slug>.md` with the standard shape: Summary,
     Invariants, Files of interest, Decision log, Last updated.
4. Refresh the index file (`llm-wiki/INDEX.md` or equivalent) so the new /
   updated entry is discoverable.
5. Write the learnings summary to `$ARTIFACTS_DIR/learn.md`.

## Audience and writing style

Lead with `무엇 / 왜 / As-Is → To-Be`. Body cap: **≤ 8 lines** for Learnings,
**≤ 4 lines** for Wiki Updates. Push extended rationale into
`$ARTIFACTS_DIR/learn/details.md`.

## Output schema (write to `$ARTIFACTS_DIR/learn.md`)

```markdown
# Learn

**무엇**: <한 줄>
**왜**: <한 줄>
**As-Is → To-Be**:
- As-Is: <한 줄 — what the wiki said before this ticket>
- To-Be: <한 줄 — what the wiki says after this ticket>

## Learnings (≤ 8 lines, 3-4 bullets)
- <finding>: <why it matters for the next ticket>
- ...

## Wiki Updates (≤ 4 lines)
- `<wiki-path>` — <what changed in one phrase>
- ...

_세부: $ARTIFACTS_DIR/learn/details.md_
```

Hard rule: a Learn pass with **zero** wiki updates is rare and should be
defended in the Learnings section ("we learned the existing wiki was already
correct because..."). Writing nothing is almost always a missed signal.
