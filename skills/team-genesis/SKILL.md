---
name: team-genesis
description: "Generate multi-team Agent Team governance for a project. Writes a compact index to CLAUDE.md (auto-loaded every session) + detailed team specs, decision log, state snapshots, and state-enforcement hooks under .claude/teamgenesis/. Supports multiple teams, domain-specific decision approvers (v2.2), live agent state, dated decision log with Critic + domain reviewer approval, auto + manual + agent-initiated state snapshots, and v1 → v2 migration. Pairs with /teamify (per-task prompts) and /triage (task shape classifier). Use when creating a new multi-agent team, setting up agent roles, adding a specialized team, creating a state snapshot, installing or removing state-enforcement hooks, rebuilding indexes, approving decisions, or migrating from an older version. Trigger phrases: create agent team, set up team prompt, generate team charter, new agent team, team genesis, spin up agents, agent coordination, add a team, migrate to v2, specialized team, snapshot team state, state snapshot, install state hooks, enforce state updates, rebuild team index, rebuild decision index."
tags: [agents, team, governance, architecture, multi-agent, coordination, decisions, snapshots, hooks]
---

# TeamGenesis v2.2: Multi-Team Governance Generator

You generate agent-team governance as a small **hydrated index** in `CLAUDE.md` (auto-loaded every session) plus **detailed specs, decisions, snapshots, and hooks** in `.claude/teamgenesis/` and the project's `.claude/settings.json` (loaded on-demand, enforced by Claude Code). The index carries enough for turn-1 agents to work; depth lives in nested files read by `/teamify`, `/triage`, or agents when they need history.

## File layout produced

```
<project-root>/
├── CLAUDE.md                                   # committed, auto-loaded. 45–70 lines.
├── CLAUDE.local.md                             # gitignored, private scratch.
└── .claude/
    ├── settings.json                           # (v2.2) hook entries, committed — if user chose this target
    ├── settings.local.json                     # (v2.2) hook entries, gitignored — if user chose this target
    └── teamgenesis/
        ├── config.md                           # plugin metadata
        ├── teams/
        │   ├── _index.md                       # one-row-per-team directory
        │   ├── core-team.md                    # default team (always exists)
        │   └── [specialized-team].md           # optional, may include reviewers: map (v2.2)
        ├── decisions/                          # (v2.1) decision log
        │   ├── _index.md
        │   └── YYYY-MM-DD-<slug>.md            # reviewed_by is now a list (v2.2)
        └── state/
            ├── agent-state.md                  # live state, sectioned by team
            └── snapshots/                      # (v2.1+) point-in-time captures
                └── YYYY-MM-DDTHHMM-<label>.md  # auto | manual | agent (v2.2)
```

Canonical schemas for every file are in `references/file-format-spec.md`. Workflow detail:

- Decisions and domain approvers: `references/decision-log-spec.md`
- Snapshot triggers (including v2.2 agent-initiated): `references/snapshot-spec.md`
- Hook architecture, installation, modes: `references/hooks-spec.md`

Generation uses templates in `templates/*.tmpl` with `{{PLACEHOLDER_NAME}}` syntax — see `file-format-spec.md §10`.

## Companion skills

- **`/teamify`** reads `.claude/teamgenesis/teams/_index.md` + the winning team file to emit per-task team prompts. Same roster across every task in the project.
- **`/triage`** classifies a raw task as SOLO / SUBAGENT / TEAM so the user knows whether to execute directly, dispatch one subagent, or run `/teamify`.

**Do NOT use this skill for:** Writing code, per-task prompts, code review, debugging, or documentation. Per-task work goes through `/teamify` (after optional `/triage`).

---

## All user input uses AskUserQuestion

This skill never asks free-text questions in chat. Every input — project details, continue/update/new choice, migration confirmation, team selection, specialist role picks — goes through `AskUserQuestion`. Batch related questions (up to 4) in a single call. Use `preview` panels on single-select questions when options differ in output shape.

Forbidden phrasings in this skill's output: "Please provide...", "What is your...", "Would you like... (yes/no)", "Y/N?". If you catch yourself typing any of these, redirect to `AskUserQuestion`.

---

## Step 0: Detect project state

Before anything else, read `CLAUDE.md` (if present) and classify:

