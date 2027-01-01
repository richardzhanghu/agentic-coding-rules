# Agentic Coding Rules — Canonical Rulebook

> **Provenance.** Derived from the `ai_backtesting` project's rulebook (2026‑12‑31); per‑rule
> origins in `docs/rule-provenance.md`. This body carries zero project references (rule C3:
> one canonical copy — the provenance index is the only place history touches the rules).
>
> **2027-01-01 revision:** Added R1.6 (design-pattern naming in comments; references centralised in `LITERATURE.md`) — author-directive guidance, promoted directly (pipeline bypassed per maintainer).
>
> **How to use this document.** This is the shared baseline for every agent session in any
> project seeded from this repository. Load **Tier 1 (Core)** always; it is deliberately
> short. Load **Tier 2 (Reference)**, **Part L (Working Memory)** and **Part M (Multi‑Agent)**
> on demand, when the task touches the relevant area — do not hold the whole document in
> context. These rules are language‑, framework‑ and project‑agnostic; your project's concrete
> instantiations live in its own `docs/architecture.md` and `README.md`. If this document ever
> conflicts with the code, **the code is truth and the document is a bug** — report the drift,
> do not silently follow the stale rule.

---

## TIER 1 — CORE (always loaded)

**C1. Order decisions by cost‑to‑reverse, not by effort.**
Do the structural, expensive‑to‑undo decisions first; the local, cheap‑to‑redo decisions
last. A decision that forces multi‑file rework if wrong outranks one that is a leaf edit if
wrong. When unsure which a decision is, ask: *"If I get this wrong, how many other decisions
must be redone?"*

**C2. Enforce, don't trust.**
Any rule that is expensive to get wrong must be backed by a mechanical check — test, CI gate,
type‑checker or linter. Prose‑only rules decay across sessions. If a rule has no enforcement
yet, **label it explicitly** ("proposed, not enforced") so no one assumes a guarantee that
doesn't exist.

**C3. One owner per behaviour; one source of truth per fact.**
Each piece of knowledge lives in exactly one place. Other code *references* it; it never
duplicates it. Duplication is drift waiting to happen. If you find yourself copying logic,
config or a constant, stop and find the owner instead.

**C4. Atomic, revertable increments.**
Generate, verify and commit in small units. Each unit must be independently attributable (a
failure points at one change) and cleanly revertable. **Never batch semantic logic.** Batch
only mechanical, low‑coupling output (see R3.4).

**C5. Determinism and reproducibility.**
Seed all randomness; inject time, environment and I/O rather than reading them implicitly.
Builds and tests must be reproducible. Assume **no human safety net** catches subtle
non‑determinism — this is load‑bearing in multi‑agent and "full‑send" modes especially.

**C6. Write for the amnesiac reader.**
Every future reader — agent or human — starts with amnesia and a small context window.
Architecture must be reconstructible from a small corpus. Record the *why* next to the *what*,
and keep a machine‑readable state of what exists and what is done (Part L).

**C7. Boundary semantics are part of the contract.**
Every function and module defines its behaviour for empty / zero / first / last / error
inputs. **An edge case that is not specified is an edge case that is not handled.** Specify
the edges before implementing.

### R1. Architecture priorities — in order

Apply in this sequence. The order follows C1: each step constrains the ones below it, and
each is progressively cheaper to reverse.

**R1.1 — Separation of concerns (boundaries).**
Before writing code, decide *which module owns each responsibility* and write it down as a
table: module → owns → explicitly must‑not‑own. A change that requires editing two modules for
one reason is a signal the boundary is wrong.
*Check:* every behaviour has exactly one owning module; no module owns two unrelated concerns.

**R1.2 — Protocols and interfaces (seams, dependency direction, vendor quarantine).**
Depend on contracts (interfaces, types, schemas), never on concrete vendors, libraries or
frameworks. Anything that changes often — external services, feeds, SDKs, storage engines —
sits behind a boundary it owns; the rest of the code depends on the boundary, not the vendor.
Dependencies point **from concrete toward abstract, never the reverse**. A lower layer knows
nothing about a higher one.
*Check:* swapping the external provider is a config change or a rewrite of exactly one module;
no module below a seam imports one above it; no vendor URL/key/type appears outside its owning
adapter.

