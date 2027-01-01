# Session Log

Newest entry first. Entries below the current one are historical records kept as written;
where a later pass proved something in them wrong, the current entry says so instead of
rewriting history (rule L3).

**Compaction policy (rule L6).** Keep the five most recent checkpoints (or roughly one week)
in this file; older entries move to `docs/session_log_archive.md` (created on first
compaction), replaced by a one‑paragraph digest per period preserving only the *decisions and
deferrals* — the parts code cannot re‑derive. Compact when a full bootstrap read would exceed
~10–15% of the working window, at milestone boundaries, or when this file outgrows the
bootstrap budget. No decision or deferral may be lost in compaction.

---

## ✅ CHECKPOINT (2027-01-01) — R1.6 design-pattern commenting guidance added (direct promotion)

### Intent

Add human-readability commenting guidance: when code uses a recognised design pattern that is
not self-evident, note the pattern's canonical name in a brief comment, with the literature
references centralised in a root-level `LITERATURE.md` ("Works Cited" page) rather than inlined
in comments. Promoted directly per maintainer directive — the capture→gate pipeline is bypassed
because this guidance originates from the repo's author, not an implementing repo.

### Work state

Working tree modified; no commit yet (the maintainer owns git operations).

### What changed

- Created `LITERATURE.md` (root) — IEEE book-level references: GoF (Gamma, Helm, Johnson &
  Vlissides, Addison-Wesley, 1994, ISBN 0-201-63361-2) and Head First Design Patterns 2nd ed.
  (Freeman, Robson, Bates & Sierra, O'Reilly, 2020, ISBN 978-1-492-07799-2). Single source of
  truth for citations (C3); no page references anywhere.
- `docs/agentic-coding-rules.md` — new R1.6 (name non-self-evident design patterns in comments;
  no citation or page number in comments); QUICK-REFERENCE checklist item; provenance-header
  revision line.
- `docs/rule-provenance.md` — index row for R1.6 (class `design`; origin maintainer directive).
- `SETUP.md` — `LITERATURE.md` row in the drop-in manifest (required).
- `AGENTS.md` — doc-table row pointing at `LITERATURE.md`.
- `README.md` — `LITERATURE.md` bullet under "What this is".
- `implementation_plan.md` — "Design-pattern commenting guidance decision and rationale" record
  (edition / style / location choices + bypass rationale).

### Verification

- R1.6 sits after R1.5 and before R2; Tier 1 stays short (rule body ≈ 4 lines + pointer).
- C3 check: citations exist only in `LITERATURE.md`; the rulebook and other files carry pointers,
  not references.
- Completeness gate (the SETUP.md step‑2 placeholder grep) unchanged — only the three designated
  skeleton files. (First draft quoted the gate pattern verbatim and tripped the gate; rephrased —
  the same L10 catch the previous checkpoint recorded.)
- No rule text edited; no history rewritten (L3). Head First cited without a subtitle (the 2nd
  edition's subtitle could not be verified online; IEEE permits omission).

### Next actions

Exactly one: the maintainer commits this change (carries R1.6 + `LITERATURE.md`).

### Decisions & deferrals

- Decided: pattern-name-only comments (no inline citations); references centralised in a root
  `LITERATURE.md`; IEEE style; Head First 2nd ed. (2020). See the decision record in
  `implementation_plan.md`. Revisit: if a canonical 2nd-edition subtitle is confirmed, add it to
  `LITERATURE.md`.
- Decided: direct promotion (capture→gate bypassed) — maintainer is the originating author with no
  implementing-repo friction to cite. The provenance-index row is still recorded for audit-trail
  completeness (L7), class `design`.
- Deferred: an optional lint heuristic flagging pattern-named types (`*Factory`, `*Strategy`) that
  lack an adjacent name comment. Revisit: if pattern-comment drift recurs across projects.

### Drift found

None.

## ✅ CHECKPOINT (2027‑01‑01) — skills wrapper added; local/self-hosted positioning made explicit

### Intent

Answer the maintainer’s question — seed package vs. two versions vs. adapting the rules into
SKILL.md — by executing the chosen path: a thin, C3-clean derived skills wrapper (the rulebook
stays canonical), the anti-rationalization technique borrowed into the rulebook, and the
local/self-hosted/solo positioning made explicit in the README.

### Work state

Working tree modified; no commit yet (the repo has no remote — the maintainer initializes it).

### What changed

- Created `skills/` — six SKILL.md files, pointer-first (each cites the canonical rule ID; none
  restates rule text): `using-agentic-coding-rules` (router/meta-skill), `generation-loop` (R3),
  `bootstrap-protocol` (L5), `closeout-checkpoint` (L4), `rule-capture` (provenance Phase 1),
  `escalation-triggers` (M8).
- `docs/agentic-coding-rules.md` — appended an anti-rationalization table after R4 (10 rows,
  each mapped to a rule ID; marked reference/on-demand so the Tier-1 hot path is unchanged).
- `README.md` — new "Designed for" section (local/self-hosted, limited context, privacy,
  limited hardware/SMB/solo, vendor-agnostic production) + `skills/` bullet in "What this is".
- `AGENTS.md` — tool-notes bullet for skill-capable agents (wrapper is optional, pointer-first).
- `SETUP.md` — `skills/` row in the drop-in manifest (optional; delete for non-skill tools).
- `implementation_plan.md` — "Skills wrapper decision and rationale" decision record with the
  three-option comparison and deferral note.

### Verification

- C3 check: skills cite rule IDs and point to the canonical rulebook; no skill restates rule text.
- Skill frontmatter validated: all six parse as YAML with `name` + `description`.
- Completeness gate: the SETUP.md gate grep (step 2) returns only the three designated
  skeleton prompts (unchanged from the birth checkpoint). First draft of this checkpoint
  quoted the gate pattern verbatim and tripped the gate; rephrased before commit (L10).
- No rule text edited; no history rewritten (L3).

### Next actions

Exactly one: the maintainer initializes the GitHub project and pushes (carries this checkpoint and
the skills wrapper with it).

### Decisions & deferrals

- Decided: thin derived wrapper over two hand-maintained versions or full conversion — see the
  decision record in `implementation_plan.md` (2027‑01‑01). Revisit: if distribution to
  non-seeded projects becomes a priority, expand skills to self-contained bodies (generated, not
  hand-maintained).
- Deferred: fuller self-contained skill bodies; generated-from-rulebook skill build script;
  skill-pack distribution (`npx skills` / marketplace). Revisit: same condition.

### Drift found

None.

## ✅ CHECKPOINT (2026‑12‑31) — repo birth: extraction from the ai_backtesting adoption

### Intent

Stand up the canonical upstream for the agentic‑coding ruleset: the repo root doubles as the
portable seed archive (`SETUP.md` manifest) and as the portfolio surface (`README.md`,
provenance index, case studies).

### Work state

New repository; no remote yet (the maintainer initializes it). All files created in one pass.

### What changed

- Created the seed tree: `AGENTS.md`, `SETUP.md`, `README.md`, `session_log.md`,
  `implementation_plan.md`, tool stubs (`CLAUDE.md`, `.aider.conf.yml`, `.gemini/settings.json`),
  `.gitignore`.
- `docs/agentic-coding-rules.md` — canonical rulebook copied from the `ai_backtesting`
  adoption; header generalized (provenance front matter added, "your project" wording);
  body unedited (C3: one canonical copy, zero project references in the body).
- `docs/rule-provenance.md` — provenance index seeded with the 8 retroactive rows from the
  `ai_backtesting` retrofit, plus the capture → gate → promote workflow.
- `docs/architecture.md` — project‑rulebook skeleton with fill‑in prompts (placeholder
  convention documented in `SETUP.md`).
- `case-studies/loop-drift.md` — first exhibit: the copied‑simulation‑loop incident.

### Verification

- Placeholder discipline: the SETUP.md completeness gate hits only the three designated
  fill‑in surfaces (`AGENTS.md`, `docs/architecture.md`, the `docs/rule-provenance.md` row
  template) — never the rulebook body, README, working‑memory artifacts, or case studies.
- Tool stubs verified: JSON parsed mechanically (`json.load`); YAML checked structurally
  against the aider schema (a `read:` list containing `AGENTS.md` — no YAML parser was
  available in this environment); every path in the `AGENTS.md` doc‑map resolves.
- No `git init` performed — the maintainer initializes the GitHub project.

### Next actions

Exactly one: the maintainer initializes the GitHub project and pushes; then seed the first
external adoption (a new empty project) as the end‑to‑end test of `SETUP.md`.

### Decisions & deferrals

- Decided: repo root IS the seed archive root (no `seed/` subdirectory) — avoids the name
  collision with the repo, keeps one canonical rulebook copy (C3), and matches the original
  drop‑in requirement ("the level inside serves as root"). Revisit: if portfolio content
  ever grows large enough to warrant separation.
- Deferred: `git init` + remote (maintainer); demo project under the rules; CI gate for the
  completeness check. Revisit: after first external adoption.

### Drift found

None (new repo).
