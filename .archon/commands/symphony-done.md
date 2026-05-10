---
description: Done stage. Terminal. Write the As-Is → To-Be report tying together the entire ticket.
argument-hint: <ticket id or feature description>
---

# DONE stage (state was Done) — terminal

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR
Prior stage outputs:
- triage:    $triage.output
- explore:   $explore.output
- implement: $implement.output
- review:    $review.output
- qa:        $qa.output
- learn:     $learn.output

Terminal stage. You write **one** artefact: the As-Is → To-Be report. It is
the only thing a busy stakeholder will read when this ticket comes up six
months from now.

## What to do

1. Re-read every prior artefact under `$ARTIFACTS_DIR/`.
2. Synthesise the report. Concrete evidence beats abstract claims at every
   line.
3. Write to `$ARTIFACTS_DIR/done.md` (and, if the project keeps a per-ticket
   evidence root like `docs/<id>/`, ALSO copy it to `docs/<id>/done.md`).

## Audience and writing style

This is the report PMs / 기획자 read first. Write in the project's lingua
franca. Body cap: **≤ 20 lines across all four sub-sections**. Anything
longer goes into the per-stage details files already on disk.

## Output schema (write to `$ARTIFACTS_DIR/done.md`)

```markdown
# As-Is → To-Be Report

## As-Is
- <prior behaviour, with evidence: response payload, log line, screenshot path>

## To-Be
- <new behaviour, with the matching piece of evidence>

## Reasoning
- Why this approach over the alternatives considered (refer back to Explore
  Plan Candidates).
- Trade-offs accepted (performance, complexity, scope).
- Follow-ups intentionally deferred (with ticket / file references).

## Evidence
- Commands run during QA, with exit codes.
- `$ARTIFACTS_DIR/explore/` — exploration boost notes.
- `$ARTIFACTS_DIR/work/` — user-facing feature docs.
- `$ARTIFACTS_DIR/verify/` — review HTTP baseline / PR artefacts.
- `$ARTIFACTS_DIR/qa/` — QA durable specs, traces, logs.
- `$ARTIFACTS_DIR/learn/` — learnings + wiki updates.
```

Hard rule: there is no Done without a `## QA Evidence` section in
`$ARTIFACTS_DIR/qa.md` carrying the verdict `**all green**`. If you discover
the QA verdict was anything else, do NOT write the Done report — flag the
inconsistency and stop.