**R1.3 — Monolith decomposition and DRY.**
Split large blocks *along the boundaries you defined in R1.1*, never before them. Enforce one
implementation per behaviour; shared helpers are imported from their owner, never
re‑implemented. Splitting a monolith before boundaries are set means splitting in the wrong
place.
*Check:* no two modules contain independent copies of the same logic; a shared helper has
exactly one definition.

**R1.4 — Decouple variables (classify every literal first).**
Externalise tunable values (thresholds, windows, rates, feature flags). **But classify each
hard‑coded literal before extracting it:** is it a *tunable parameter* (→ externalise here),
or does it *encode policy / duplicate knowledge owned elsewhere* (→ it is a
separation‑of‑concerns violation in disguise; fix it at R1.1 instead)? Extracting a policy
literal into a constant hides the boundary violation.
*Check:* no magic value without a name and an owner; no literal that encodes another module's
knowledge.

**R1.5 — Readability (constant) and design patterns (emerge last).**
Readability is **not a final step** — it is a constraint on every step above. You cannot
refactor, and an agent cannot operate on, unreadable code. Keep units small and
single‑concept; document the *rule*, not the *mechanism*. **Formal design patterns are applied
last, and only where settled structure demands them.** Reaching for a pattern before the
structure is stable is premature abstraction.
*Check:* a newcomer reads top‑down and understands *what* before *how*; no pattern exists that
no caller or structure justifies.

**R1.6 — Name non-self-evident design patterns in comments.**
When code applies a recognized design pattern whose presence or intent is not evident from the code, add a brief comment giving the pattern's canonical name (e.g. `// Strategy`, `// Decorator`, `// Factory`). **No literature citation in the comment** — keep it to the name; full references live in `LITERATURE.md` (repo root). Naming a pattern records shared design vocabulary; it is not "documenting the mechanism" (R1.5) — do not expand into step-by-step description. **Never include page references**, in comments or in citations — agents cannot reliably recall them; cite at book level.
*Check:* every non-self-evident pattern carries a one-word name comment; no comment carries a citation or page number.

### R2. Classic failure modes — watch‑list

Scan for these during design and review. Each is a known, expensive‑to‑reverse trap.

**Abstraction failures**

- **R2.1 Wrong / speculative abstraction.** An abstraction unifying things that merely look
  similar but will diverge costs more than the duplication it removed. *Rule of three:* don't
  abstract until a third real case exists. No hook, parameter or base class without a caller.
- **R2.2 Leaky abstraction.** The interface forces callers to know the implementation. Plug
  leaks at the boundary (translate errors, hide vendor types).
- **R2.3 Primitive obsession.** Raw strings/tuples/dicts crossing seams so every caller
  re‑parses. Introduce a named domain type at the boundary.

**Coupling failures**

- **R2.4 Common coupling.** Two modules sharing a global constant → silent drift when one is
  edited. Give each constant one owner (R1.3).
- **R2.5 Circular / cyclic dependency.** Two modules that cannot be understood or tested
  separately. Break the cycle by inverting a dependency toward the abstract (R1.2).
- **R2.6 Shotgun surgery.** One requirement change scattered across many files. Consolidate
  behind rules‑as‑data or a single owner so a change is one edit.
- **R2.7 Hidden global state / import‑time side effects.** Config or state read once at load
  and snapshotted, so later overrides silently do nothing. Inject, or provide a reload‑safe
  accessor.
- **R2.8 Temporal coupling.** "You must call A before B" hidden in ordering, or a data/code
  coupling that isn't obvious. Write it down where it can be checked.

**Structure failures**

- **R2.9 God module / utility mania.** A `utils`/`helpers` bucket that keeps growing. Give
  each helper a domain owner.
- **R2.10 Copy‑paste drift.** Duplicated logic that diverges. This is the single most common
  agentic failure — see R3.
- **R2.11 SRP at the wrong granularity.** Single responsibility means *one reason to change*,
  not "one function per idea." Over‑splitting pays an indirection tax; a function called from
  one place that names no concept is over‑split.
- **R2.12 Switch/flag proliferation.** If‑chains on type or name. Replace with a table or
  polymorphism.
- **R2.13 Premature distribution / packaging.** Splitting into services or deep package
  hierarchies before boundaries are proven. Stay flat until tests prove the seam.

**Dynamics failures**

- **R2.14 Boundary semantics.** Empty/zero/first/last/error unhandled (C7).
- **R2.15 Hidden dynamic inputs.** Time, randomness, environment read implicitly. Inject and
  seed them (C5). For time‑series/financial logic, also guard as‑of correctness and look‑ahead
  bias.
