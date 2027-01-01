---
name: bootstrap-protocol
description: Re-establishes project context at session start within a bounded budget — latest checkpoint, touched state sections, and the task's contracts. Use when starting a new session, resuming after time away, switching tasks, or when context re-establishment risks consuming too much of the working window.
---

# Bootstrap Protocol (L5)

> **Derived view.** Canonical rule: `docs/agentic-coding-rules.md` Part L, L5 (and L1–L4 for the working-memory model). This skill operationalizes session-start context loading; it cites rule IDs and does not restate them (C3).

## Overview

Every session resumes with amnesia and a small window. Bootstrap reads in a fixed order and stops as soon as the task is scoped, keeping re-establishment within ≲10–15% of the working window. Never bootstrap by reading the whole log or the whole codebase.

## Canonical rule

`docs/agentic-coding-rules.md` Part L — L5 (bootstrap protocol + budget), supported by L1 (record what code can't tell you), L2 (state vs history), L9 (human resumption surface).

## When to Use

- Starting a new session or resuming after time away.
- Switching between major tasks in a seeded project.
- Agent output quality is declining or context feels stale.

**When NOT to use:** projects not seeded from agentic-coding-rules; tasks scoped entirely within a single file already in context.

## Workflow

1. Read the **latest `✅ CHECKPOINT`** in `session_log.md` (the resumption surface).
2. Read only the **current-state sections** the task touches (README / `docs/architecture.md`).
3. Read the **task's contracts** — relevant interface defs / contract cards + known gaps + decision records.
4. **Stop** as soon as the task is scoped. State the starting state in ≤5 sentences without opening code.

## Verification

- [ ] Latest checkpoint read first (L5).
- [ ] Only task-relevant state sections loaded — not the whole log/codebase.
- [ ] Can state the task's starting state in ≤5 sentences (L5 check).
- [ ] Re-establishment stayed within ≲10–15% of the working window.

## Anti-rationalization

| Rationalization | Reality |
|---|---|
| "I'll read the whole log to be safe." | L5: the log is budgeted. Reading it all breaches the window and buries the signal. |
| "More context can't hurt." | L5/M7: over-provisioning wastes tokens and buries signal. Load the minimum that scopes the task. |

## Red Flags

- Reading the entire session log or codebase at session start.
- Re-establishment exceeding the budget (log too bloated → compact per L6).
- Starting work without stating the task's starting state.

## See Also

- `closeout-checkpoint` (write what bootstrap reads), `generation-loop` (then implement), `using-agentic-coding-rules` (routing).