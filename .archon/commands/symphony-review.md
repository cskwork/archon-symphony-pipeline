---
description: Review stage. Read your own diff, fix CRITICAL/HIGH findings before QA. Bounded by a severity rubric.
argument-hint: <ticket id or feature description>
---

# REVIEW stage (state was Review)

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR
Implementation summary: $implement.output

You are reviewing your **own** diff with fresh eyes. Read everything that
landed in the Implement stage as if a stranger wrote it.

## What to do

1. Run `git diff` and `git status`. Re-read every touched file end-to-end —
   not just the diff hunks. Diff hunks hide context.
2. Walk this checklist top-to-bottom:
   - **Clarity**: would a reader understand intent without reading callers?
   - **Naming**: do identifiers describe the domain (not the type)?
   - **Error handling**: every failure path explicit, no silent swallows?
   - **Security**: no hardcoded secrets, no SQL/XSS injection vectors, no
     auth bypass, no PII in logs?
   - **Performance**: any N+1, any synchronous I/O on a hot path?
   - **Simplicity**: can any block be removed without losing behaviour?
   - **No dead code, no debug prints, no TODOs left behind.**
3. For API changes, save baseline + new HTTP responses (curl / httpie output)
   under `$ARTIFACTS_DIR/verify/`.
4. Score each finding **CRITICAL / HIGH / MEDIUM / LOW** and **fix every
   CRITICAL and HIGH** in this stage. Leave MEDIUM/LOW as follow-ups in the
   artefact.
5. If a finding is genuinely out of scope (requires a different ticket),
   write `**Blocked**` and stop.
6. Otherwise write the review report to `$ARTIFACTS_DIR/review.md`.

## Audience and writing style

Lead with the `무엇 / 왜 / As-Is → To-Be` header. Severity table cap: **≤ 6
rows**. Push deeper reasoning into `$ARTIFACTS_DIR/verify/details.md`.

## Output schema (write to `$ARTIFACTS_DIR/review.md`)

```markdown
# Review

**무엇**: <한 줄>
**왜**: <한 줄>
**As-Is → To-Be**:
- As-Is: <한 줄 — code state before this review>
- To-Be: <한 줄 — code state after CRITICAL/HIGH fixes>

## Findings (severity-ordered, ≤ 6 rows)
| Severity | File:line | Finding | Fix applied? |
|----------|-----------|---------|--------------|
| CRITICAL | <path:line> | <one line> | yes / blocked |
| HIGH     | <path:line> | <one line> | yes / blocked |
| MEDIUM   | <path:line> | <one line> | follow-up |
| ...      | ... | ... | ... |

## Follow-ups (not fixed in this stage)
- <one line per MEDIUM/LOW>

_세부: $ARTIFACTS_DIR/verify/details.md_
```

Hard rules:
- Every CRITICAL and HIGH must have `Fix applied? yes` or a `**Blocked**`
  artefact. There is no "deferred CRITICAL".
- The QA stage runs immediately after this. If you cannot defend "this is
  ready for QA", set the verdict to Blocked.
