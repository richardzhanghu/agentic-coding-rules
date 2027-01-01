---
name: using-agentic-coding-rules
description: Routes agent work to the agentic-coding-rules rulebook and its procedural skills. Use when starting or resuming a session in a project seeded from agentic-coding-rules, when deciding which rule or workflow applies to a task, or when an agent needs the session bootstrap or closeout protocol. Meta-skill that governs discovery of the other skills in this pack.
---

# Using Agentic Coding Rules

> **Derived view.** The canonical rulebook is `docs/agentic-coding-rules.md`. This skill routes to it and to the procedural skills in this pack; it never restates rule text (C3 — one source of truth).

## Overview

Agentic Coding Rules is a constitution, not a cookbook: always-on operating principles (C1–C7), architecture priorities and failure modes (R1–R4), a contract-first generation loop (R3), working-memory rules (Part L), and a multi-agent layer (Part M). This meta-skill helps an agent find the right rule or skill for the task and engage the session protocol.

## Canonical sources

- Rulebook (authoritative): `docs/agentic-coding-rules.md`
- Project rulebook (boundaries, style): `docs/architecture.md`
- Working memory: `session_log.md`, `implementation_plan.md`
- Rule provenance & promotion: `docs/rule-provenance.md`
- Session entry point: `AGENTS.md`

## When to Use

- Starting or resuming a session in a seeded project.
- Deciding which rule, skill, or protocol applies to a task.
- About to implement, review, or close out work.

**When NOT to use:** projects not seeded from agentic-coding-rules; one-off scripts where the ruleset has not been adopted.

## Routing

| Situation | Go to |
|---|---|
| Session start / context re-establishment | `bootstrap-protocol` skill (L5) |
| Implementing a unit of semantic code | `generation-loop` skill (R3) |
| Finishing a session / recording state | `closeout-checkpoint` skill (L4) |
| Observed durable, agnostic friction | `rule-capture` skill (provenance Phase 1) |
| Autonomous / multi-agent work near a risk trigger | `escalation-triggers` skill (M8) |
| Any rule's exact text | `docs/agentic-coding-rules.md` (canonical) |

## Workflow

1. Read `AGENTS.md` (the thin entry point) and the latest `✅ CHECKPOINT` in `session_log.md`.
2. Identify the task's phase; route via the table above.
3. Follow the targeted skill; cite rule IDs from the rulebook rather than paraphrasing them.
4. Close out with `closeout-checkpoint` (L4 schema).

## Verification

- [ ] Latest checkpoint read; task scoped without reading the whole log (L5).
- [ ] Correct rule/skill identified for the task; rule IDs cited, not paraphrased.
- [ ] Closeout checkpoint written with exactly one next action (L4).

## Anti-rationalization

| Rationalization | Reality |
|---|---|
| "I know the rules, I don't need to re-read them." | Rules drift and context decays; the latest checkpoint and the canonical rulebook are the source, not memory. |
| "I'll paraphrase the rule from memory." | Paraphrase is drift. Cite the rule ID; load the canonical text when it matters (C3, R2.18). |

## Red Flags

- Bootstrapping by reading the whole log or whole codebase (violates L5).
- Paraphrasing rules instead of citing the canonical rulebook.
- Declaring work done without a closeout checkpoint.

## See Also

- `bootstrap-protocol`, `generation-loop`, `closeout-checkpoint`, `rule-capture`, `escalation-triggers`.