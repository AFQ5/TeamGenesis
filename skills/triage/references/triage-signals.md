# Triage Signals Reference

This file defines the classification rules for the `/triage` skill. The main `SKILL.md` loads this file lazily at classification time. Rules are ordered by priority — **first match wins**.

---

## SOLO

A task is **SOLO** when it can be executed directly, without orchestration, by a single agent (the main assistant). Team scaffolding, subagent dispatch, and review gates are all overhead that add no value.

### Required signals (all must hold)

- **Single-file edit** (or tightly-scoped multi-file edit ≤ 3 files).
- **Surface ≤ ~30 lines of code changed** — if the edit is structural or spans more, escalate to SUBAGENT or TEAM.
- **No schema change.** No database migrations, no Prisma/ORM model changes, no API contract changes, no public-interface rewrites.
- **No security-sensitive path.** Not under `src/auth/**`, `src/security/**`, `src/crypto/**`, or anywhere the project's Source of Truth flags as security-critical.
- **No review gate implied.** The task isn't a change that a Critic would block on.
- **Well-specified.** The raw task names the file(s), the change, and the desired end state — no ambiguity that requires research.

### Worked examples

**Example 1 — rename:**
> Raw task: "Rename `getUser` to `fetchUser` in `src/api/user.ts` and update callers."
> → SOLO. Single function rename, callers are grep-able, no schema change.

**Example 2 — version bump:**
> Raw task: "Bump version in `package.json` to 1.4.0."
> → SOLO. One file, one line, no logic.

**Example 3 — add log line:**
> Raw task: "Add a `console.log('[orders] invoice sent', invoiceId)` at line 84 of `src/orders/send.ts`."
> → SOLO. Precise line, one-line addition, no architectural impact.

**Example 4 — fix broken link:**
> Raw task: "Fix the broken markdown link to `/docs/setup` in `README.md` — the file moved to `/docs/getting-started.md`."
> → SOLO. Single URL update in a documentation file.

---

## SUBAGENT

A task is **SUBAGENT** when it's a **bounded investigation** — the main assistant could do it, but delegating to a subagent protects the main context from a large dump of irrelevant content. One agent, one return value, no iteration.

### Required signals (all must hold)

- **Read-only** (or read-dominant with a tiny write at the end — a summary file, a list).
- **Bounded answer.** The task has a clearly defined output shape (a list, a summary, a file:line set).
- **No cross-concern synthesis.** The output is a single perspective, not a decision that weighs multiple angles.
- **No decision authority needed.** The subagent reports findings; a human or another agent decides what to do.
- **Main-context protection matters** — the answer would otherwise require reading many files into the main conversation.

### Recommended `subagent_type`

- `Explore` — for codebase searches, pattern-finding, architecture questions.
- `general-purpose` — when the task spans multiple rounds or non-code research.

### Worked examples

**Example 1 — find call sites:**
> Raw task: "Find every call site of `legacyAuth()` across `src/`."
> → SUBAGENT (`Explore`). Bounded output (file:line list), read-only, no synthesis.

**Example 2 — summarize module:**
> Raw task: "Summarize what `src/billing/invoice.ts` does and its exported API."
> → SUBAGENT (`Explore`). Single artifact (summary + API surface), context-heavy input.

**Example 3 — list env vars:**
> Raw task: "List all environment variables referenced in `docker-compose.yml` and their default values."
> → SUBAGENT (`general-purpose`). Bounded output, one file read, no decision.

**Example 4 — dependency audit:**
> Raw task: "Which files import `lodash`? Return full paths."
> → SUBAGENT (`Explore`). Pure grep task, single-artifact return.

### Anti-pattern: SUBAGENT that should be TEAM

If the task reads "find X and recommend what to do about it," split it — the finding is SUBAGENT, the recommendation is TEAM. Don't let subagents accrete synthesis/decision responsibilities; that's the silent path to bad decisions.

---

## TEAM

A task is **TEAM** when **any** of these conditions hold. Unlike SOLO/SUBAGENT which require **all** signals, TEAM triggers on a single match — it's the default for non-trivial work.

### Trigger signals (any one is sufficient)

