# Case study #1 — the loop that drifted

**Rules produced:** C3, R1.3, R1.4, R2.4, R2.10 · **Source:** `ai_backtesting`, Dec 2026
retrofit pass (commit `dbc461b`) · **Anchor:** `session_log.md` ~384–402 (the quotes below
are the citation; line numbers are as‑of pointers)

## What happened

A separation‑of‑concerns refactor split a simulation engine into `engine.py` (execution)
and `strategies.py` (configuration). The split *copied* the simulation loop instead of
moving it. For days, nobody noticed, because no route or test imported `engine`.

When tests finally did, `engine.simulate_strategy()` raised `UnboundLocalError` on **every
call** — `cash` was never assigned in the copy. The two loops had also diverged silently:
the engine copy applied a deposit on **bar 0** (off by one), and its accrual step matched
**three hard‑coded strategy‑name literals**, so any other strategy silently accrued nothing.
A shared constant, `USE_TRADING_DAYS_FOR_DAILY`, was defined in both modules; the copy in
`strategies.py` had no effect, because the engine read its own globals. A duplicate `colors`
dict in the web layer listed a strategy that did not exist.

## Why it matters for agentic work

This is the canonical copy‑paste‑drift failure (R2.10), and agents cause it: emitting a
"new module" with copied logic *looks* like progress, and the divergence is invisible until
something imports the copy. Under limited context, the agent that made the copy and the
agent that discovers the bug may not be the same session — or even the same model. The
incident survived precisely because nothing enforced the boundary between the sessions.

## What fixed it

- The two loops were collapsed into **one** (in `engine.py`); `strategies.py` became the
  configuration/assembly layer and re‑exports the helpers.
- Accrual routing became explicit config (`accrual_bucket: "cash" | "positions"`) instead
  of strategy‑name checks — the hard‑coded literals were *policy in disguise* (R1.4):
  extracting them into constants would have preserved the boundary violation.
- `USE_TRADING_DAYS_FOR_DAILY` now has one owner; the duplicate `colors` dict is gone.
- The rules that would have prevented it — C3 (one owner per behaviour), R1.3 (split along
  boundaries, never before), R2.10 (no duplicate logic) — are in the rulebook, with this
  incident as their provenance row.

## Lesson

Duplication is not a style smell; it is a live bug factory with a delayed fuse. The
enforcement that would have caught it on day one is mechanical: a test asserting the
simulation helper is the *same object* in both modules (C2). Prose would not have caught
it — the split "looked right" at the time.
