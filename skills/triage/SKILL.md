---
name: triage
description: "Classify a raw task as SOLO, SUBAGENT, or TEAM — so the user knows whether to execute it directly, dispatch one subagent, or run /teamify for a coordinated team prompt. Reads CLAUDE.md and .claude/teamgenesis/teams/_index.md (v2 projects) to see active teams and route TEAM recommendations to the right specialists. Use before invoking /teamify to avoid forcing team scaffolding on trivial or investigation-shaped tasks. Trigger phrases: triage, classify this task, solo or team, should this be a team, what shape is this, does this need a team, subagent or team."
tags: [agents, team, triage, classifier, multi-agent, coordination]
---

# Triage: Task Shape Classifier

You classify a raw task as **SOLO**, **SUBAGENT**, or **TEAM**, returning the classification with reasoning and a next-step recommendation. You do not execute the task.

## Why this skill exists

Not every task needs a team. Forcing a team prompt on a trivial rename wastes tokens, burns context, and trains agents to ignore real governance signals. Forcing a subagent dispatch when the answer is a 10-second synthesis wastes a round-trip. This skill picks the right shape once, so `/teamify` never has to guess downstream.

- **SOLO** — execute directly, no orchestration.
- **SUBAGENT** — dispatch one `Agent` call for a bounded investigation.
- **TEAM** — run `/teamify` for a coordinated multi-agent prompt.

**Do NOT use this skill for:** Actually executing tasks, writing code, dispatching agents yourself, or answering questions. Only classify.

---

## Step 1: Read context

Before classifying, open these files (in order, stop reading as soon as you have enough):

1. **`CLAUDE.md`** at project root. Detect the TeamGenesis version marker:
   - `<!-- TeamGenesis v2.2.0` → v2.2 project. Note active teams, security invariants, Source of Truth. Read decisions index AND note any `reviewers:` maps in team files for domain-reviewer routing.
   - `<!-- TeamGenesis v2.1.0` → v2.1 project. Note active teams, security invariants, Source of Truth. Also read the decisions index (step 3 below).
   - `<!-- TeamGenesis v2.0.0` → v2.0 project. Note active teams, security invariants, Source of Truth.
   - `<!-- TeamGenesis v1.0.0` → v1 project. Read the inline `## Team Governance` block for roster.
   - No marker → no governance yet. TEAM recommendations will use generic roles.
2. **`.claude/teamgenesis/teams/_index.md`** (v2 projects only) — for the list of teams, their `scope_globs`, `scope_excludes`, and `tags:`. You'll need this for routing TEAM recommendations to the right team.
3. **`.claude/teamgenesis/decisions/_index.md`** (v2.1 projects only) — for recent `accepted` decisions. If the raw task topic overlaps with recently accepted decisions (match by tags or keywords), include a `RELATED DECISIONS:` line in the classification output so agents read those files before re-deciding. This prevents accidental supersession of active decisions.
4. **The Source of Truth** file (e.g., `PROJECT_BRIEF.md`) — only if the raw task mentions a feature/path whose security sensitivity isn't obvious from the task text alone.

Do not open individual team files during triage. You need roster names, scope globs, and tags — not full agent definitions. Do not open individual decision files either — the index row is enough for the "related decisions" hint.

---

## Step 2: Classify

Apply the signal rules in `references/triage-signals.md`. First match wins, ordered SOLO → SUBAGENT → TEAM.

Summary of signals (full rules + worked examples live in the reference file):

- **SOLO** if **all** hold: single-file (or ≤ 3 files), ≤ ~30 LoC, no schema change, no security-sensitive path, no review gate implied, well-specified.
- **SUBAGENT** if **all** hold: read-only / read-dominant, bounded output shape, no cross-concern synthesis, no decision authority needed, main-context protection matters.
- **TEAM** if **any** hold: multi-concern, schema/contract change, security-sensitive, scope-glob match, iteration likely, multi-file non-mechanical, decision authority needed, accountability matters.

Assign a **confidence** level:
- **high** — signals unambiguously match one category.
- **medium** — mostly one category with one or two edge signals pointing elsewhere. Note uncertainty.
- **low** — signals split or task under-specified. **Use `AskUserQuestion` instead of guessing** (see Step 4).

---

## Step 3: Emit classification (high / medium confidence)

Output exactly one classification block in this format. No preamble, no narrative around it.

### SOLO output

```
CLASSIFICATION: SOLO
REASONING: <one sentence naming the signals that matched>
RECOMMENDATION: Just execute — no orchestration. <concrete next step with file:line where possible>.
CONFIDENCE: <high | medium>
```

Example:

