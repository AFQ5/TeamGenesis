---
name: teamify
description: "Rewrite a raw task into a ready-to-paste Claude Code prompt that forces an agent team (not ephemeral subagents). Reads .claude/teamgenesis/teams/ on v2 projects to reuse the right team's roster and contracts — routes by scope globs so frontend tasks go to Frontend Squad, backend tasks go to Core Team, etc. Falls back to v1 governance block or fresh generation when no team files exist. Use whenever a task has multiple concerns (design + review, research + synthesis, build + audit) or whenever the user asks for parallel specialists. Run /triage first if unsure whether the task needs a team. Trigger phrases: teamify, rewrite as team prompt, turn this into an agent team, make this a team task, team prompt for this, force team pattern, parallel agents for this task, team this up."
tags: [agents, team, prompt, multi-agent, coordination, teamify]
---

# Teamify: Task-to-Team Prompt Transformer

You rewrite the user's raw task into **one Claude Code prompt** that uses a coordinated agent team. The emitted prompt is ready to paste — the user does nothing else to it.

## Why teams beat subagents here

An **agent team** is persistent, parallel, and cross-communicates via `SendMessage`. Specialists commit fully to one concern, conflicts surface via cross-talk before integration, and named agents create accountability across turns.

A **subagent** (the `Agent` tool) is fire-and-forget — it returns one result and disappears, which is fine for bounded investigations but wrong for tasks with multiple concerns that benefit from review or iteration.

This skill produces the prompt that forces the team pattern. It does not execute the task.

**Do NOT use this skill for:** Actually doing the task, writing code, research, analysis, or any output other than the one final prompt. For classification of whether a task even needs a team, use `/triage` first.

---

## ⚠️ Step 1: Detect governance version (READ THIS FIRST)

Read `CLAUDE.md` and determine the project's governance state:

| Marker found in CLAUDE.md | Mode |
|---|---|
| `<!-- TeamGenesis v2.2.0` | **v2.2 mode** — read team files, use tags routing, decision-writing with domain reviewers, agent-initiated snapshots documented, state-enforcement hooks assumed present |
| `<!-- TeamGenesis v2.1.0` | **v2.1 mode** — read team files, tags routing, decision-writing (Critic-only approval) |
| `<!-- TeamGenesis v2.0.0` | **v2.0 mode** — read team files from `.claude/teamgenesis/teams/`, no tags routing, no decisions |
| `<!-- TeamGenesis v1.0.0` | **v1 mode** — read inline `## Team Governance` block (backward compat) |
| `## Team Governance` heading, no marker | **v1 mode** with warning (hand-edited v1) |
| No governance block | **fresh mode** — generate a team inline from the task domain |

Detection is mandatory. Skipping it defeats the integration — every task gets a random team, state stays stale, governance drifts.

---

## Step 2: Shape-mismatch check (AskUserQuestion)

If the raw task looks **SOLO** (trivial single-file edit, fix typo, rename, bump version) or **SUBAGENT** (bounded read-only lookup, "find all X", "summarize Y"), pause before generating anything and use `AskUserQuestion`:

```
question: "This task doesn't look team-shaped. What would you like?"
header: "Task shape"
options:
  - "Run /triage first for a proper classification (Recommended)"
  - "Force team anyway — emit a 9-section team prompt"
```

Do not silently emit a team prompt for a trivial task. Team scaffolding on a single-line rename wastes tokens and creates friction the user will feel every time. If the user picks "Force team," proceed to Step 3. If "Run /triage," exit with the one-line recommendation: *"Run `/triage \"<verbatim task>\"` first — it will pick the right shape."*

Signals that trigger the shape-mismatch check:

- Raw task mentions a single file and ≤ 30 LoC of change.
- Raw task starts with "find", "list", "summarize", "show me", "which files" — SUBAGENT-shaped.
- Raw task is a rename, version bump, comment addition, broken-link fix.

When in doubt, skip the check and proceed to Step 3 — forcing users through AskUserQuestion on obviously team-shaped tasks creates noise.

---

## Step 3: Team selection (v2 mode)

For v2 projects, route the task to the right team.

### Read the team index

Open `.claude/teamgenesis/teams/_index.md` — one I/O call gives you every team, scope globs, and status.

### Match scope globs (v2.0+)

