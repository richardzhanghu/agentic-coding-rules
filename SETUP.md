# SETUP.md — making a new project live

This repository is dual‑purpose: **portfolio surface** (browse on GitHub) and **portable
seed** (drop into a project). The repo root *is* the seed archive root: zip these contents
(or `git clone`) and the level inside serves as the new project's root, `AGENTS.md`
included.

## One‑shot checklist

1. Copy the archive contents into the project root (empty slate) or overlay them on the
   existing tree (backwards application — see `docs/rule-provenance.md` → "Relationship to
   adopting projects"; never overwrite an existing `AGENTS.md` without merging).
2. Fill every `⟨fill: …⟩` placeholder:
   - `AGENTS.md` → verify commands, project‑specific doc‑map rows
   - `docs/architecture.md` → module boundaries, dependency direction, style, known gaps
   - `README.md` → project state sections
   Then run the completeness gate:

   ```bash
   grep -rn '⟨' --exclude=SETUP.md .    # must return nothing before the project is "live"
   ```

   (Rule C2: the gate is mechanical — an unfilled placeholder is a rule violation, not a
   TODO. The only legitimate `⟨` outside `SETUP.md` in *this* repo are the skeletons' own
   prompts in `AGENTS.md`, `docs/architecture.md`, and the row template in
   `docs/rule-provenance.md`.)
3. Read `docs/agentic-coding-rules.md` Tier 1 once; skim Part L (you will write checkpoints).
4. Write the first `✅ CHECKPOINT` in `session_log.md` recording the seed‑down event (what
   was dropped in, what was filled, what the project is).
5. Optionally delete portfolio‑only files (manifest below) — nothing agent‑loaded references
   them, so deletion costs zero context and zero rules.

## Drop‑in manifest

| File | Seed (new project) | Portfolio (this repo) |
|---|---|---|
| `AGENTS.md` | ✅ required — fill the `⟨fill⟩` slots | ✅ |
| `SETUP.md` | ✅ (delete after filling) | ✅ |
| `README.md` | ✅ rewrite as project state | ✅ |
| `session_log.md` | ✅ keep preamble + write first checkpoint | ✅ |
| `implementation_plan.md` | ✅ keep skeleton + decision format | ✅ |
| `LITERATURE.md` | ✅ required — single source of truth for design-pattern references cited from R1.6 comments | ✅ |
| `docs/agentic-coding-rules.md` | ✅ required, **body unedited** (one canonical copy, C3; header carries the provenance line) | ✅ |
| `docs/architecture.md` | ✅ required — fill in | ✅ |
| `docs/rule-provenance.md` | optional — keep if the project will contribute rules back | ✅ |
| `CLAUDE.md`, `.aider.conf.yml`, `.gemini/settings.json`, `.gitignore` | ✅ | ✅ |
| `skills/` | optional — skill‑capable tools only; delete otherwise (pointer‑first wrapper, C3: cites the rulebook, never duplicates it) | ✅ |
| `case-studies/` | ❌ delete | ✅ |

## Keeping the seed current (promotion side)

When a rule is promoted in this repo (see `docs/rule-provenance.md` → Phase 3):

1. Edit `docs/agentic-coding-rules.md` in place — the single canonical copy (C3).
2. Add the provenance‑index row.
3. Bump the provenance line in the rulebook's front matter (date + what changed).
4. Projects seeded from an older version are stale on the next touch: re‑drop or patch their
   copy; the front‑matter date tells them whether they are current.