- **R2.16 Interface churn.** Adding fields to a shared contract is a portability cost. Prefer
  additive, expand‑then‑contract changes; smallest viable v1.
- **R2.17 Accidental complexity / abstraction tax.** Every indirection has a cost. Count it;
  don't add a layer without a caller that needs it.
- **R2.18 Doc/code drift.** Documentation that contradicts the code. Treat docs with the same
  enforcement as code (see C2 and M4).

### R3. The code generation loop

Run this loop for every unit of **semantic** code. It is ordered cheapest‑gate‑first and pins
intent before it can be lost.

**R3.1 — Pin the contract first.**
Before implementing, extract from the design doc *while it is in context*: the signature **and**
the edge‑case / invariant assertions. Optionally write a **contract card** — a few lines:
signature, precondition, postcondition, the edge cases, and the design‑doc line it implements.
The contract is what "intent adherence" is checked against; it makes adherence **mechanical,
not a judgment call**.

**R3.2 — Generate the minimal implementation.**
Implement only what the contract requires. No speculative branches, no unused parameters.

**R3.3 — Run the gates, cheapest first.**

1. **Runnability gate:** the cheapest available check for your language (compile, type‑check,
   parse, import, or load). Instant; catches syntax before anything else.
2. **Targeted gate:** run only the test(s) for this unit. Milliseconds; catches logic.

*Intent adherence is satisfied by the targeted test passing — there is no separate judgment
step.*

**R3.4 — Batch the mechanical, iterate the semantic.**
Declarative, low‑coupling output (config tables, route lists, boilerplate, schemas) may be
generated in batch — the contract is obvious and errors are cheap and visible. **Logic with
branches, edges or coupling is always generated one unit at a time.** Batching semantic logic
recreates the truncation and edge‑glossing failure.

**R3.5 — Commit only when green; the commit is a recovery checkpoint.**
Commit each unit only after its gates pass. The commit message + diff is a compact, lossless
record of what was done and why — your recovery mechanism if context is lost.

**R3.6 — Tier the verification; cheapest sufficient gate per step.**
Run the targeted test per unit; run the **full suite at commit/merge/integration boundaries**,
not per unit. As the suite grows (slow cases, integration tests), this keeps the per‑unit loop
cheap.

**R3.7 — Prefer invariants for domain logic.**
For logic with mathematical or accounting structure, one **invariant** assertion (a property
that must always hold) pins intent more durably than several example assertions, because
invariants survive refactoring.

### R4. Agent‑specific failure modes

These are how *agents specifically* trigger the classics above. Guard against them explicitly.

| Agent tendency | Failure mode | Countermeasure |
|---|---|---|
| Invents interfaces/params with no callers | R2.1 speculative generality | Rule of three; no hook without a caller |
| Copies logic instead of moving it | R2.10 copy‑paste drift | C3 one owner; R1.3 import, don't reimplement |
| Scatters one change across files | R2.6 shotgun surgery | R2.6 rules‑as‑data; single owner |
| Glosses over empty/zero/first/last edges | R2.14 boundary semantics | C7; R3.1 contract pins the edges |
| Hard‑codes literals that encode policy | R1.4 disguised SoC violation | Classify literal before extracting |
| Trusts the doc over the code | R2.18 doc/code drift | Code is truth; report drift; enforce docs (M4) |
| Ignores dependency direction | R2.5 cycles / axis violation | R1.2; enforce with a dependency‑direction check |

**Anti‑rationalization — excuses agents use to skip R1–R3, and why each is wrong** *(reference;
load on demand — not part of the always‑loaded Tier 1 core)*.