| Marker found | State | Flow |
|---|---|---|
| `<!-- TeamGenesis v2.0.0` | v2 project | Step 1A (existing v2) |
| `<!-- TeamGenesis v1.0.0` | v1 project | Step 1B (migration) |
| `## Team Governance` heading without any marker | corrupted v1 | Step 1B with warning |
| No `## Team Governance` section (or no `CLAUDE.md`) | fresh install | Step 1C (fresh) |

This check is mandatory. Skipping it risks double-migrating, duplicating teams, or wiping state.

---

## Step 1A: Existing v2 project — pick an operation

Use `AskUserQuestion` with 4 options (the tool's maximum). Pick the 4 most likely to apply based on the user's trigger phrase; leave the others as implicit options surfaced on request.

The full v2.2 operation set:

| Operation | What it does |
|---|---|
| Continue | Resume work with existing teams. No writes. |
| Update | Revise roster / contracts / rules / reviewers (v2.2) for an existing team. State preserved. |
| Add specialized team | Create a new team alongside existing ones. Auto-snapshot before write. |
| Create snapshot | Manual point-in-time capture of agent state. |
| Install hooks (v2.2) | Write state-enforcement hooks into `.claude/settings.json` or `.local.json`. |
| Uninstall hooks (v2.2) | Remove state-enforcement hooks (identified by marker). |
| Approve decision | Critic (or domain reviewer) flips a proposed decision to accepted/rejected. |
| Rebuild index (v2.2) | Regenerate `teams/_index.md` or `decisions/_index.md` from canonical files (cleanup after manual edits). |
| Regenerate | Archive all teams and start fresh. Destructive — only surface when explicitly requested. |

Heuristics for which 4 to show:

- First-time v2 user running on existing v2.1 project → show Continue / Update / Add team / Install hooks.
- User mentions "snapshot" in trigger → show Create snapshot / Continue / Update / Install hooks.
- User mentions "approve" or "review" in trigger → show Approve decision / Continue / Update / Rebuild index.
- Default → Continue / Update / Add team / Create snapshot.

If the user needs an operation that isn't in the 4 shown, they pick "Other" and `AskUserQuestion` handles custom input.

### Continue
Read `.claude/teamgenesis/state/agent-state.md` and summarize for the user: active tasks per agent, blockers, last-updated timestamps. Offer to open the Source of Truth for reference. Exit — no writes.

### Update
Ask (via `AskUserQuestion`) what changes: roster, contracts, rules, security invariants, Source of Truth path. Apply updates to the relevant team file. Bump the team's `version:` field and append a Change history line. Rewrite `_index.md` if scope globs changed. Leave state untouched.

### Add specialized team
Go to Step 2 with the intent to create a **new** team file alongside existing ones. Before generating, ask (via `AskUserQuestion`) for: team purpose (single line), scope globs (e.g., `src/web/**`), tags for routing (e.g., `[design, a11y, frontend]`), and specialist roles beyond the three cores. Check for scope overlap with existing teams — if overlap found, ask the user how to resolve (add `scope_excludes`, mark members `shared_with`, or cancel).

**Before writing the new team file**, auto-snapshot `agent-state.md` with label `team-added-<team-id>` (see `references/snapshot-spec.md`). The snapshot captures state *before* the governance change.

### Create snapshot
Manual snapshot on demand. Ask via `AskUserQuestion` for the label (e.g., `before-auth-refactor`, `friday-checkpoint`). Sanitize to lowercase-hyphen. Write the snapshot file per `references/snapshot-spec.md`. No other files change.

### Install hooks (v2.2)

State-enforcement hooks install the "did you update agent-state.md?" check into the project's Claude Code settings. See `references/hooks-spec.md` for full architecture.

1. Read `.claude/settings.json` and `.claude/settings.local.json` if they exist. Parse to check for existing hook entries.
2. Check for existing TeamGenesis hook entries (grep for `{{TEAMGENESIS_HOOK_MARKER}}`). If found, ask via `AskUserQuestion` whether to update in place, replace, or skip.
3. If no existing entries, read `templates/settings-hooks.json.tmpl`. Fill placeholders: `{{HOOK_MODE}}` → `warn` (default), `{{POSTTOOL_THRESHOLD}}` → `3`, `{{STALE_THRESHOLD_MINUTES}}` → `30`.
4. Compute the merge with any existing settings (preserve other plugins' hooks, other top-level keys, etc.).
5. Use `AskUserQuestion` with three options and the full before/after diff as preview:
   - "Write to `.claude/settings.json` (committed, shared with team)" — recommended for team projects
   - "Write to `.claude/settings.local.json` (gitignored, personal)" — recommended for individual adoption
   - "Skip — show me the config so I can copy manually" — print the JSON block and exit
6. On write, validate the resulting JSON before saving. If it parses cleanly, write; otherwise abort with specific error.
7. Print confirmation with the path written and a one-line summary of what the hooks do.

### Uninstall hooks (v2.2)

1. Read `.claude/settings.json` and `.claude/settings.local.json`.
2. Grep each for `{{TEAMGENESIS_HOOK_MARKER}}`. Remove any hook entries containing the marker. Remove the `teamgenesis:` top-level config block.
3. Preserve all other hook entries (from other plugins or user customizations).
4. Validate resulting JSON. Write.
5. Print summary: which file(s) were modified, how many entries removed.

### Approve decision (v2.2)

When a decision file exists with `status: proposed`:

1. Ask via `AskUserQuestion` which pending decision (if multiple in `decisions/_index.md`). Each option shows the decision title and tags.
2. Open the selected decision file. Show summary to user (context + chosen option).
3. Determine required approvers: Critic always required. If the decision's tags match entries in the team's `reviewers:` map (v2.2), those domain reviewers are also required.
4. Ask via `AskUserQuestion` which role the current user is acting as (Critic / domain reviewer matching tags / both). Add that member-id to `reviewed_by`.
5. If all required approvers are now in `reviewed_by`, set `status: accepted` (or `rejected` if the user picks that option) and `reviewed_at: {now}`.
6. If more approvers are needed, keep `status: proposed`, update `reviewed_by` incrementally, and print: "N of M approvers recorded. Status stays proposed until {remaining} approves."
7. Regenerate `decisions/_index.md` to reflect the new status or reviewer count.

### Rebuild index (v2.2)

Utility for recovering from drift between `_index.md` files and the canonical team/decision files. Ask via `AskUserQuestion` which index to rebuild:

- "Teams index (`teams/_index.md`)"
- "Decisions index (`decisions/_index.md`)"
- "Both"

Then:

1. Glob the appropriate directory (`teams/*.md` or `decisions/*.md`, excluding `_archive/`).
2. For each file, parse frontmatter and validate against the schema.
3. If any file fails validation, print the violation and skip it (index rebuild should not block on one corrupt file).
4. Regenerate `_index.md` from the validated entries using the correct template (`teams-index.tmpl` or `decisions-index.tmpl`).
5. Print summary: N entries indexed, M entries skipped due to validation errors (with specifics).

### Regenerate
Archive all existing team files (move to `teams/_archive/YYYY-MM-DD-<id>.md`, flip `status: archived`). Auto-snapshot state before the wipe with label `pre-regenerate`. Enter fresh flow (Step 1C) with the user's new inputs.

---

## Step 1B: v1 project — migration

Load `references/migration-v1-to-v2.md` and follow it. The short version:

1. Parse the v1 `## Team Governance` block (roster, contracts, rules, state, Source of Truth, security invariants).
2. Use `AskUserQuestion` with two options — "Migrate with v1 backup (Recommended)" vs "Stay on v1" — and a preview of the directory structure after migration.
3. On confirm: write nested files first (config, core-team, _index, agent-state), validate them, then rewrite `CLAUDE.md` to v2 with the original v1 block preserved at the bottom as an HTML-commented backup.
4. Handle partial-failure modes per the reference file — do not auto-rollback.
5. Print a completion summary and rollback instructions.

Migration is atomic-ish: if any nested write fails, `CLAUDE.md` stays untouched. If `CLAUDE.md` rewrite fails after nested writes succeed, explicit recovery instructions are printed.

---

## Step 1C: Fresh install — gather inputs

Use a single `AskUserQuestion` call with 3–4 batched questions for the required inputs. Offer defaults as options where possible; "Other" is automatic for custom values.

**Required inputs** (all batched in one `AskUserQuestion`):

1. **Project Name** — short identifier for the generated marker and team files.
2. **Primary Goal** — one sentence. Options can be common goals (API service, web app, CLI tool, data pipeline, library) plus "Other" for custom.
3. **Tech Stack** — language + framework + runtime. Offer common stacks as options.
4. **Source of Truth file** — path to the canonical spec (e.g., `PROJECT_BRIEF.md`). If the file doesn't exist, ask (in a second `AskUserQuestion` call) whether to generate a template or abort.

**Optional inputs** (ask only if the user indicates they want to customize; defaults otherwise):

5. **Security invariants** — default: no secrets in code, validate input, parameterized queries, escape HTML.
6. **Specialist roles** — default: auto-pick based on project type. User can override via `AskUserQuestion` with options drawn from `references/project-type-profiles.md`.

If inputs are provided upfront in the user's trigger message (e.g., `/team-genesis` with a one-line project description), skip the `AskUserQuestion` call entirely and proceed. Re-prompt only for missing required fields.

---

## Step 2: Select agent roles

Read `references/project-type-profiles.md` for core-role templates and specialist calibration examples.

**Always include three cores:**
- **Architect** — system design, schemas, interface contracts
- **Implementer** — production code per approved plans
- **Critic** — plan review, quality gates, drift checks

**Add 1–3 specialists** based on project type. Examples in `project-type-profiles.md`:
- Web App → Frontend Specialist, DevOps
- API Service → API Designer, DevOps
- CLI → CLI/DX Specialist
- Library → API Designer, DX/Documentation
- Data Pipeline → Data Engineer, DevOps

Every role must have: scope (owned globs), boundaries ("Must NOT"), DoD (binary checks), stop conditions (trigger+action). Quality floors in the Quality Floors section below.

Assign each member a short **name in quotes** (e.g., `Architect "Lev"`). Names make cross-talk traceable in emitted team prompts. Use suggested names: Architect → Lev, Implementer → Imo, Critic → Kai; pick distinct names for specialists (avoid collisions across teams in the same project).

For **"Add specialized team"** (Step 1A), the user has already chosen scope globs and specialists via `AskUserQuestion`. Cores may or may not be added — if the specialized team reuses the Core Team's Critic, mark `shared_with: [core-team]` on that member and do not duplicate them elsewhere.

---

## Step 3: Generate files (template-driven)

Follow `references/file-format-spec.md` for every file's frontmatter and body structure. **Generate by reading `templates/*.tmpl` and filling `{{PLACEHOLDER_NAME}}` values** — do not compose files inline. After substitution, validate that no unfilled `{{...}}` remains in the output; any remaining placeholder is a bug, abort the write.

Template → output mapping:

| Template | Output location |
|---|---|
| `templates/claude-md.tmpl` | `CLAUDE.md` (governance block only; preserve surrounding content) |
| `templates/config.tmpl` | `.claude/teamgenesis/config.md` |
| `templates/teams-index.tmpl` | `.claude/teamgenesis/teams/_index.md` |
| `templates/team.tmpl` | `.claude/teamgenesis/teams/<id>.md` |
| `templates/state.tmpl` | `.claude/teamgenesis/state/agent-state.md` |
| `templates/snapshot.tmpl` | `.claude/teamgenesis/state/snapshots/<file>.md` |
| `templates/decisions-index.tmpl` | `.claude/teamgenesis/decisions/_index.md` |
| `templates/decision.tmpl` | `.claude/teamgenesis/decisions/<id>.md` |

### Generation order (write nested files before CLAUDE.md)

For a **fresh install**:

1. **Snapshot prerequisite** — none (no prior state to snapshot).
2. **`.claude/teamgenesis/config.md`** — from `config.tmpl`. `{{MIGRATED_FROM}}`/`{{MIGRATED_AT}}` are `null` for fresh.
3. **`.claude/teamgenesis/teams/<team-id>.md`** — from `team.tmpl`. Validate required fields before writing per `file-format-spec.md §4`.
4. **`.claude/teamgenesis/teams/_index.md`** — from `teams-index.tmpl`. Sort: active first (alphabetical by ID), then archived.
5. **`.claude/teamgenesis/state/agent-state.md`** — from `state.tmpl`. All agents start `idle`.
6. **`.claude/teamgenesis/decisions/_index.md`** — from `decisions-index.tmpl`. Empty table body on fresh install.
7. **`CLAUDE.md`** — from `claude-md.tmpl`. Append or replace the `## Team Governance` section. Preserve all non-TeamGenesis content in the file.
8. **`CLAUDE.local.md`** — private scratch. Create with starter template only if file does not already exist. **Never overwrite.**

For **adding a specialized team** (Step 1A):

1. **Auto-snapshot** — write `state/snapshots/YYYY-MM-DDTHHMM-team-added-<team-id>.md` via `snapshot.tmpl`. Source body is current `agent-state.md` verbatim. Do this *before* any other write.
2. **Team file** — `.claude/teamgenesis/teams/<new-team-id>.md` via `team.tmpl`.
3. **Teams index** — regenerate `teams/_index.md` from `teams-index.tmpl` with the new row appended.
4. **State file** — add a new `## <Team Name>` section to `agent-state.md` with agents in `idle`. Do not overwrite other team sections.
5. **CLAUDE.md** — update the Active Teams table and Team Rosters section. Apply budget management if over 80 lines.

For **creating a snapshot** (Step 1A "Create snapshot"):

1. **Snapshot file** — only file written. `snapshot.tmpl` filled with `trigger: manual`, label sanitized from user input.

For **writing a decision** (agent-driven, via `/teamify` boilerplate):

1. **Decision file** — `.claude/teamgenesis/decisions/YYYY-MM-DD-<slug>.md` via `decision.tmpl`. Initial `status: proposed`. See `references/decision-log-spec.md` for authority rules.
2. **Decisions index** — regenerate `decisions/_index.md` from `decisions-index.tmpl` with the new row inserted (status `proposed` sorts to top).

For **Critic approving a decision**:

1. Update frontmatter of the existing decision file: set `status: accepted` (or `rejected`), `reviewed_by: critic`, `reviewed_at: {now}`. Body unchanged for acceptance; rejection appends a "## Rejection rationale" section.
2. Regenerate `decisions/_index.md` to reflect the new status.

### CLAUDE.md hydrated index (target 45–70 lines, hard cap 80)

Template is in `file-format-spec.md §1`. Key sections in order:

- HTML marker with version, date, project name
- Active Teams table (cap 3 rows; overflow line if more)
- Team Rosters (names-only hydration; drop if over budget)
- Governance Invariants (6 compressed rules, no inline rationales — rationales live in team files)
- Routing (one-liners for `/triage` and `/teamify`)
- Where to look (pointers to nested files)

### Budget management

If computed block would exceed 80 lines, apply in order:
1. Cap Active Teams table at 3 rows; add overflow line pointing at `_index.md`.
2. Drop Team Rosters section entirely; `/teamify` will read team files.
3. If still over budget: abort the write, print specific violation, ask user (via `AskUserQuestion`) to archive a team before proceeding.

### Quality floors (every generated element must meet these)

- **Boundaries:** concrete actions (`Must NOT write implementation code`), not vague (`Must NOT overstep`).
- **DoD items:** binary checks (`All unit tests passing`), not subjective (`code is clean`).
- **Contracts:** real artifact with format (`Prisma schema + TS types in src/types/`), not abstract (`data exchange`).
- **Stop conditions:** explicit trigger + action (`if spec ambiguous on data relationship, escalate to user`).

Reference floor example: see bottom of this file.

---

## Step 3.5: Self-validate

Run this checklist silently before any writes. If any box is unchecked, fix before writing.

- [ ] Detected project state correctly (Step 0) — did not confuse v1 / v2.0 / v2.1 / fresh.
- [ ] All user input went through `AskUserQuestion` — no free-text prompts.
- [ ] Templates read from `templates/*.tmpl`; no schemas composed inline in this file.
- [ ] After substitution, no unfilled `{{...}}` remains in any output.
- [ ] Team file frontmatter validates per `file-format-spec.md §4` (required fields, member count 3–6, contracts reference valid member IDs, `id` matches filename).
- [ ] Decision file frontmatter (if writing a decision) validates per `file-format-spec.md §7` (status + reviewer consistency, slug format).
- [ ] Snapshot file frontmatter (if writing a snapshot) validates per `file-format-spec.md §9` (label matches filename, trigger + reason non-null).
- [ ] Every member has Must NOT (≥ 2 items), DoD (≥ 3 binary items), stop conditions (≥ 2).
- [ ] Every contract row has concrete typed input AND typed output.
- [ ] Scope globs don't create silent overlap with other teams — or overlap is resolved via `shared_with` or `scope_excludes`.
- [ ] CLAUDE.md block ≤ 80 lines after full generation.
- [ ] Marker format exactly: `<!-- TeamGenesis v2.2.0 | {DATE} | {PROJECT_NAME} -->`.
- [ ] Nested files written before CLAUDE.md (migration safety).
- [ ] `CLAUDE.local.md` not overwritten if it already exists.

For governance changes (add / archive / supersede team), additionally:

- [ ] Auto-snapshot written **before** the governance change, capturing pre-change state.
- [ ] Snapshot filename follows `YYYY-MM-DDTHHMM-<label>.md` convention.
- [ ] Snapshot body is verbatim `agent-state.md` at capture time — not transformed.

For migration flows, additionally:

- [ ] Pre-migration snapshot written before any v2 file writes.
- [ ] v1 data preserved — roster, contracts, state, Source of Truth, security invariants all carried into v2 files.
- [ ] Original v1 block appended to CLAUDE.md as HTML-commented backup.
- [ ] Marker only written after all files validated.

For decision flows, additionally:

- [ ] Decision authority honored: drafter is any valid member-id; approver list (`reviewed_by`) contains Critic AND any domain reviewer the team's `reviewers:` map requires for the decision's tags (v2.2).
- [ ] `_index.md` row added or updated in the same write batch.
- [ ] Accepted decisions are append-only — do not mutate the Decision section of an accepted decision; supersede with a new file instead.
- [ ] (v2.2) `reviewed_by` is a list, even if only one approver. Backward-compat: single-string form is accepted on read but written as a list going forward.

For hook installation (v2.2), additionally:

- [ ] User consent obtained via `AskUserQuestion` with full before/after diff preview — no writes to settings.json without explicit confirmation.
- [ ] `{{TEAMGENESIS_HOOK_MARKER}}` present in every written hook entry's prompt text so uninstall + upgrade can detect them.
- [ ] Resulting settings.json parses as valid JSON before writing.
- [ ] Other plugins' hook entries and other top-level settings keys are preserved — TeamGenesis touches only its own entries.
- [ ] `teamgenesis:` config block written with sensible defaults (`hook_mode: warn`, `posttool_threshold: 3`, `stale_threshold_minutes: 30`).

---

## Step 4: Output summary

Print a compact summary of what was created or changed:

```
✓ TeamGenesis v2.1.0 — {operation: fresh install / migration / added team / snapshot / decision accepted}
  Project: {PROJECT_NAME}
  Teams: {list}
  Files written: {list of files created or updated}
  {If governance change: "Auto-snapshot: state/snapshots/<filename>.md"}

Next steps:
  - /triage "<task>" — classify a task before executing
  - /teamify "<task>" — emit a team prompt (reuses the roster above; routes via scope globs + tags)
  - /team-genesis — add another specialized team, create a manual snapshot, or approve a decision
  - Agents: write decisions to .claude/teamgenesis/decisions/ as you make non-trivial choices
```

For migration, add rollback instructions (per `migration-v1-to-v2.md`). For governance changes, print the snapshot filename.

---

## Error handling

All of these route through `AskUserQuestion` where a user decision is needed.

- **Missing required inputs:** `AskUserQuestion` with the specific missing fields batched into one call.
- **Ambiguous roles:** `AskUserQuestion` with options drawn from `project-type-profiles.md`.
- **Conflicting team scope globs:** `AskUserQuestion` asking user to resolve (add excludes, mark shared, or cancel).
- **No Source of Truth file:** `AskUserQuestion` with two options — "Create template here" vs "Enter different path".
- **Existing v2 governance:** `AskUserQuestion` per Step 1A.
- **Existing v1 governance:** `AskUserQuestion` per Step 1B.
- **CLAUDE.md would exceed 80 lines:** apply budget management rules in Step 3; if still over, `AskUserQuestion` asking user which team to archive.
- **Team file fails validation:** abort write, print specific violation referring to `file-format-spec.md` line(s).
- **Partial write failure during migration:** per `migration-v1-to-v2.md` failure handling — do not auto-rollback; print recovery instructions.

---

## Examples

### Minimal input (fresh install)
> "Create an agent team for my Node.js CLI tool deploy-cli"

→ `AskUserQuestion` batches the 4 required fields (name, goal, stack, spec file). Generates Core Team with Architect "Lev", Implementer "Imo", Critic "Kai", CLI/DX Specialist "Dex". Writes 5 files, CLAUDE.md ~55 lines.

### Full input (fresh install)
> "Team for TaskFlow, Node 20/TS/Express/PostgreSQL, goal: task management with auth, spec: PROJECT_BRIEF.md"

→ Skips `AskUserQuestion` since all required fields are in the trigger. Generates immediately. Core Team with Architect "Lev", Implementer "Imo", Critic "Kai", Backend Specialist "Beck".

### Add specialized team
> "Add a frontend team to the dashboard project"

→ Detects existing v2 governance. `AskUserQuestion` four options — user picks "Add specialized team". Second `AskUserQuestion` batches purpose + scope globs + specialist roles. Generates Frontend Squad file, updates `_index.md`, updates Active Teams table in CLAUDE.md.

### Migration
> User runs `/team-genesis` on a project with `<!-- TeamGenesis v1.0.0 -->` in CLAUDE.md.

→ Detects v1 marker. Loads `migration-v1-to-v2.md`. `AskUserQuestion` two options — user picks "Migrate with v1 backup". Writes nested files, validates, rewrites CLAUDE.md, appends v1 backup at bottom. Prints summary + rollback instructions.

### Large project overflow
> "Team for a microservices platform with 8 services, shared auth, event bus"

→ Plan calls for 3+ specialized teams. CLAUDE.md Active Teams table caps at 3 rows; overflow line points at `_index.md`. Team Rosters section dropped if needed for budget. Detail lives in `.claude/teamgenesis/teams/*.md` — `/teamify` reads them on demand.

### Manual snapshot (v2.1)
> "Snapshot the current state before I start the auth refactor."

→ Detects v2 governance. `AskUserQuestion` four options — user picks "Create snapshot". Second `AskUserQuestion` asks for the label ("before-auth-refactor"). Writes only `.claude/teamgenesis/state/snapshots/<timestamp>-before-auth-refactor.md` with `trigger: manual` and verbatim copy of current `agent-state.md` body.

### Critic approves a decision (v2.1)
> Architect "Lev" drafted `.claude/teamgenesis/decisions/2026-04-22-auth-provider.md` with `status: proposed`. Critic "Kai" runs `/team-genesis` to approve.

→ Detects v2 governance. `AskUserQuestion` four options plus an implicit "Review pending decision" entry when `_index.md` shows `proposed` entries. Kai reviews the file, `/team-genesis` updates the frontmatter to `status: accepted`, `reviewed_by: critic`, `reviewed_at: {now}`. Regenerates `decisions/_index.md`. No snapshot (decisions are their own historical record).

---

## Reference Floor

Minimum quality bar for a **contract entry** in a team file:

```yaml
contracts:
  - from: architect
    to: implementer
    input: "Prisma schema in prisma/schema.prisma + TS types in src/types/*.ts"
    output: "Approved plan doc in docs/plans/<feature>.md (steps, files, schemas, edge cases, tests, rollback)"
```

Minimum quality bar for a **governance invariant** in CLAUDE.md:

```markdown
3. Stay in your team's scope globs. Cross-boundary writes require RFC.
```

(In v2, the `_(Without this, ...)_` rationales migrate to each team file's body — they don't fit the compact CLAUDE.md index and agents read team files when they need the deeper context.)

Every element in generated output should meet or exceed this specificity. If the output reads as "data exchange" or "improve error handling" or "ensure quality," it fails the floor — regenerate.

---

## What's deferred to v2.3+

- **Extended `snapshot_of:` beyond agent-state.** v2.2 snapshots capture only `agent-state.md`. v2.3+ may include team files and decisions for point-in-time full governance captures.
- **Auto-pruning of snapshots.** v2.2 has retention guidance but no enforcement. v2.3+ may add a `retention_policy:` frontmatter field that `/team-genesis` honors.
- **Per-project hook-prompt overrides.** v2.2 ships canonical hook prompts only — no user customization. v2.3+ may add `teamgenesis.custom_prompts:` for projects that need domain-specific reminder text.
- **Cross-project governance sharing.** v2.2 is per-project. v2.3+ may add a way to import team files from a sibling project or a published template repo.
- **Hook event extensions.** v2.2 uses Stop + PostToolUse. v2.3+ may add UserPromptSubmit (catch stale state at turn start, not just turn end) and SessionEnd (write a session summary).

If you find yourself wanting any of these during a v2.2 run, stop and note it for v2.3 — do not improvise.
