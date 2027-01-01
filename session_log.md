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
