# Implementation Plan — Agentic Coding Rules (canonical repo)

**Status:** active
**Purpose:** single source of truth for decisions about this repo's contents and evolution.
House style for decisions: `### <topic> decision and rationale` + prose + (where useful) a
comparison table + a "Chosen because…" line.

---

## Decision record

### Seed architecture decision and rationale (2026‑12‑31)

The repo root doubles as the portable seed archive root, and as the portfolio surface.

| Option | Discovery | Sync cost | Portfolio |
|---|---|---|---|
| `seed/` subdirectory | needs a pointer | two copies of the rulebook → drift | clean separation |
| repo root IS the seed | zip = archive, `AGENTS.md` at root | one canonical copy (C3) | portfolio files marked in the `SETUP.md` manifest |

Chosen because: one canonical copy of the rulebook (no dual maintenance), the archive root
matches the original drop‑in requirement ("the level inside serves as root"), and the
portfolio/seed tension dissolves — agents only load what `AGENTS.md` points to (rule L5), so
portfolio files cost zero context.

### Provenance decision and rationale (2026‑12‑31)

Provenance lives in `docs/rule-provenance.md`, separate from the rulebook body; each rule
gets at most a pointer. The rulebook carries a one‑line provenance front matter (source +
date), nothing more.

Chosen because: the rulebook is loaded every session (rule L5 budget); provenance is
portfolio surface for humans. Inline provenance would bloat the always‑loaded path — the
same mistake the Tier‑1/Tier‑2 split avoids inside the rulebook.

### First adoption decision and rationale (2026‑12‑31)

The ruleset's first real use was *backwards*: retrofitting the canonical rules into the
existing `ai_backtesting` project additively (new provenance file + pointers + checkpoint;
zero rule‑text or history changes). That retrofit is the proof‑of‑concept that the seed is
safely applicable to non‑empty projects, and its outputs (8 anchored provenance rows, the
loop‑drift case study) seeded this repo.

Chosen because: a seed that only works on empty projects is a toy; backwards application
with verified anchors is the claim that matters for adoption.

---

## RULE‑CANDIDATE entries

Capture new rules here (format in `docs/rule-provenance.md` → Phase 1); promote through the
Phase 2 gate. None pending.