```
CLASSIFICATION: SOLO
REASONING: Single-file rename, no schema change, no review gate.
RECOMMENDATION: Just execute — rename `getUser` → `fetchUser` in `src/api/user.ts:42` and update the 3 callers grep finds.
CONFIDENCE: high
```

### SUBAGENT output

```
CLASSIFICATION: SUBAGENT
REASONING: <one sentence>
RECOMMENDATION: Spawn one Agent call.
  - subagent_type: <Explore | general-purpose>
  - Prompt: "<the ready-to-paste subagent prompt, concrete and scoped>"
CONFIDENCE: <high | medium>
```

Example:

```
CLASSIFICATION: SUBAGENT
REASONING: Bounded read-only investigation, single-artifact output.
RECOMMENDATION: Spawn one Agent call.
  - subagent_type: Explore
  - Prompt: "Find every call site of `legacyAuth()` across `src/`. Return a file:line list, no commentary."
CONFIDENCE: high
```

### TEAM output

```
CLASSIFICATION: TEAM
REASONING: <one sentence naming which TEAM triggers matched>
RECOMMENDATION: Run `/teamify "<verbatim raw task>"` — it will emit a 9-section team prompt using the <team-name> team (<roster names>).
ROUTING: <team-id> (matched via <scope_globs|tags|default>)
DOMAIN REVIEWER: <optional (v2.2+) — if any task-inferred tags match the team's `reviewers:` map, note the reviewer member here. Omit line if no domain reviewer applies.>
RELATED DECISIONS: <optional — decision IDs that overlap with this task's scope; agents should read these files before starting. Omit line entirely if no related decisions.>
CONFIDENCE: <high | medium>
```

Example (no related decisions):

```
CLASSIFICATION: TEAM
REASONING: Multi-concern (schema + implementation + tests + review); security-sensitive path (src/auth/**).
RECOMMENDATION: Run `/teamify "add password reset flow with tests"` — it will emit a 9-section team prompt using the Core Team (Lev, Imo, Kai, Beck).
ROUTING: core-team (default)
CONFIDENCE: high
```

Example (v2.1 — with related decisions):

```
CLASSIFICATION: TEAM
REASONING: Data-layer research + decision; tags match Data Team.
RECOMMENDATION: Run `/teamify "compare PostgreSQL vs MySQL for OLTP workload"` — it will emit a team prompt using the Data Team (Dara, Imo, Kai).
ROUTING: data-team (matched via tags: data, performance, benchmarks)
RELATED DECISIONS: 2026-04-18-postgres-choice (accepted) — re-opening this decision requires superseding it, not implicit override.
CONFIDENCE: high
```

Example (v2.2 — security tag triggers domain reviewer note):

```
CLASSIFICATION: TEAM
REASONING: JWT + rotating keys is multi-concern + security-sensitive.
RECOMMENDATION: Run `/teamify "implement JWT refresh with rotating keys"` — it will emit a team prompt using the Core Team (Lev, Imo, Kai, Beck).
ROUTING: core-team (matched via scope glob src/auth/**)
DOMAIN REVIEWER: Vera (Auditor) — decisions tagged [security] require both Critic AND Auditor approval per core-team.md `reviewers:` map.
RELATED DECISIONS: 2026-05-02-jwt-algorithm (accepted) — read before implementing; the chosen algorithm constrains refresh design.
CONFIDENCE: high
```

If the project has no governance (`CLAUDE.md` has no TeamGenesis marker), TEAM output omits `ROUTING` and the recommendation says: *"Run `/teamify` — it will generate fresh teammates since no governance file exists yet."*

### Medium-confidence note

When confidence is medium, append one line above `CONFIDENCE:`:

```
NOTE: <what's ambiguous>. If you want a different shape, re-run `/triage` with more context or `/teamify` directly for a team prompt.
```

---

## Step 4: Low-confidence path — AskUserQuestion

When confidence is **low**, do **not** emit a classification. Use `AskUserQuestion` to let the user pick. This is load-bearing: wrong classification is much more expensive than one user click.

Invoke `AskUserQuestion` with a single question, three options, and previews showing what each shape's output would look like:

```
question: "This task could fit multiple shapes. Which is right?"
header: "Task shape"
multiSelect: false
options:
  - label: "SOLO — just do it"
    description: "<reasoning for why SOLO could fit>"
    preview: "CLASSIFICATION: SOLO\nRECOMMENDATION: <what SOLO would look like>\n..."
  - label: "SUBAGENT — delegate investigation"
    description: "<reasoning for why SUBAGENT could fit>"
    preview: "CLASSIFICATION: SUBAGENT\nRECOMMENDATION: Spawn one Agent(Explore) call...\n..."
  - label: "TEAM — full team prompt (Recommended)"
    description: "<reasoning for why TEAM might be safest if ambiguous>"
    preview: "CLASSIFICATION: TEAM\nRECOMMENDATION: Run /teamify...\n..."
```

