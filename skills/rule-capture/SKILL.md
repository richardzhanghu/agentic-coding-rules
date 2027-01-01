---
name: rule-capture
description: Captures durable, agnostic, global friction as a RULE-CANDIDATE in implementation_plan.md for later promotion into the rulebook. Use when an agent observes a recurring failure that a rule could prevent, or when doc/code drift or a repeated mistake suggests a missing or wrong rule.
---

# Rule Capture (Provenance Phase 1)

> **Derived view.** Canonical process: `docs/rule-provenance.md` → "How a rule gets made: capture → gate → promote." This skill operationalizes Phase 1 (capture); it cites the pipeline and does not restate it (C3). The rulebook body is never edited during a session.

## Overview

Rules are earned, not invented. When friction recurs and is durable/agnostic/global, capture it as a self-contained RULE-CANDIDATE so it can be gated and promoted later. Agents only ever *propose*; the orchestrator/human promotes (M6).

## Canonical process

`docs/rule-provenance.md` — Phase 1 (capture), Phase 2 (the five-criterion gate), Phase 3 (promote), Phase 4 (close the loop).

## When to Use

- The same failure mode recurs across sessions or modules.
- Doc/code drift or a repeated agent mistake suggests a missing rule.
- A rule you followed was wrong, incomplete, or unenforceable.

**When NOT to use:** one-off project quirks, library/API facts, or anything project-specific (route those per the provenance routing table — not the canonical rulebook).

## Workflow

1. Add a tagged entry to `implementation_plan.md`:

   ```
   ### RULE-CANDIDATE (date) — <one-line title>

   Friction:     what happened, concretely (1–3 sentences)
   Evidence:     project + session_log anchor (quote + commit) + date
   Proposed:     new rule / adjust Rn / supersede Rn — exact proposed text
   Tier check:   global + language-agnostic?  (else route per the table)
   Durability:   recurs in ≥2 future projects?  (rule of three)
   Status:       candidate → promoted Rn @ date / rejected / parked (revisit condition)
   ```

2. Do **not** edit the rulebook body. Promotion happens in the canonical repo at a milestone (Phase 3).
3. If the candidate contradicts an existing rule, propose adjust/supersede — never delete (L3).

## Verification

- [ ] Entry is self-contained (copyable into the canonical repo later).
- [ ] Friction + evidence + proposed text + tier/durability checks all present.
- [ ] Rulebook body untouched (only a candidate captured).
- [ ] `grep -rn 'RULE-CANDIDATE'` finds it.

## Anti-rationalization

| Rationalization | Reality |
|---|---|
| "I'll just add the rule to the rulebook now." | The rulebook is edited only at promotion (Phase 3). Inline edits bypass the gate and the provenance audit. |
| "This is obviously a rule, no need to capture." | The gate exists to reject one-offs and project-specific facts. Capture, then gate. |
| "I'll remember to promote it later." | L8: an uncaptured deferral is forgotten. The candidate entry is the memory. |

## Red Flags

- Rulebook edited during a session.
- Candidate with no evidence anchor or no proposed text.
- Project-specific fact proposed as a global rule.
- Contradiction with an existing rule resolved by deletion.

## See Also

- `closeout-checkpoint` (record the capture), `using-agentic-coding-rules` (routing), `docs/rule-provenance.md` (full pipeline).