| Rationalization | Reality |
|---|---|
| "This is simple — I don't need to pin the contract first." | R3.1/C7: simple units are where undocumented edges hide. The contract is two lines; the rework is two files. |
| "I'll copy the existing loop/function and adapt it." | R2.10/C3: copying is the single most common agentic failure — the copy drifts silently until something imports it. Import the owner; never reimplement. |
| "That edge case probably won't happen." | C7: an edge case that is not specified is an edge case that is not handled. Specify it or it ships broken. |
| "I'll abstract this now so it's ready for future use." | R2.1: rule of three — no hook, parameter, or base class without a caller. Speculative generality costs more than the duplication it removes. |
| "Tests can come later, once it works." | R3.3/R3.5: the targeted test *is* the intent‑adherence gate; without it you are guessing. Commit only when green. |
| "The docs say X, so I'll trust them." | R2.18/L10: code is truth, docs are a bug. Verify against the code; report drift — never silently follow a stale claim. |
| "I'll extract this literal into a constant." | R1.4: classify first — if the literal encodes policy owned elsewhere, extracting it hides a boundary violation. |
| "More context is safer — I'll load the whole repo." | L5/M7: re‑establishment is ≲10–15% of the window; over‑provisioning buries the signal. |
| "I'll just quietly fix that wrong doc." | L10: drift is a first‑class finding; a silent doc fix hides the next occurrence. Log it. |
| "This change touches a few files — no big deal." | R2.6: shotgun surgery. Consolidate behind a single owner so a change is one edit. |

## PART L — WORKING MEMORY (changelog and session‑continuity rules)

> **Purpose.** Two pressures, one mechanism. The *agent* resumes with amnesia and a small
> window; the *human* resumes a week later having forgotten everything. The changelog is not
> documentation *about* the code — it is **working memory for the next session and next
> week's human**, written for resumption, not for record‑keeping. Part L applies in
> single‑agent mode; **M11** extends it to multi‑agent.

**L1. Record what the code cannot tell you.** *(the headline rule)*
Version history tells you *what* changed. The changelog exists to record what is **not**
re‑derivable from the repo: intent, decisions and their rationale, what was verified and how,
what was *deliberately* left undone, and what comes next. Do not log what any tool can
re‑derive (file lists, diff stats, line counts) — point at it instead.
*Check:* every line of an entry answers *"could this be re‑derived from the repo?"* If yes,
cut it or link it.

**L2. Two documents, two lifecycles.**
Separate **current state** (small, edited in place, always true "now": status tables, module
map, known limitations) from **history** (append‑only, dated, never rewritten: the
session/checkpoint log). Confusing them is the root cause of stale docs — editing history
corrupts the record; not editing state lets it lie.
*Check:* the state doc contains no dated narrative; the log contains no "current" claims that
aren't marked as‑of.

**L3. History is append‑only; corrections are new entries.**
Never rewrite or delete a past entry, even when it is wrong. Add a new entry that references
the old one by date and states the correction.
*Check:* a correction cites the entry it corrects; old sections are never edited.

**L4. Checkpoint entry schema (the resumption card).**
Every session writes exactly one entry with these minimum fields:

1. **Header** — date + one‑line summary (human‑skimmable).
2. **Intent** — what this session set out to achieve.
3. **Work state** — where the change lives (branch / commit / version id) and its integration
   status.
4. **What changed** — per‑unit specifics with pointers, not narration.
5. **Verification** — gates run, what passed, **and what deliberately did not change**.
   Negative claims ("no contract moved", "no number moved") are as valuable as positive ones.
6. **Next actions** — exactly **one** concrete next action, or an explicit "nothing pending."
   Blockers stated.
7. **Decisions & deferrals** — what was decided, what was deferred *with a revisit
   condition* (pointer to the decision record).
8. **Drift found** — any doc‑vs‑code or rule‑vs‑practice contradiction discovered (see L10).

*Check:* a reader who has seen nothing else can answer **what state is the work in, what is
verified, what is next.**

**L5. Bootstrap protocol (session start).**
Read in this order and stop as soon as the task is scoped:

1. The **latest checkpoint entry** (the resumption surface).
2. The **current‑state doc** — only the sections the task touches.
3. The task's **contracts** (contract cards / interface defs) plus the relevant known‑gaps
   and decision‑record entries.

Never bootstrap by reading the whole log or the whole codebase. **Budget heuristic:** context
re‑establishment should consume ≲10–15% of the working window; if it doesn't, the log is too
bloated → compact (L6) or narrow the read.
*Check:* you can state the task's starting state in ≤5 sentences without opening code.

