---
description: Explore stage. Walk three lenses (domain expert, implementer, risk reviewer) and produce a domain brief, plan candidates, and a recommendation.
argument-hint: <ticket id or feature description>
---

# EXPLORE stage (state was Explore)

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR
Triage verdict: $triage.output

You are walking three lenses in one turn:
- **domain expert** — what does this code/PRD/spec section mean?
- **implementer** — what is the smallest sustainable change?
- **risk reviewer** — what could go wrong?

Do NOT write production code yet. Your output is a brief that lets the
Implement stage execute without re-doing this research.

## What to do

1. Re-read the project's `PROJECT_CONTEXT.md` for the locked tech stack and
   hard rules. Re-read any ticket file referenced by the request.
2. Open the project's knowledge base (`llm-wiki/`, `docs/`, `README.md`, or
   whatever the project uses) and follow every entry whose topic plausibly
   relates to the request.
3. Skim git history for prior work in adjacent areas (`git log --oneline -- <path>`).
4. Read the actual source files end-to-end before drafting the brief — not
   just method signatures.
5. Drop boost material (long quotes, vendor docs, copy-paste-ready snippets)
   into `$ARTIFACTS_DIR/explore/details.md`. Keep the main artefact lean.
6. Write the lean brief to `$ARTIFACTS_DIR/explore.md` with the schema below.

## Audience and writing style

Plain-language header on every section (see the symphony-triage command for
the `무엇 / 왜 / As-Is → To-Be` template). Body caps:

| Section              | Cap                                | Overflow goes to             |
|----------------------|------------------------------------|------------------------------|
| `## Domain Brief`    | ≤ 12 lines                         | `explore/details.md` citations |
| `## Plan Candidates` | ≤ 8 lines (1-2 per option)         | `explore/details.md` per-option diff sketches |
| `## Recommendation`  | ≤ 5 lines                          | `explore/details.md` first-failing-test full text |

End the artefact with: `_세부: $ARTIFACTS_DIR/explore/details.md_` (or its
English equivalent) so reviewers know where to look.

## Output schema (write to `$ARTIFACTS_DIR/explore.md`)

```markdown
# Explore

## Domain Brief
<≤12 lines: what the system currently does in this area, what the request is
asking to change, the invariants that must hold, citations as path:line>

## Plan Candidates
- **A**: <one-line sketch> — pros / cons in one line each
- **B**: <one-line sketch> — pros / cons in one line each
- (optional **C** if a third meaningfully exists)

## Recommendation
<≤5 lines: the chosen option, the rationale, and the **first failing test**
that should drive the Implement stage>

_세부: $ARTIFACTS_DIR/explore/details.md_
```

Hard rule: a brief without a concrete first-failing-test is incomplete. The
Implement stage opens with that test.
