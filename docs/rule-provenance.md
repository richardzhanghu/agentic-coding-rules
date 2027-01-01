# Rule Provenance — where each rule came from, and how new ones get made

> **Purpose.** The audit trail of the rulebook (`docs/agentic-coding-rules.md`): for every
> rule, the incident or reasoning that produced it, with a verifiable anchor. The rulebook
> body stays clean because agents load it every session; provenance lives here because
> humans read it and agents never do (rule L5's budget applied to the rulebook itself).
>
> **Citation policy (rule L10).** Anchors are *quotes*, not line numbers: line numbers
> drift, quoted text does not. Line numbers below are "as of 2026-12-31" and are
> best-effort pointers; when they disagree with the quotes, the quotes win.
>
> **Safe backwards application.** This file is purely additive: it adds no rule, changes
> no rule text, and rewrites no history (rule L3). Applying this ruleset to an existing
> project means adding files like this one and pointing at them — never editing what came
> before. That is the proof that the seed is safe to apply backwards, not just to empty
> slates.

---

## How a rule gets made: capture → gate → promote

```
PROJECT (friction, live)                    CANONICAL REPO (deliberate, batched)
──────────────────────                      ─────────────────────────────────────
1. CAPTURE ── RULE-CANDIDATE ──►            2. GATE ── durable? agnostic? global?
   tagged entry in implementation_plan.md       │
                                                ├─ no  → route elsewhere (table below)
                                                └─ yes → 3. PROMOTE
                                                             ├─ rulebook body (clean)
                                                             ├─ provenance index (row)
                                                             ├─ decision + checkpoint
                                                             └─ regenerate seed + bump header
4. CLOSE LOOP ◄── "promoted → Rn" ──         (back-pointer in the project)
```

### Phase 1 — Capture (in the project, at friction time)

A tagged entry in the project's `implementation_plan.md`, self-contained so it can be
copied into the canonical repo later. No new file, no rulebook bloat —
`grep -rn 'RULE-CANDIDATE'` finds them all:

```
### RULE-CANDIDATE (date) — <one-line title>

Friction:     what happened, concretely (1–3 sentences)
Evidence:     project + session_log anchor (quote + commit) + date
Proposed:     new rule / adjust Rn / supersede Rn — exact proposed text
Tier check:   global + language-agnostic?  (else route per the table)
Durability:   recurs in ≥2 future projects?  (rule of three)
Status:       candidate → promoted Rn @ date / rejected / parked (revisit condition)
```

### Phase 2 — The gate (all five must pass, or it routes elsewhere)

| # | Criterion | Rejects |
|---|---|---|
| 1 | **Durable** — recurs in ≥2 future projects | one-off project quirks |
| 2 | **Agnostic** — a principle, not a library/API fact | "use library X's method Y" |
| 3 | **Global tier** — about *how agents work*, not this project's modules | module-boundary facts |
| 4 | **Enforceable or marked** — has a check, else labelled "proposed, not enforced" | aspirational fiction |
| 5 | **Earns its context cost** — rarely-actionable → case-studies, not rulebook | rulebook bloat |

Routing table:

| Candidate | Destination |
|---|---|
| Durable + agnostic + global | **Canonical rulebook** (full promote) |
| Project-specific | The project's own rulebook (e.g. `docs/architecture.md`) — no canonical change |
| One-off narrative / exhibit | `case-studies/` — portfolio surface, not a rule |
| Contradicts an existing rule | **Adjust/supersede** that rule; provenance records why (L3: never delete) |

### Phase 3 — Promote (in the canonical repo, batched at a milestone)

1. **Rulebook body** — edit in place (current state, rule L2); at most one pointer line;
   superseded text is *never deleted* — its history lives in the index below + the session
   log (rule L3).
2. **This file** — add the row to the index.
3. **Canonical `implementation_plan.md`** — the decision entry (house style: topic, prose,
   comparison table where useful, "Chosen because…").
4. **Canonical `session_log.md`** — a checkpoint (dogfooding Part L: the repo records its
   own evolution).
5. **Regenerate the portable seed**; bump its provenance header (source + date).
6. *(Optional)* add the mechanical check if the rule is enforceable (rule C2).

### Phase 4 — Close the loop (back in the project)

- Flip the RULE-CANDIDATE's `Status:` to **"promoted → Rn @ date"** — a pointer, not a
  copy (rule C3 applied to docs).
- If the rule now constrains the project's code, add its enforcement test there (rule C2).

### Guards

- **Context budget:** rulebook body stays clean; provenance is a separate file; ≤1 pointer
  line per rule (rule L5 applied to the rulebook itself).
- **Multi-agent ownership:** agents in a project only ever *propose* candidates; the
  orchestrator/human promotes (rule M6 — the canonical repo is the single source; agents
  never edit it directly).
- **Seed currency:** a provenance-header bump means the seed is newer than what's deployed;
  projects re-drop or patch on next touch.

---

## Provenance index

Initial adoption rows, recorded 2026-12-31 from the `ai_backtesting` retrofit (committed
there as `a2991e1`, pushed 2026-12-31) — the proof-of-concept that the ruleset applies
safely *backwards* into an existing project, not just to empty slates. Every anchor was
verified by grep against that working tree on that date; the quoted text is the citation.

**Anchor note.** The source project compacted its session log per rule L6 later the same
day: the cited 2026-12-28 entry now lives in its `docs/session_log_archive.md`. The
`session_log.md ~NNN` pointers above are as-of the retrofit commit; per the citation
policy, the quoted text is the authority and commits are stable.

| Rule(s) | Origin | Class | Anchor (as of 2026-12-31) | Lesson |
|---|---|---|---|---|
| C3 · R1.3 · R2.10 | Copied simulation loops diverged: `UnboundLocalError` on `cash`, bar-0 deposit, silent non-accrual for unnamed strategies | incident | `session_log.md` ~384–390, commit `dbc461b` — "raised `UnboundLocalError` on **every** call (`cash` was never assigned)… drifted from the loop still in `strategies.py`" | Duplication is not a style smell; it is a live bug factory with a delayed fuse. Import, never reimplement. |
| R1.4 | Three hard-coded strategy-name literals encoded accrual *policy*; fixed by explicit `accrual_bucket` config | incident | `session_log.md` ~387–389 — "its accrual step matched three hard-coded strategy-name literals so any other strategy silently accrued nothing" | A literal that encodes policy is a separation-of-concerns violation in disguise; classify before extracting. |
| R2.4 | `USE_TRADING_DAYS_FOR_DAILY` defined in both modules; the copy in `strategies.py` was inert | incident | `session_log.md` ~393–394 — "the copy in `strategies.py` had no effect because the engine reads its own globals" | Shared constants need one owner; duplicates silently stop having effect. |
| C3 · R2.4 | Duplicate `colors` dict in `main.py` listed a strategy that does not exist | incident | `session_log.md` ~396–397 — "the duplicate `colors` dict… (which listed a strategy that does not exist)" | Duplicated *data* drifts too — and carries phantom entries. |
| L6 | Session log outgrew the bootstrap budget (~700 lines); compaction policy added | incident | `session_log.md` ~7–12 — "Keep the five most recent checkpoints… older entries move to `docs/session_log_archive.md`" | Working memory needs a compaction policy or it eats the window. |
| L7 | ruff status marker stale: Known Gaps said "proposed, not installed" while ruff was installed, configured, and CI-enforced | incident | `docs/architecture.md` ~386–392, corrected section "Static checking (ruff - installed and CI-enforced)" | Status markers rot without re-verification; enforce or mark (C2/L7). |
| L10 | Docs lied about config: `run_server.py` started uvicorn on port 8000 while every document said 8050; `docs/api.md` documented `GET /api` the app never implemented | incident | `session_log.md` ~398–402 — "starting uvicorn on **port 8000** while every document said 8050" | Docs are claims; unverified claims are future drift incidents. Log drift as a finding, never silently patch it. |
| R3.1 | Design reasoning under context pressure: batch-generated code falls out of context before its tests exist; contract-first pins intent while the design doc is in context | design | `session_log.md` 2026-12-31 rules-package checkpoint — "Pin the contract first — signature + edge/invariant assertions… while it's in context" | The cheapest gate is the one that makes intent-adherence mechanical, not judgmental. |
| R1.6 | Design-pattern naming in comments; references centralised in `LITERATURE.md` | design | maintainer directive (2027-01-01) — pattern-name comments without inline citations; IEEE book-level references, no page numbers | Naming a non-self-evident pattern records shared vocabulary; keep comments terse, references in one place. |

Row template for future promotions:

| Rule(s) | Origin | Class | Anchor | Lesson |
|---|---|---|---|---|
| ⟨Rn⟩ | ⟨incident or design⟩ | incident / design | ⟨file:quote, commit⟩ | ⟨one line⟩ |

---

## Relationship to adopting projects

This repository is the canonical upstream. The rulebook body
(`docs/agentic-coding-rules.md`) is generalized and carries zero project references; the
provenance index above is the only place project history touches the rules.

Adopting projects work as follows:

- **Empty slate:** drop the seed in (see `SETUP.md`); the repo root *is* the archive root.
- **Existing project:** apply the ruleset *backwards* — additively. Add a
  `docs/rule-provenance.md` like the one this repo was seeded from, point `AGENTS.md` at
  it, and write a closeout checkpoint. Never edit existing rule text or history (rule L3).
  The `ai_backtesting` retrofit (2026-12-31, commit `a2991e1`) is the reference example.
- **Contributing a rule back:** capture it as a `RULE-CANDIDATE` in the project's own
  `implementation_plan.md`, pass the Phase 2 gate, then open a proposal against this repo.
  Agents never edit this repo directly (rule M6) — the orchestrator or a human promotes.
