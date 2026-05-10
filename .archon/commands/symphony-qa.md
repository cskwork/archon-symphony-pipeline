---
description: QA stage. MUST execute real code (tests, curl, schema check). Inspection-only is a failed QA.
argument-hint: <ticket id or feature description>
---

# QA stage (state was QA) — THIS STAGE MUST EXECUTE REAL CODE

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR
Review report: $review.output

> A QA pass that only inspects code is a failed QA. If you find yourself
> describing what *would* happen instead of running it, stop and run it.

## What to do

1. Identify the matching real-world check for what was implemented:
   - **Tests**: project's test runner (`./gradlew test`, `pnpm test`,
     `pytest`, `cargo test`, etc.) — run the targeted module first, then the
     full suite if the targeted run is green.
   - **HTTP API**: spin the app (Testcontainers / docker compose / `pnpm dev`),
     capture **As-Is** responses (against the prior commit if possible) and
     **To-Be** responses (against HEAD) with `curl` / httpie. Save both
     under `$ARTIFACTS_DIR/qa/`.
   - **Schema**: run the migration tool's status command against a real DB
     instance (Testcontainers or local docker) and assert no errors.
   - **Concurrency-sensitive code**: write a parallel smoke (k6, ab, or a
     `CompletableFuture.allOf` / async loop) and capture the output.
2. Capture **exact commands**, **exit codes**, and **3-10 lines of output**
   per check. Long output goes into `$ARTIFACTS_DIR/qa/<check-name>.txt`.
3. Map each Acceptance Criterion from the original ticket / Explore brief
   to a concrete check. Every AC needs a row.
4. **If anything fails**: write `## QA Failure` to the artefact with the
   failing command, the actual output, and your diagnosis. Set the verdict
   to `**rewind to Implement**` and stop. Do NOT silence, do NOT retry, do
   NOT skip.
5. If everything passes: write the artefact with the verdict `**all green**`.

## Audience and writing style

Lead with `무엇 / 왜 / As-Is → To-Be`. The AC table is the artefact's centre
of gravity — it must show, not tell.

## Output schema (write to `$ARTIFACTS_DIR/qa.md`)

```markdown
# QA Evidence

**무엇**: <한 줄>
**왜**: <한 줄>
**As-Is → To-Be**:
- As-Is: <한 줄 — system behaviour before this work>
- To-Be: <한 줄 — system behaviour after this work, with one piece of evidence inline>

**판정**: all green | rewind to Implement | blocked

## Acceptance Criteria
| # | AC summary | Check command | Exit | Evidence |
|---|------------|---------------|------|----------|
| 1 | <one line> | `<exact command>` | 0 | `$ARTIFACTS_DIR/qa/ac1-<slug>.txt` |
| 2 | <one line> | `<exact command>` | 0 | `$ARTIFACTS_DIR/qa/ac2-<slug>.txt` |
| ... | ... | ... | ... | ... |

## Output excerpts (3-10 lines per check)
### ac1
```
<3-10 lines from the actual run>
```

### ac2
```
<3-10 lines from the actual run>
```

## QA Failure (only if any AC failed)
- **Failed AC**: <#>
- **Command**: `<exact command>`
- **Actual output**:
  ```
  <verbatim>
  ```
- **Diagnosis**: <root cause, one paragraph>
- **Routing**: rewind to Implement
```

Hard rules:
- "Tests pass on my machine" with no captured exit code is **not** evidence.
- Inspecting the code and asserting it "looks right" is **not** QA.
- Skipping QA because Implement was small is **not** allowed.
- A `rewind to Implement` is the correct outcome when something broke. The
  pipeline does not punish honesty.
