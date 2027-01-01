---
name: closeout-checkpoint
description: Writes the end-of-session checkpoint using the L4 schema — intent, work state, what changed, verification (including negative claims), exactly one next action, decisions/deferrals with revisit conditions, and drift found. Use when finishing a session or unit of work, handing off, or recording a decision or deferral for the next session.
---

# Closeout Checkpoint (L4)

> **Derived view.** Canonical rules: `docs/agentic-coding-rules.md` Part L — L4 (checkpoint schema), with L1 (record what code can't tell you), L3 (append-only), L8 (deferrals with revisit condition), L10 (drift is a finding). This skill operationalizes closeout; it cites rule IDs and does not restate them (C3).

## Overview

The checkpoint is working memory for the next session and next week's human — not a record of the diff. It records what the repo cannot re-derive: intent, decisions, verification, deliberate omissions, and what comes next.

## Canonical rule

`docs/agentic-coding-rules.md` Part L — L4 (the eight-field schema), L1, L3, L8, L9, L10.

## When to Use

- Finishing a session or a coherent unit of work.
- Handing off to another agent or human.
- Making a decision or deferral that the next session must honor.

**When NOT to use:** mid-unit work with no coherent state to record; purely mechanical changes with no decision, deferral, or drift.

## Workflow

Append one entry (newest first) to `session_log.md` with the L4 fields:

1. **Header** — date + one-line summary.
2. **Intent** — what this session set out to achieve.
3. **Work state** — branch/commit/version + integration status.
4. **What changed** — per-unit specifics with pointers, not narration.
5. **Verification** — gates run, what passed, and what deliberately did **not** change (negative claims).
6. **Next actions** — exactly **one** concrete next action (or "nothing pending"); blockers stated.
7. **Decisions & deferrals** — what was decided; what was deferred *with a revisit condition*.
8. **Drift found** — any doc-vs-code or rule-vs-practice contradiction (L10).

## Verification

- [ ] Every line answers "could this be re-derived from the repo?" — if yes, cut or link (L1).
- [ ] History appended, never rewritten (L3).
- [ ] Exactly one concrete next action (L4).
- [ ] Every deferral has a revisit condition (L8).
- [ ] A cold reader can answer: state, verified, next — from the newest entry alone (L9).
- [ ] Drift logged, not silently patched (L10).

## Anti-rationalization

| Rationalization | Reality |
|---|---|
| "The diff tells the story." | L1: the diff is re-derivable. The checkpoint exists for intent, decisions, and what was *not* done. |
| "I'll fix the old entry instead of adding one." | L3: history is append-only; corrections are new entries. Rewriting corrupts the record. |
| "I'll note 'follow up later' without a condition." | L8: a TODO without a revisit condition is a TODO that will be forgotten. |

## Red Flags

- Checkpoint that narrates file lists or diff stats.
- Multiple "next actions" or none.
- A deferral with no revisit condition.
- Drift silently patched instead of logged.

## See Also

- `bootstrap-protocol` (reads what you write), `rule-capture` (durable friction → candidate), `escalation-triggers` (record state before stopping).