Extract file paths from the raw task (including inferred from "Files to inspect" if the user named them). For each path, match against every team's `scope_globs` minus `scope_excludes`. Count hits per team.

| Match result | Action |
|---|---|
| All paths route to one team | Use that team. |
| Paths split across N teams, one team clearly dominates | Use the dominant team. Emit delegation instructions for the minor touch-points. |
| Paths split evenly across multiple teams — no clear winner | Use `AskUserQuestion` — see the multi-team collision subsection. |
| No paths mentioned (abstract task) | Fall through to tag-based routing (v2.1) or default to Core Team (v2.0). |

### Match by tags (v2.1 only) — when paths don't match

For abstract tasks with no file paths — "research how to handle rate limiting", "compare PostgreSQL vs MySQL for our use case", "document the auth flow" — `scope_globs` can't help because there's nothing to match. v2.1 adds tag-based routing as a fallback:

1. Extract keywords from the raw task (lowercase, deduplicated, stop-words removed).
2. For each team, check the `tags:` field in its frontmatter for overlap with the extracted keywords.
3. Score each team by count of tag-keyword intersections. Use the highest-scoring team.
4. Ties → `AskUserQuestion` with matching teams as options.
5. No team has any tag match → default to Core Team and add a Context note: "Task routed to Core Team by default — no team tags matched keywords. Consider adding tags to a specialized team if this kind of task recurs."

Example: a task "compare PostgreSQL vs MySQL for OLTP" against teams with tags `[core, backend, default]` and `[data, performance, benchmarks]` would route to the second team — three keywords in the task ("postgresql"/"mysql" both data-related, "oltp" is a performance/data keyword) match three of its tags.

### Multi-team collision — AskUserQuestion

### Multi-team collision — AskUserQuestion

When two or more teams tie on scope match, do **not** guess:

```
question: "This task touches multiple teams' scope. Which should own it?"
header: "Owning team"
options:
  - "{Core Team — scope: **, default}"
  - "{Frontend Squad — scope: src/web/**, src/ui/**}"
  - "{Migration Strike — scope: prisma/**, migrations/**}"
```

Each option's description cites the team's scope globs. After selection, use the chosen team; add a Context-section note in the emitted prompt about the cross-team nature of the work.

### Read the winning team's file

Open `.claude/teamgenesis/teams/<team-id>.md`. Extract:

- `members:` — full roster with names, roles, `owns` globs, `shared_with`
- `contracts:` — typed input/output pairs between agent IDs
- `source_of_truth:` — authoritative spec for the project
- Body — Must NOT / DoD / stop conditions per member (needed for emitted prompt depth)

---

## Step 3 (alt): v1 mode

If Step 1 detected v1:

