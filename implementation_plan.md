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

### Skills wrapper decision and rationale (2027‑01‑01)

Whether to adapt the rulebook into the SKILL.md skill format, or to maintain a seed package and
a skills catalog as two versions.

| Option | Discovery | C3 (one source) | Audience fit | Verdict |
|---|---|---|---|---|
| Convert everything to skills | on‑demand routing | rule text duplicated, or principles forced into a workflow shape | wrong — skills distribution serves cloud‑vendor users, not local/self‑hosted | rejected |
| Two hand‑maintained versions (seed + skills) | both | violates C3 — rule text lives twice; drift | mixed | rejected |
| Thin derived wrapper (skills cite the rulebook; add trigger/verification/anti‑rationalization scaffolding) | on‑demand routing for skill‑capable tools | clean — rule text stays canonical in the rulebook; skills cite rule IDs | neutral — optional; does not change the seed's fit for local/self‑hosted | **chosen** |

Chosen because: the rulebook's center of gravity is principles, state, and governance that
resist the SKILL.md "steps, not facts" shape; the seed is already the native format for the
local/self‑hosted/solo audience; and a derived wrapper adds skill‑ecosystem discovery without
duplicating rule text (C3) or competing on the workflow‑cookbook space. The wrapper is optional
and pointer‑first; fuller self‑contained skill bodies are deferred unless distribution to
non‑seeded projects becomes a priority.

### Design-pattern commenting guidance decision and rationale (2027‑01‑01)

How to comment code that uses a recognised design pattern, and where the literature
citations for those patterns live.

| Choice | Options considered | Decision |
|---|---|---|
| In-comment content | full citation vs. pattern name only | **pattern name only** (`// Decorator`) — keeps comments terse; citations would bloat every call site |
| Citation location | inline vs. separate file | **`LITERATURE.md`** at repo root — a "Works Cited" page, single source of truth (C3) |
| Citation style | APA vs. IEEE vs. engineering | **IEEE** — the convention in university engineering technical/spec writing |
| Head First edition | 1st (2004) vs. 2nd (2020) | **2nd ed. (2020)**, ISBN 978-1-492-07799-2 (maintainer-specified) |
| Promotion path | full capture→gate→promote vs. direct | **direct promotion** — maintainer is the originating author; guidance did not come from an implementing repo, so no incident anchor exists |

References: GoF (Gamma, Helm, Johnson & Vlissides, Addison-Wesley, 1994, ISBN 0-201-63361-2)
is the canonical pattern catalog; Head First Design Patterns (Freeman, Robson, Bates & Sierra,
O'Reilly, 2020) is the pedagogical supplement. No page references anywhere — agents cannot
reliably recall them.

Chosen because: comments name the pattern (shared vocabulary) without carrying a citation, so
the call site stays terse; `LITERATURE.md` holds the references in one place (C3); IEEE matches
engineering technical-writing convention; and direct promotion is appropriate for author-originated
guidance that has no implementing-repo friction to cite.

---

## RULE‑CANDIDATE entries

Capture new rules here (format in `docs/rule-provenance.md` → Phase 1); promote through the
Phase 2 gate. None pending.
