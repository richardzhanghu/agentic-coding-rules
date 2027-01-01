# Architecture — ⟨fill: project name⟩

## Status of This Document

**Precedence.** This file is the project rulebook. It *tightens* the global core
(`docs/agentic-coding-rules.md`); loosening or overriding a global rule requires a
decision‑record entry in `implementation_plan.md` with rationale and a revisit condition
(rule L8 applied to rules). Changes flow through the promotion pipeline documented in
`docs/rule-provenance.md` — this file is edited at promotion time, never inscribed during
a generation session.

**Maintenance.** Current‑state claims here are edited in place and must stay test‑enforced
or carry an explicit status marker (`exists` / `planned` / `proposed, not enforced`) —
rules C2 and L7. Figures that can go stale are either asserted by a test or not cited.

## Table of Contents

- Module Boundaries and the One‑Implementation Rule
- Protocol Independence (Vendor Quarantine)
- The Dependency Direction
- Code Style Conventions
- Known Gaps

## Module Boundaries and the One‑Implementation Rule

⟨fill: the boundaries table — module → owns → explicitly must‑not‑own (rule R1.1).
Every behaviour has exactly one owning module; shared helpers are imported from their
owner, never re‑implemented (C3, R1.3). A change that requires editing two modules for
one reason is a signal the boundary is wrong.⟩

## Protocol Independence (Vendor Quarantine)

⟨fill: what sits behind boundaries (external services, feeds, SDKs, storage) and the
contract each exposes. The rest of the code depends on the boundary, not the vendor
(rule R1.2): swapping the external provider is a config change or a rewrite of exactly
one module.⟩

## The Dependency Direction

⟨fill: the layering rule for this project — dependencies point from concrete toward
abstract, never the reverse; a lower layer knows nothing about a higher one. If cheap,
enforce with a test (C2) — e.g. an import‑direction check over the module graph.⟩

## Code Style Conventions

⟨fill: the project's conventions, each with its mechanical check or a "proposed, not
enforced" marker (C2/L7). Note deliberately unenforced rules and why.⟩

## Known Gaps

Recorded, not oversights. Every item carries a revisit condition (rule L8); every deferred
item lives in exactly one place (this table — log entries point here, never duplicate).

| Gap | Why deferred | Revisit condition |
|---|---|---|
| ⟨fill⟩ | ⟨fill⟩ | ⟨fill⟩ |
