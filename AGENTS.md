# AGENTS.md — Agentic Coding Rules

Pre‑session context for any agent (or human returning after time away) working in a project
seeded from this repository. This file is the **thin, always‑loaded entry point**: operating
principles, bootstrap protocol, and verification commands. The full rulebook and project
rulebook are pointed to, not duplicated here (one source of truth per fact, rule C3).

> If this file and the code conflict, **the code is truth and the docs are a bug**: record the
> drift (rule L10), fix or escalate — never silently follow the stale claim.

## How to read the documentation

| Need | Read | Load when |
|------|------|-----------|
| Operating principles (C1–C7), architecture priorities, failure modes, generation loop, working memory, multi‑agent rules | `docs/agentic-coding-rules.md` | always for the checklist; rest on demand |
| Project rulebook: module boundaries, dependency direction, code style | `docs/architecture.md` | before touching any module |
| Current state: what exists, known gaps | `README.md` | session start |
| What has been done / decided / deferred | `session_log.md` (newest first) + `implementation_plan.md` | session start and closeout |
| Where rules came from; how a new rule or adjustment gets made | `docs/rule-provenance.md` | proposing a rule, auditing the rulebook, or recording drift that suggests one |
| Design-pattern references cited from code comments (R1.6) | `LITERATURE.md` | when writing or reviewing pattern comments |
| ⟨fill: project‑specific docs — API contracts, library references, domain specs⟩ | ⟨fill⟩ | ⟨fill⟩ |

## Bootstrap protocol (session start)

Read in this order; stop as soon as the task is scoped (target: ≲10–15% of working window,
rule L5):

1. Latest `✅ CHECKPOINT` entry in `session_log.md` (resumption surface).
2. The README sections the task touches (status, module boundaries).
3. The task's contracts: relevant `docs/architecture.md` section + contract of the function(s)
   you will write.

Never bootstrap by reading the whole log or the whole codebase.

## Verify commands (from repository root)

⟨fill: the project's commands, cheapest sufficient gate first — e.g.:⟩

```bash
⟨fill: test command⟩            # full suite — run at commit/merge boundaries
⟨fill: targeted test command⟩   # per unit while iterating
⟨fill: lint / typecheck command⟩
```

Cheapest sufficient gate per step: runnability → targeted test → full suite at commit
(rule R3.6).

## Generation loop (summary — full rules in `docs/agentic-coding-rules.md` R3)

1. **Pin the contract first** — signature + edge/invariant assertions from the design doc,
   while it's in context.
2. Generate the minimal implementation; no speculative branches or unused parameters.
3. Mechanical gates, cheapest first: runnability (compile/import) → targeted test.
4. Commit only when green; the commit is the recovery checkpoint.
5. Batch mechanical, low‑coupling output only (config tables, boilerplate) — **never** batch
   semantic logic with branches, edges, or coupling.

## Working memory (write at closeout — full rules in Part L)

- Every session ends with one `✅ CHECKPOINT` entry appended to `session_log.md` (newest
  first): intent, state, what changed, verification (including negative claims), exactly one
  next action, decisions/deferrals with revisit conditions, drift found.
- History is append‑only (rule L3); corrections are new entries, never rewrites.
- Current‑state claims in `README.md` / `docs/architecture.md` are edited in place and must
  stay test‑enforced or carry an explicit status marker (rule L7).
- Every deferred item lives in exactly one place with a revisit condition (rule L8).
- New rules or adjustments are captured as `RULE-CANDIDATE` entries in
  `implementation_plan.md` and flow through the promotion pipeline in
  `docs/rule-provenance.md`; the rulebook is never edited inline during a session.

## Tool-specific notes

- **Cline / RooCode / Kilo Code / Zed / Codex / Copilot / Cursor / Windsurf:** this file is
  auto‑detected. `.clinerules/` files with `paths:` frontmatter may hold per‑area rules.
- **Claude Code:** reads `CLAUDE.md` (pointer stub at repo root).
- **Aider:** reads `AGENTS.md` via `.aider.conf.yml` (`read: AGENTS.md`).
- **Gemini CLI:** reads `AGENTS.md` via `.gemini/settings.json` (`context.fileName`).
- **Other tools:** follow the `docs/` table above manually; the rules are tool‑agnostic.
- **Skill‑capable agents (Claude Code, Codex, Copilot CLI, etc.):** an optional `skills/`
  wrapper ships with the seed. It is pointer‑first (C3): each skill cites the canonical rule in
  `docs/agentic-coding-rules.md` and adds trigger/verification scaffolding. It does not replace
  `AGENTS.md` or the rulebook.
