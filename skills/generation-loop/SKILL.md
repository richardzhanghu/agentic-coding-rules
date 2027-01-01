---
name: generation-loop
description: Runs the contract-first code generation loop — pin the contract, generate the minimal implementation, verify cheapest-gate-first, commit only when green. Use when implementing any unit of semantic code, when about to batch-generate logic, or when tempted to write implementation before the contract and edge cases are pinned.
---

# Generation Loop (R3)

> **Derived view.** Canonical rule text: `docs/agentic-coding-rules.md` §R3 (R3.1–R3.7). This skill operationalizes it per session unit and adds trigger/verification scaffolding; it cites rule IDs and does not restate the rules (C3).

## Overview

Semantic code is generated one unit at a time through a cheapest-gate-first loop that pins intent before it can be lost. Mechanical, low-coupling output may be batched; logic with branches, edges, or coupling never is.

## Canonical rule

`docs/agentic-coding-rules.md` §R3 — R3.1 (pin contract), R3.2 (minimal impl), R3.3 (gates cheapest first), R3.4 (batch mechanical only), R3.5 (commit when green), R3.6 (tier verification), R3.7 (prefer invariants).

## When to Use

- Implementing any unit of **semantic** code.
- About to generate a batch of logic, config, or boilerplate.
- Resuming a task where the contract may have fallen out of context.

**When NOT to use:** purely mechanical, low-coupling output (config tables, route lists, boilerplate, schemas) may be batched per R3.4 without the per-unit loop.

## Workflow

For each semantic unit:

1. **Pin the contract (R3.1).** Extract signature + edge/invariant assertions from the design doc while it is in context; optionally write a contract card.
2. **Generate minimally (R3.2).** Implement only what the contract requires — no speculative branches, no unused parameters.
3. **Run gates, cheapest first (R3.3).** Runnability gate (compile/import/type-check), then the targeted test. Intent adherence = targeted test passing.
4. **Commit only when green (R3.5).** The commit + diff is the recovery checkpoint.
5. **Tier verification (R3.6).** Targeted test per unit; full suite at commit/merge boundaries.

## Verification

- [ ] Contract (signature + edges/invariants) pinned before implementation (R3.1).
- [ ] No speculative branches or unused parameters (R3.2).
- [ ] Runnability gate passed, then targeted test passed (R3.3).
- [ ] Committed only when green; message usable as recovery (R3.5).
- [ ] Semantic logic not batched; only mechanical output batched (R3.4).

## Anti-rationalization

| Rationalization | Reality |
|---|---|
| "It's simple, I'll skip the contract." | R3.1/C7: simple units hide undocumented edges. The contract is cheap; the rework is not. |
| "I'll batch this logic, it's faster." | R3.4: batching semantic logic recreates truncation and edge-glossing. Batch only mechanical output. |
| "I'll commit now and fix tests later." | R3.5: an ungreened commit is not a recovery checkpoint; it's a trap. |

## Red Flags

- Implementation written before the contract/edges are pinned.
- More than ~100 lines of logic without a targeted test.
- Semantic logic generated in a single batch.
- Commit with failing or unrun gates.

## See Also

- `bootstrap-protocol` (establish context first), `closeout-checkpoint` (record the unit), `escalation-triggers` (stop on risk).