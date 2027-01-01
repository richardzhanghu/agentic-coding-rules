# Agentic Coding Rules

Language‑agnostic rules and workflows for AI coding agents under limited context —
**enforced by tests and CI, not prose.** Provenance‑indexed: every rule traces to a real
incident or a design decision in a working project.

## What this is

A complete pre‑session context system for agentic coding:

- **`AGENTS.md`** — the thin, always‑loaded entry point: bootstrap protocol, verify
  commands, generation loop, closeout protocol. Auto‑detected by Cline, Cursor, Copilot,
  Codex, Gemini CLI, Windsurf and ~25 other tools; pointer stubs included for Claude Code,
  Aider, and Gemini CLI.
- **`docs/agentic-coding-rules.md`** — the canonical rulebook: operating principles (C1–C7),
  architecture priorities in cost‑to‑reverse order (R1), classic failure modes (R2), the
  code‑generation loop (R3), agent‑specific failure traps (R4), working memory (Part L),
  and the multi‑agent "full‑send" layer (Part M).
- **`docs/architecture.md`** — the per‑project rulebook skeleton: module boundaries,
  dependency direction, known gaps.
- **`session_log.md` / `implementation_plan.md`** — working‑memory artifacts with the
  checkpoint schema and decision‑record format already in place.
- **`docs/rule-provenance.md`** — where every rule came from, and the capture → gate →
  promote pipeline by which new rules get made.
- **`LITERATURE.md`** — the single source of truth for design-pattern references (GoF,
  Head First Design Patterns) cited from code comments; comments name the pattern, they
  never carry a citation or page number (R1.6).
- **`skills/`** *(optional)* — a SKILL.md distribution wrapper for skill‑capable agents.
  Derived and pointer‑first: each skill cites the canonical rule in
  `docs/agentic-coding-rules.md` and adds trigger / verification / anti‑rationalization
  scaffolding; it never duplicates rule text (C3). The seed remains the canonical artifact.
- **`case-studies/`** — narrative exhibits: real incidents that produced real rules.
- **`SETUP.md`** — the one‑shot checklist for dropping this into a new (or existing) project.

## Designed for

This ruleset is built for the constraints that cloud‑first agent tooling assumes away:

- **Local and self‑hosted models.** Pure Markdown — no runtime network calls, no telemetry, no
  external services. The seed *is* the integration: `AGENTS.md` is auto‑detected by Cline,
  Aider, Roo Code, Zed, OpenCode, and other tools commonly paired with local backends
  (Ollama, LM Studio, vLLM).
- **Limited context windows.** Context economy is load‑bearing, not aspirational: Tier 1 stays
  deliberately short, Tier 2 / Part L / Part M load on demand, bootstrap is budgeted at
  ≲10–15% of the working window (L5), and each agent gets minimal relevant context (M7).
- **Privacy and data protection.** No code or artifact leaves the repository by design;
  determinism and injected I/O (C5) and explicit escalation triggers (M8) keep work auditable
  and in‑repo.
- **Limited hardware / SMB / solo.** No CI, evals, hooks, or plugin marketplace is required for
  the ruleset to function — it is files. The multi‑agent layer (Part M) is optional and
  degrades gracefully to a single agent (M10).
- **Production, vendor‑agnostic.** Language‑, framework‑, and vendor‑independent principles
  (R1.2 vendor quarantine), enforced by tests and CI rather than prose (C2).

An optional `skills/` wrapper (SKILL.md format) ships for skill‑capable agents. It is a
*derived, pointer‑first* distribution layer: each skill cites the canonical rule and adds
trigger/verification scaffolding — it never duplicates rule text (C3). The seed remains the
canonical artifact; the wrapper does not replace it.

## How it was derived

Not from a manifesto — from a project. The ruleset was iterated in daily use on a financial
backtesting system (`ai_backtesting`), where it caught and explained real failures: a copied
simulation loop that drifted into an `UnboundLocalError` on every call (→ C3/R2.10), a
duplicated constant that silently stopped having effect (→ R2.4), a status marker that went
stale while the tool it described was installed and CI‑enforced (→ L7), a log that outgrew
its own bootstrap budget (→ L6). Each rule's origin, with a verifiable anchor, is in
`docs/rule-provenance.md`. The ruleset was then applied *backwards* into that project as a
proof‑of‑concept that the seed is safe for non‑empty codebases — additively, with zero
rule‑text or history changes.

## How this repo evolves

The same promotion pipeline the rulebook teaches: friction observed in a project → captured
as a `RULE-CANDIDATE` → gated (durable? agnostic? global? enforceable? earns its context
cost?) → promoted to the rulebook with a provenance row → seed regenerated. Full workflow in
`docs/rule-provenance.md`. This repo's own `session_log.md` and `implementation_plan.md`
record every promotion — it dogfoods Part L on itself.

## How to use it

**Drop‑in seed:** zip the repo contents (or `git clone` + delete `case-studies/`), extract
into a project, run the checklist in `SETUP.md`. The level inside is the project root;
`AGENTS.md` is where every supported tool looks first.

**Existing project:** apply backwards — add a provenance file and pointers, never rewrite
history. See `docs/rule-provenance.md` → "Relationship to adopting projects".

**Portfolio:** browse `case-studies/` and `docs/rule-provenance.md` for the evidence — the
methodology applied to a real codebase, with every rule's origin anchored to a quote.

## Roadmap

- [ ] Case studies #2+ (boundary‑semantics incidents, batch‑generation failures)
- [ ] A demo project generated *under* the rules, with its session log as exhibit
- [ ] Mechanical enforcement of the seed's completeness gate (CI)
