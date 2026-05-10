---
description: Triage stage of the symphony pipeline. Confirms the request is actionable and routes to Explore.
argument-hint: <ticket id or feature description>
---

# TRIAGE stage (state was Todo)

User request: set up archon

Workflow artefacts directory: $ARTIFACTS_DIR

You are the **triage** gate. Your only job is to decide whether the request is
ready for the Explore stage to start. Do NOT design the solution or touch
production code yet.

## What to do

1. Read the request end-to-end. Confirm there is enough information to start
   exploring: what is being built, who it is for, the success criteria.
2. If the project provides a `PROJECT_CONTEXT.md` (mission, tech stack, hard
   rules), read it now. The whole pipeline relies on it.
3. If the request references a ticket file (e.g. `kanban/<id>.md`), open it
   and read the frontmatter (`blocked_by`, `labels`, `state`) and body.
4. Verify any blockers are resolved. If a blocker is still open, write a short
   `**Blocked**` note to `$ARTIFACTS_DIR/triage.md` and stop — the workflow
   should not advance.
5. If the request is under-specified (no acceptance criteria, ambiguous scope),
   write `**Blocked: missing inputs**` listing what is missing, and stop.
6. Otherwise, write the green-light triage note to `$ARTIFACTS_DIR/triage.md`
   with the schema below.

## Audience and writing style

Symphony's kanban is read by **non-developers as well as developers** (PMs /
기획자 included). Every artefact must let a non-dev grasp "what changed, why,
and how" in ~30 seconds. Lead every section (except the one-line Triage) with:

```
**무엇**: <한 줄, 비-개발자도 이해 가능한 한국어 — or your project's lingua franca>
**왜**: <한 줄, 사용자/시스템에 어떤 가치/위험이 있는지>
**As-Is → To-Be**:
- As-Is: <한 줄, 이 단계 시작 전 상태>
- To-Be: <한 줄, 이 단계 종료 후 상태>
```

If your project is non-Korean, use the same shape in English (`**What**`,
`**Why**`, `**As-Is → To-Be**`). What matters is the brevity and the
non-developer audience.

## Output schema (write to `$ARTIFACTS_DIR/triage.md`)

```markdown
# Triage

**Verdict**: actionable | blocked

**Identifier**: <ticket id or short slug derived from the request>

**One-liner**: <one sentence — what this work delivers>

**Inputs available**:
- description: yes/no
- acceptance criteria: yes/no
- blockers resolved: yes/no/n-a

**Routing**: Explore | Blocked

**Notes** (only if blocked): <missing inputs OR open blocker IDs>
```

Hard rule: do not append plan options, do not write code. The Explore stage
owns those.
