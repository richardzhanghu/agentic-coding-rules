---
name: escalation-triggers
description: Stops autonomous work and escalates when bounded-autonomy triggers fire — a contract another agent depends on would change, a fix would cross an ownership boundary, intent is materially ambiguous, a budget is exceeded, or an action is irreversible/security-relevant/data-loss-risking. Use when operating autonomously or in multi-agent mode, or before any irreversible or security-relevant action.
---

# Escalation Triggers (M8)

> **Derived view.** Canonical rules: `docs/agentic-coding-rules.md` Part M — M8 (bounded autonomy + escalation triggers), with M2 (ownership boundaries), M6 (single source of truth), M11 (escalation writes state). This skill operationalizes the "brake"; it cites rule IDs and does not restate them (C3).

## Overview

"Full-send it" means **bounded** autonomy, not unbounded. M8 lists the triggers that force a stop, a state record, and escalation to a human or orchestrator. These triggers are the brake on parallelism; unbounded autonomy without them is the primary risk.

## Canonical rule

`docs/agentic-coding-rules.md` Part M — M8 (triggers), M2, M6, M11.

## When to Use

- Running autonomously (`/build auto`, `/loop`, multi-agent dispatch).
- Before any irreversible, security-relevant, or data-loss-risking action.
- When a change would touch a contract another agent depends on.

**When NOT to use:** single-agent, human-in-the-loop work where the user is the escalation path and is present.

## Triggers (stop and escalate when any fire)

- A change would alter a **contract another agent depends on**.
- An integration test fails and the **fix would cross an ownership boundary** (M2).
- **Intent is ambiguous** and two reasonable interpretations diverge materially.
- A **cost, time, or resource budget** is exceeded (M9).
- An action is **irreversible, security-relevant, or data-loss-risking**.

## Workflow

1. Detect a trigger before acting.
2. **Record state to the ledger / session log first** (M11) — so the human/orchestrator resumes from the breakpoint, not zero.
3. Stop and escalate to the human (or orchestrator for re-planning).
4. Do not silently proceed, and do not silently relax a constraint to unblock.

## Verification

- [ ] Each trigger checked before irreversible/autonomous action.
- [ ] State recorded to the ledger/log before stopping (M11).
- [ ] Escalation surfaced to a human/orchestrator, not guessed through.
- [ ] No constraint or threshold silently relaxed to proceed.

## Anti-rationalization

| Rationalization | Reality |
|---|---|
| "I can fix the boundary-crossing bug quickly." | M2/M8: a fix crossing an ownership boundary is a stop-and-escalate trigger, not a quick fix. |
| "The intent is clear enough." | M8: if two reasonable interpretations diverge materially, that is ambiguity — escalate. |
| "I'll just lower the threshold to get green." | M8/C2: relaxing a constraint to unblock is a violation; exceptions need an owner and a date. |
| "I'll proceed and note it later." | M11: escalation writes state *before* stopping; later notes lose the breakpoint. |

## Red Flags

- Irreversible or security-relevant action taken without a trigger check.
- Autonomous run continuing after a budget breach.
- State not recorded before escalating.
- A constraint silently relaxed instead of escalated.

## See Also

- `closeout-checkpoint` (record state), `generation-loop` (the bounded work), `using-agentic-coding-rules` (routing).