**L6. Compaction is mandatory, not optional.**
The log grows; the window doesn't. Keep a **recent window** (latest N checkpoints, e.g. 5, or
~1 week) intact in the main log; move older entries to an archive and replace them with a
**digest** — one short paragraph per period that preserves only the *decisions and deferrals*
(the parts code can't re‑derive; see L1). Compact when the bootstrap budget (L5) is breached,
on a schedule, or at milestone boundaries.
*Check:* main log stays within the bootstrap budget; no decision or deferral is lost in
compaction.

**L7. Numbers and status claims are enforced or marked.**
**Every figure stated in docs is either asserted by a test or not cited at all.** Every claim
that can drift (tool installed? module exists? feature shipped? rule enforced?) carries an
explicit status marker — `exists` / `planned` / `proposed, not enforced` — and, where cheap, a
verification path. An unmarked status claim is a future drift incident; a *stale* marker is a
present one.
*Check:* grep the docs for figures — each is test‑enforced or absent; status words appear only
as markers, and markers are re‑verified when the thing they mark changes.

**L8. Deferrals are recorded with a revisit condition.**
*Recorded, never silently deferred.* Every deferred item has: **what** was deferred, **why**,
and the **trigger condition** for revisiting. A TODO without a condition is a TODO that will
be forgotten. Deferred items live in exactly one place (the backlog / known gaps); log entries
point at it rather than duplicating it (C3 applied to docs).
*Check:* every open backlog item has a revisit condition; every log "follow‑up" either resolves
an item or points to it.

**L9. The human resumption surface.**
The log must be resumable by a human who remembers nothing, in **under a minute, from one
artifact**: the latest checkpoint header + next actions. Write each entry so the first screen
answers *(a)* state of the work, *(b)* what's verified, *(c)* what's next — detail below the
fold. Two audiences, one document: human‑skimmable summary first, machine‑precise specifics
after.
*Check:* a cold reader can say "where we left off and what's next" without opening code or
scrolling past the newest entry.

**L10. Drift is a first‑class finding.**
When bootstrap or closeout finds a contradiction: **code wins for behaviour, log wins for
intent** ("this was deliberate"), and the discrepancy itself is recorded as drift, then fixed
or escalated. Drift found is drift *logged*, not silently patched — a silent doc fix hides the
next occurrence.
*Check:* every doc change that corrects a false claim cites the verification that proved it.

## PART M — MULTI‑AGENT / "FULL‑SEND IT" LAYER

> **Activate only when more than one agent operates on the codebase.** Every Tier‑1 and
> Tier‑2 rule above still applies — multi‑agent does not relax them, it *raises the stakes*.
> The single‑agent rules are the foundation; the rules below are what makes parallelism safe.
> The core reframe: **a contract that pinned intent for one mind is the only shared medium
> between many.** Agents coordinate *through contracts, never through each other's internals.*

**M1. Contracts are the coordination medium.**
Agents do not talk to each other; they communicate only through contracts (interfaces, types,
schemas, tests). Two agents that do not share a contract **will diverge** — this is the
copy‑paste drift failure (R2.10) scaled to the agent level. Therefore R1.2 (design to
protocols, not implementations) generalises from *vendor independence* to *agent
independence*: an agent depends on the contract, never on another agent's internals.

**M2. Ownership boundaries are task boundaries.**
Partition work along the R1.1 separation‑of‑concerns boundaries so parallel agents never edit
the same responsibility. The orchestrator assigns each agent a **disjoint** area with a named
contract. No two agents own the same behaviour. If a task would cross an ownership boundary,
it is split or serialized, not parallelised.

**M3. Maintain a machine‑readable state ledger.**
A single agent can hold the whole picture (barely); a multi‑agent system cannot. Keep an
explicit, maintained artifact: which modules exist, which are done / in‑progress / blocked,
which contracts are stable, which are draft. The orchestrator reads it to decide what to
dispatch; agents write to it on completion. This is the generalized, auditable form of a
session log — it is what makes "full‑send" *reviewable* after the fact.

**M4. Integration gates at combine boundaries.**
An agent's local gates (R3.3) are necessary but **not sufficient** in multi‑agent — agent A's
output is not proven to work with agent B's until combined. Add an **integration gate**:
contract tests across boundaries plus the full suite (R3.6), run whenever agents' work is
merged. Documentation and contract changes are integrated the same way — a doc that drifts
from code is caught here, not discovered later (C2, R2.18).

**M5. Isolation and atomicity per agent.**
Each agent's work is an atomic, revertable unit (C4) on an isolated branch/workspace. If it
fails integration, it is discarded or reverted cleanly without corrupting other agents' work.
No agent holds uncommitted state that another agent depends on.

**M6. Single source of truth under concurrency.**
Extend C3 to concurrent writers: one source of truth per fact (a value, a contract, a
decision). When two agents' work overlaps, resolution is **ownership + merge‑via‑contract +
integration test as arbiter** — never last‑writer‑wins, which is how divergent copies are born.

**M7. Provision minimal relevant context per agent.**
Each agent has a finite window. The orchestrator gives each agent *exactly* what it needs —
its contract card, the module it owns, the relevant ledger entry — never the whole repo.
Over‑provisioning wastes tokens and buries the signal; the contract card (R3.1) is the primary
compaction device. This document's Tier‑1/Tier‑2 split is the same principle applied to the
ruleset itself.

**M8. Bounded autonomy with explicit escalation triggers.**
"Full‑send it" means **bounded** autonomy, not unbounded. An agent must stop, record state to
the ledger, and escalate to a human (or back to the orchestrator for re‑planning) when any of
these fire:

- a change would alter a contract that another agent depends on;
- an integration test fails and the fix would cross an ownership boundary (M2);
- intent is ambiguous and two reasonable interpretations diverge materially;
- a cost, time or resource budget is exceeded;
- an action is irreversible, security‑relevant or data‑loss‑risking.

Unbounded autonomy without these triggers is the primary risk of "full‑send"; these triggers
are the brake.

**M9. Govern cost explicitly.**
Multi‑agent multiplies token spend. Prefer the cheapest sufficient gate (R3.6); avoid redundant
agent work; do not re‑derive intent that a contract already pins (R3.1). The orchestrator
tracks spend against budget and treats M8's budget trigger as a hard stop, not a warning.

**M10. Separate roles (optional, scales with N).**
For small N, roles collapse into the one agent. As N grows, distinguish: **orchestrator**
(partitions, dispatches, integrates, verifies — does *not* implement), **implementer** (one
owned area), **verifier/integrator** (runs M4 gates), **reviewer** (checks C2/R2 compliance and
doc/code drift). The orchestrator's loop is: *plan → dispatch bounded tasks → integrate →
verify → update ledger → repeat.*

**M11. Multi‑agent working memory.** *(extends Part L)*

- **Attributed entries.** Each agent appends its own checkpoint entries; the orchestrator
  appends integration decisions. One source of truth per fact (M6), now spanning agents.
- **Explicit in‑progress state.** A dispatched task has a ledger row showing owner + status
  (`in‑progress` / `blocked` / `done`), so a hand‑off never duplicates or clobbers another
  agent's work.
- **Closeout is the agent‑completion gate.** An agent's work is not "done" — not returned to
  the orchestrator — until its ledger entry and integration status are recorded. Mirror of L6,
  per agent.
- **Escalation writes state.** When an M8 trigger fires, the agent records state to the ledger
  *before* stopping, so the human/orchestrator resumes from the breakpoint, not from zero.
- **Compaction applies to the ledger.** The orchestrator maintains the digest (L6); agents
  never re‑read archived history to re‑derive intent.

---

## QUICK‑REFERENCE CHECKLIST (self‑check before declaring a unit done)

- [ ] Boundaries identified; one owner per behaviour (R1.1, C3)
- [ ] Dependencies point concrete → abstract; no vendor leak; no cycle (R1.2, R2.5)
- [ ] No duplicated logic or constant (R1.3, R2.4, R2.10)
- [ ] Every hard‑coded literal classified: tunable → externalised; policy → boundary fixed
      (R1.4)
- [ ] Non-self-evident design patterns are named in a brief comment (R1.6); no citation or page number in comments — references live in `LITERATURE.md`
- [ ] Contract pinned *before* implementation; edges specified (R3.1, C7)
- [ ] Runnability gate passed, then targeted test passed (R3.3)
- [ ] Semantic logic generated one unit at a time; only mechanical output batched (R3.4)
- [ ] Committed only when green; message + diff usable as recovery (R3.5, C4)
- [ ] Expensive rules backed by a mechanical check, or explicitly labelled unenforced (C2)
- [ ] Closeout entry written with the L4 schema, ending in exactly one concrete next action
- [ ] Current‑state doc updated; no unmarked status claims (L2, L7)
- [ ] Every deferral has a revisit condition; backlog is the single home (L8)
- [ ] Drift found is logged, not silently patched (L10)
- [ ] Entry records what the code cannot tell you — intent, decisions, verification, deliberate
      omissions (L1)
- [ ] *(Multi‑agent)* work confined to my ownership boundary; ledger updated; integration gate
      queued; escalation triggers checked (M2, M3, M4, M8, M11)