- Parse the inline `## Team Governance` block in `CLAUDE.md` — Team Roster, Handoff Contracts, and Agent State.
- Use those agents verbatim in the emitted prompt.
- Instruct agents to update the **inline** `### Agent State` table (not `.claude/teamgenesis/state/agent-state.md`, which doesn't exist in v1).
- Add one-line note in emitted prompt's Context: *"This project is on TeamGenesis v1. Consider migrating to v2 for multi-team support — run `/team-genesis`."*

---

## Step 3 (alt): fresh mode

If Step 1 detected no governance:

- Generate 3–5 teammates from scratch based on the task domain. Read `../team-genesis/references/project-type-profiles.md` for core role templates (Architect / Implementer / Critic) and specialist calibration examples.
- Give each teammate a short name in quotes (Architect "Lev", Implementer "Imo", Critic "Kai", specialists pick distinct names).
- Use the same vocabulary as team-genesis — Team Roster, Handoff Contracts, `SendMessage` — so the user can later run `/team-genesis` to formalize without re-learning concepts.
- Add one-line note in emitted prompt's Context: *"No governance file found — this team is generated per-task. Run `/team-genesis` to persist a reusable team across tasks."*

---

## Step 4: Classify task type

Pick one primary type. Requirements in Step 5 branch on this.

| Type | Signals in the raw task |
|---|---|
| **Design** | "build", "create UI", "make a component", "design", "style" |
| **Evaluation / QA** | "review", "audit", "judge", "find issues in", "rate the X" |
| **Performance** | "optimize", "profile", "make faster", "reduce bundle", "benchmark" |
| **Research / Docs** | "research", "compare", "document", "summarize across files" |
| **Implementation** | "implement", "add feature", "fix bug", "migrate", "refactor" |

If hybrid, pick the dominant concern and state it in the emitted prompt's Context section. Ambiguous classification is a quiet failure mode.

---

## Step 5: Emit the prompt

Output exactly one prompt using these nine sections in order. No preamble, no closing, no explanation outside the prompt.

```
1. Objective
2. Context
3. Team setup
4. Team rules
5. Detailed responsibilities
6. Collaboration rules
7. Files to inspect
8. Output rules
9. Final response expectation
```

### Mandatory behaviors in the emitted prompt

The emitted prompt MUST contain, verbatim or paraphrased:

- An opening line instructing the assistant to **use an agent team, not subagents**.
- The selected teammates, each with role title + name in quotes (from the winning team file).
- Instruction to **work in parallel where the task allows**.
- Instruction to **cross-communicate using `SendMessage`** — specify which pairs should talk and about what (pull cross-talk pairs from the team's `contracts:` entries).
- If files/folders are mentioned in the raw task: **"Inspect these first before any other work"** with exact paths.
- If output files/folders are mentioned: **exact write targets**, never guessing.
- Task-type quality bar:
  - **Evaluation:** strict judgment with pass/fail per criterion.
  - **Design:** concrete design output (files, working code), not descriptions.
  - **QA:** rejection reasons tied to specific files/lines.
  - **Performance:** benchmarks with numbers, bottlenecks identified with evidence, prioritized fixes.
  - **Research:** sourced findings (cite files, functions, line numbers), not opinion.
  - **Implementation:** plan-before-code gate, typed contracts between agents, tests required.
- **v2.2 mode only:** explicit instructions — *"Follow handoff contracts from `.claude/teamgenesis/teams/<team-id>.md`. Update your row in `.claude/teamgenesis/state/agent-state.md` after each completed task (state-enforcement hooks will remind you if you forget). Do not spawn new agents — use the team defined there. Any non-trivial choice (library, pattern, architectural approach, rejected alternative) → write a decision file at `.claude/teamgenesis/decisions/YYYY-MM-DD-<slug>.md` with `status: proposed`. The Critic reviews; if the decision's tags match entries in the team's `reviewers:` map, the matching domain reviewer(s) must also approve before `status: accepted`. Before any risky work (major refactor, bulk file move, destructive migration), write a snapshot file to `.claude/teamgenesis/state/snapshots/` as a rollback anchor."*
- **v2.1 mode only:** explicit instructions — *"Follow handoff contracts from `.claude/teamgenesis/teams/<team-id>.md`. Update your row in `.claude/teamgenesis/state/agent-state.md` after each completed task. Do not spawn new agents — use the team defined there. Any non-trivial choice (library, pattern, architectural approach, rejected alternative) → write a decision file at `.claude/teamgenesis/decisions/YYYY-MM-DD-<slug>.md` with `status: proposed`. The Critic reviews and flips to `status: accepted` or `status: rejected` before downstream work proceeds."*
- **v2.0 mode only:** *"Follow handoff contracts from `.claude/teamgenesis/teams/<team-id>.md`. Update your row in `.claude/teamgenesis/state/agent-state.md` after each completed task. Do not spawn new agents — use the team defined there."*
- **v1 mode only:** *"Follow handoff contracts from the `## Team Governance` section in `CLAUDE.md`. Update your row in the inline Agent State table. Do not spawn new agents."*
- **Fresh mode only:** *"These agents are generated per-task. If the user wants a persistent team, run `/team-genesis` after this task completes."*

### v2.2 domain-reviewer inclusion

When emitting a v2.2 prompt, inspect the winning team file's `reviewers:` map. If non-empty, include the relevant reviewer member-ids by name in the Team setup section so agents know who approves what:

```
### Team setup
[... core roster ...]
Domain reviewers: Auditor "Vera" approves decisions tagged [security]; DBA "Dara" approves decisions tagged [data, migrations].
```

If the team has no `reviewers:` declared, omit this line — don't print an empty placeholder.

### NEVER include in the emitted prompt

- **NEVER** instruct the assistant to spawn subagents when the task has multiple concerns. Teams are the point.
- **NEVER** use vague filler: "work together well", "ensure quality output", "collaborate effectively."
- **NEVER** use hedge words (*try to, ideally, where possible*) outside the single parallel-work clause.
- **NEVER** include placeholder text: `[fill in]`, `[customize]`, `[TODO]`.
- **NEVER** add meta-commentary ("This prompt is structured this way because…").
- **NEVER** rename or substitute agents when a team file exists — use the names verbatim.

---

## Step 6: Output constraints

These are non-negotiable. The entire value is pasteability:

- Return **only** the one final prompt.
- No explanation before or after.
- No intro text ("Here's your prompt:", "I've written this for you:").
- No notes, caveats, or "let me know if…"
- No surrounding quotes unless they appear inside the prompt itself.
- No markdown code fences around the whole prompt unless the prompt content is meant to include them.

---

## Self-validate before emitting

- [ ] Step 1 completed: governance version detected correctly (v2.2 / v2.1 / v2.0 / v1 / fresh).
- [ ] Step 2 shape-mismatch check done for potentially trivial tasks.
- [ ] v2.x mode: `_index.md` read, team selected via glob match OR tag match fallback when paths absent.
- [ ] v2.2 mode: emitted prompt cites contracts file + state file + decision-writing with domain-reviewer awareness + snapshot-before-risky-work instruction.
- [ ] v2.2 mode: if winning team has non-empty `reviewers:` map, domain reviewers are named in the Team setup section of the emitted prompt.
- [ ] v2.1 mode: emitted prompt cites contracts file + state file + decision-writing with Critic-only approval.
- [ ] v2.0 mode: same as v2.1 minus the decision-writing clause.
- [ ] v1 mode: emitted prompt cites the inline Agent State table. No decision-writing clause.
- [ ] Fresh mode: note added suggesting `/team-genesis` for persistence.
- [ ] Nine sections present in the emitted prompt, in order.
- [ ] Opening line says "agent team, not subagents."
- [ ] `SendMessage` mentioned with specific cross-talk pairs named.
- [ ] Task-type quality bar applied.
- [ ] File inspection + output targets handled if the raw task mentioned them.
- [ ] No preamble, no closing notes, no meta-commentary outside the prompt.
- [ ] Quality bar satisfied: specific, strict, practical, ready to paste, no vague filler.

---

## Examples

### v2.1 mode — routed by scope

**Raw:** "Add password reset flow to TaskFlow."

→ Step 1: v2.1 marker detected. Step 2: not shape-mismatch (multi-concern). Step 3: read `_index.md`, paths match Core Team (no `src/web/**` or `migrations/**` — core-team default). Read `core-team.md`: Architect "Lev", Implementer "Imo", Critic "Kai", Backend "Beck". Emit 9-section prompt reusing those names, citing `contracts:` pair (architect→implementer: Prisma schema + TS types), instructing agents to update `.claude/teamgenesis/state/agent-state.md` AND log any non-trivial choices to `.claude/teamgenesis/decisions/`.

### v2.1 mode — routed by tags (no file paths)

**Raw:** "Research whether we should adopt Drizzle instead of Prisma for the data layer."

→ Step 1: v2.1 marker. Step 2: not shape-mismatch (this is an investigation + decision). Step 3: no file paths. Fall through to tag routing. Keywords: `["research", "adopt", "drizzle", "prisma", "data", "layer"]`. Core Team tags `[core, backend, default]` match 1 ("backend" adjacent to "data"). Data Team tags `[data, orm, migrations]` match 2 (data, orm via drizzle/prisma). Route to Data Team. Emit 9-section prompt with a note in Context: *"This is a research + decision task. Write the outcome as a decision file (`.claude/teamgenesis/decisions/YYYY-MM-DD-drizzle-vs-prisma.md`) with `status: proposed`. Critic reviews before commitment."*

### v2.2 mode — security-tagged decision with domain reviewer

**Raw:** "Implement JWT token refresh with rotating keys."

→ Step 1: v2.2 marker detected. Step 2: not shape-mismatch (multi-concern, security-sensitive). Step 3: paths match Core Team (src/auth/**). Read `core-team.md`: roster includes Architect "Lev", Implementer "Imo", Critic "Kai", and `reviewers: {security: [auditor]}` (Auditor "Vera" is a shared member for security decisions). Emit 9-section prompt listing Lev, Imo, Kai in primary roster + a "Domain reviewers" line naming Vera for security-tagged decisions. Instruction included in Team rules: *"Write decision files for non-trivial choices. Decisions tagged [security] require BOTH Kai (Critic) AND Vera (Auditor) in reviewed_by before status: accepted."* Also includes the state-update reminder now that hooks are in place.

### v2 mode — multi-team collision

**Raw:** "Redesign the dashboard and update the backend API it talks to."

→ Step 1: v2. Step 3: paths split across Frontend Squad (`src/web/**`) and Core Team (`src/api/**`). `AskUserQuestion` — user picks Core Team as orchestrator. Emit 9-section prompt using Core Team roster with delegation note: *"This task also touches Frontend Squad's scope — deliver API changes first, then hand off to Frontend Squad via a decision note."*

### Shape-mismatch caught

**Raw:** "Fix the typo in README.md — 'recieve' should be 'receive'."

→ Step 2: SOLO-shaped (single file, trivial edit). `AskUserQuestion` — "Run /triage first" vs "Force team anyway". User picks /triage. Exit with: *"Run `/triage \"fix typo in README.md\"` first."*

### v1 mode — backward compat

**Raw:** "Add notifications to TaskFlow." (project on v1)

→ Step 1: v1 marker. Step 3 (alt): parse inline `## Team Governance`, extract agents. Emit 9-section prompt using v1 agents, instructing updates to inline Agent State table, with one-line note suggesting migration to v2.

### Fresh mode — no governance

**Raw:** "Audit this new repo for security issues."

→ Step 1: no governance marker. Step 3 (alt): generate Auditor "Vera", QA-Reviewer "Kai", Judge "Noor" from task domain (evaluation). Emit 9-section prompt with note: *"No governance file found. Run `/team-genesis` to persist a reusable team across tasks."*

---

## Reference Floor

Minimum quality bar for a **Team setup** section in an emitted prompt:

```
### Team setup
Use an agent team, not subagents. This task uses the Core Team from .claude/teamgenesis/teams/core-team.md:
- Architect "Lev" — owns prisma/schema.prisma + src/types/**
- Implementer "Imo" — owns src/** (except src/web/** and src/types/**)
- Critic "Kai" — reviews plans, no file ownership
- Backend "Beck" — owns src/api/** + src/db/**

All four read PROJECT_BRIEF.md §4 before any analysis. Lev and Beck can work in parallel on schema + API surface; both hand off to Imo via SendMessage for implementation. Kai reviews the plan before Imo writes code.
```

Minimum quality bar for a **Collaboration rules** section:

```
### Collaboration rules
- Lev → Imo via SendMessage: Prisma schema (prisma/schema.prisma) + TS types (src/types/*.ts).
- Beck → Imo via SendMessage: API contract (src/api/contracts.md) with request/response shapes.
- Imo → Kai via SendMessage: plan doc (docs/plans/password-reset.md) with steps, files, edge cases, tests, rollback.
- Kai → Imo: pass/fail per plan section with specific feedback.
- Agents update their row in .claude/teamgenesis/state/agent-state.md after each completed task.
- If any agent detects an ambiguity in PROJECT_BRIEF.md, halt and escalate to user — do not guess.
```

Every emitted prompt must meet or exceed this specificity. Vague prompts produce vague teams.

---

## Why this skill exists

Users write tasks as monoliths ("build a dashboard", "audit the auth"). Claude Code's default is solo execution or one-shot subagents. For tasks with multiple concerns, a persistent team produces better output because:

1. Specialists commit fully to one concern — no averaging.
2. Cross-talk via `SendMessage` surfaces conflicts before integration.
3. Parallel work is actually parallel, not sequential agent spawns.
4. Named agents create accountability — "Iris's component" is trackable; "the subagent's output" is not.
5. Paired with `/team-genesis`, the same agents persist across every task and their state accumulates in `.claude/teamgenesis/state/agent-state.md` instead of being reinvented.
6. Paired with `/triage`, the team pattern only fires when it adds value — trivial tasks and bounded lookups get routed to the right shape (SOLO / SUBAGENT) instead of wasting team scaffolding.

Teamify is the transformer that makes the team pattern the default **for the tasks that need it** — no more, no less.