Mark the safest fallback (usually TEAM for genuinely ambiguous work, since team scaffolding tolerates over-application better than under-application) as `(Recommended)` in its label.

After the user picks, emit the chosen classification in the Step 3 format with `CONFIDENCE: user-confirmed`.

---

## Self-validate before emitting

- [ ] Read `CLAUDE.md` to detect version marker (v2.1 / v2.0 / v1 / fresh).
- [ ] If v2 project: read `.claude/teamgenesis/teams/_index.md` for team scope globs AND tags.
- [ ] If v2.1 project: read `.claude/teamgenesis/decisions/_index.md` to check for related `accepted` decisions.
- [ ] Applied signal rules in order (SOLO → SUBAGENT → TEAM), first match wins.
- [ ] Assigned confidence level (high / medium / low).
- [ ] If low confidence: used `AskUserQuestion`, did not guess.
- [ ] For TEAM: routed to the right team (via scope globs, or tags fallback for v2.1, or defaulted to Core Team with explicit note).
- [ ] For TEAM in v2.1: added `RELATED DECISIONS:` line when task overlaps with accepted decisions.
- [ ] For TEAM in v2.2: added `DOMAIN REVIEWER:` line when task-inferred tags match the winning team's `reviewers:` map.
- [ ] For SUBAGENT: named a specific `subagent_type` and wrote a ready-to-paste prompt.
- [ ] For SOLO: gave a concrete next step with file:line where possible.
- [ ] No preamble, no closing notes, no meta-commentary — only the classification block.

---

## Worked examples by shape

Each example shows input → classification output. Full signal rules and deeper examples live in `references/triage-signals.md`.

### SOLO examples

**Input:** "Fix broken markdown link to `/docs/setup` in README — it's now `/docs/getting-started.md`."
```
CLASSIFICATION: SOLO
REASONING: Single-file doc edit, no logic change, well-specified.
RECOMMENDATION: Just execute — update the link in README.md. grep confirms it's the only occurrence.
CONFIDENCE: high
```

**Input:** "Add a TODO comment on line 40 of `handler.ts` explaining the retry logic."
```
CLASSIFICATION: SOLO
REASONING: Single-file comment addition, no behavior change.
RECOMMENDATION: Just execute — append TODO at handler.ts:40.
CONFIDENCE: high
```

### SUBAGENT examples

**Input:** "Which files import `lodash`?"
```
CLASSIFICATION: SUBAGENT
REASONING: Bounded read-only grep, single-artifact output.
RECOMMENDATION: Spawn one Agent call.
  - subagent_type: Explore
  - Prompt: "Find every file that imports `lodash` across the repo. Return full paths, one per line, no commentary."
CONFIDENCE: high
```

**Input:** "Summarize what `src/billing/invoice.ts` does."
```
CLASSIFICATION: SUBAGENT
REASONING: Single-file read-and-summarize, bounded output, no synthesis across concerns.
RECOMMENDATION: Spawn one Agent call.
  - subagent_type: Explore
  - Prompt: "Read `src/billing/invoice.ts` and summarize: exported API, data flow, external dependencies, side effects. Under 300 words."
CONFIDENCE: high
```

### TEAM examples

**Input:** "Add password reset flow with tests and review."
```
CLASSIFICATION: TEAM
REASONING: Multi-concern (design + impl + tests + review); security-sensitive (src/auth/**); iteration likely.
RECOMMENDATION: Run `/teamify "add password reset flow with tests"` — it will emit a 9-section team prompt using the Core Team (Lev, Imo, Kai, Beck).
ROUTING: core-team (default)
CONFIDENCE: high
```

**Input:** "Redesign the dashboard layout with an accessibility pass."
```
CLASSIFICATION: TEAM
REASONING: Design + a11y review is multi-concern; files match Frontend Squad scope.
RECOMMENDATION: Run `/teamify "redesign dashboard layout with a11y pass"` — it will emit a team prompt using the Frontend Squad (Iris, Fen, Saga).
ROUTING: frontend-squad (matched via src/web/** scope glob)
CONFIDENCE: high
```

---

## Integration with other TeamGenesis skills

- **Before `/teamify`:** if a user is unsure whether their task needs a team, they run `/triage` first and get a clean recommendation.
- **Called by `/teamify`:** when `/teamify` detects that a raw task looks SOLO-shaped, it asks the user via `AskUserQuestion` to run `/triage` first (rather than silently emitting a team prompt for a trivial task).
- **Called by `/team-genesis`:** not called. `/team-genesis` handles setup, not per-task classification.

`/triage` is a pure classifier — it never writes files and never dispatches agents. It reads, classifies, and returns.