- **Multi-concern.** The task touches ≥ 2 of: design, implementation, testing, review, audit, documentation, data modeling.
- **Schema or contract change.** Database schema, API contract, public type surface, or any interface other agents depend on.
- **Security-sensitive path.** Under `src/auth/**`, `src/security/**`, `src/crypto/**`, or a path the Source of Truth flags.
- **Matches a team's `scope_globs`.** If the raw task's file paths fall under a specialized team's declared scope (e.g., `src/web/**` routes to Frontend Squad), TEAM via that team.
- **Iteration/review adds value.** The output is likely to need refinement rounds (design critiques, edge cases, performance passes).
- **Multi-file span > 3 files** that isn't a pure mechanical transform.
- **Decision authority needed.** The task requires picking between alternatives (library choice, pattern choice, architectural tradeoff).
- **Accountability matters.** The output will be shipped, merged, or relied on by other work — named agents create a traceable record.

### Worked examples

**Example 1 — feature with tests:**
> Raw task: "Add password reset flow with tests and review."
> → TEAM. Multi-concern (design + impl + tests + review); security-sensitive (`src/auth/**`); iteration likely.

**Example 2 — audit:**
> Raw task: "Audit the auth module for OWASP Top 10 issues."
> → TEAM. Evaluation task; decision authority (judging pass/fail); security-sensitive.

**Example 3 — migration:**
> Raw task: "Migrate from homegrown auth to Auth.js."
> → TEAM. Schema/contract change; multi-concern; spans design + implementation + testing.

**Example 4 — routed by scope:**
> Raw task: "Redesign the dashboard layout with an accessibility pass."
> → TEAM via Frontend Squad (scope globs match `src/web/**`); design + a11y review is multi-concern.

---

## Tiebreak rules

When signals overlap, apply these in order:

1. **SOLO→SUBAGENT escalation** when a "simple rename" turns out to affect > 5 files. Re-classify as SUBAGENT (find call sites first, then SOLO the rename across known locations).

2. **SUBAGENT→TEAM escalation** when the investigation output requires synthesis across perspectives (security + performance + UX) or a decision. The find is SUBAGENT; the "now what" is TEAM.

3. **Never silently upgrade SOLO to TEAM.** If a task genuinely fits SOLO signals, emit SOLO. If the user later wants review, they can re-run `/triage` with the explicit "force team" note in the raw task.

4. **Prefer TEAM over SUBAGENT when the task touches a team's `scope_globs`.** Specialized teams exist because those domains benefit from named ownership — bypassing them with a subagent call weakens the team's context over time.

5. **Prefer asking over guessing.** If two categories both plausibly apply and the tiebreak rules don't clearly resolve, use `AskUserQuestion` — the cost of one user click is much lower than the cost of wrong-shape output.

---

## Confidence scoring

`/triage` classifies with one of three confidence levels:

- **high** — all required signals match unambiguously for one category. Emit classification directly.
- **medium** — signals mostly match one category but one or two fringe signals point elsewhere. Emit classification with a one-line uncertainty note.
- **low** — signals split across two categories, or the task description is ambiguous/under-specified. **Do not guess.** Use `AskUserQuestion` with all three shapes as options, each with a short preview of what that shape's output would look like.

### What makes confidence low

- Raw task uses vague verbs ("clean up", "improve", "look at", "work on") without naming files or criteria.
- File paths not mentioned, and the task could touch many modules.
- The task mentions a named feature but the project has no Source of Truth entry for it.
- Classification signals conflict — e.g., single-file edit (SOLO signal) but the file is `src/auth/login.ts` (TEAM signal).

---

## Context the classifier must read first

Before running classification rules, `/triage` reads:

1. **`CLAUDE.md`** at project root — to detect v2 marker, see active teams, read security invariants from the governance block.
2. **`.claude/teamgenesis/teams/_index.md`** (if v2 project) — to see all teams and their scope globs for routing recommendations.
3. **The Source of Truth file** referenced in CLAUDE.md (e.g., `PROJECT_BRIEF.md`) — only if the raw task mentions a feature name whose security/scope classification isn't obvious.

Do not read individual team files (`.claude/teamgenesis/teams/<team-id>.md`) during triage — that's depth `/teamify` pulls in later. `/triage` needs only roster names and scope globs.
