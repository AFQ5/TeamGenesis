# v1 → v2 Migration Reference

Detailed procedure `/team-genesis` follows when it detects a v1 project. The main `SKILL.md` loads this file lazily in Step 1 only if the v1 marker is present. This file is the single authoritative source for migration logic — do not re-specify it in SKILL.md.

---

## Detection

A project is v1 if **any** of these is true:

1. `CLAUDE.md` contains `<!-- TeamGenesis v1.0.0` (the canonical v1 marker).
2. `CLAUDE.md` contains a `## Team Governance` section but has no v1 or v2 marker (corrupted / hand-edited v1).

A project is v2 if `CLAUDE.md` contains `<!-- TeamGenesis v2.0.0`.

A project is **fresh** (no prior install) if `CLAUDE.md` has no `## Team Governance` section at all.

Check order:
1. Look for v2 marker first. If found, skip migration entirely — fall through to v2 continue/update/new flow.
2. Look for v1 marker. If found, enter migration mode.
3. Look for bare `## Team Governance` heading without a marker. Enter migration mode with a warning note ("No marker found — treating as v1 with best-effort parse").
4. Otherwise, fresh install flow.

---

## Migration gate (AskUserQuestion)

Before writing anything, print the migration plan and request confirmation via `AskUserQuestion`:

```
question: "Migrate this project from TeamGenesis v1 to v2?"
header: "Migrate"
multiSelect: false
options:
  - label: "Migrate with v1 backup (Recommended)"
    description: "Creates .claude/teamgenesis/ nested files; replaces CLAUDE.md block with v2 format; appends original v1 block as HTML-commented backup at bottom of CLAUDE.md."
    preview: "<ASCII showing before/after CLAUDE.md and new nested files>"
  - label: "Stay on v1"
    description: "No changes. /team-genesis will operate in v1 mode. You can migrate later by re-running."
```

If the user picks "Stay on v1," exit without writes. If they pick "Migrate," proceed to the write sequence.

### Preview content for the migration option

The `preview` should show, in monospace:

```
Before:
  CLAUDE.md (contains v1 Team Governance block, ~60 lines)

After:
  CLAUDE.md (contains v2 Team Governance block, ~55 lines, + v1 backup appended)
  .claude/teamgenesis/
    config.md
    teams/
      _index.md
      core-team.md
    state/
      agent-state.md
```

---

## Parse phase (read-only, before any writes)

Extract from the v1 `## Team Governance` block:

1. **Team Roster table** → member names and roles.
2. **Handoff Contracts table** → `from`, `to`, `input`, `output` rows.
3. **Governance Rules list** → rule text + inline `_(Without this, …)_` rationale. Map rule text to v2 governance invariants; drop rationale (it lives in team file body in v2).
4. **Agent State table** → current task, last output, status per agent. Preserve the data exactly.
5. **Source of Truth** file reference from the rules section.
6. **Security invariants** from Rule 4 of v1 (`Security: {invariants}`).

If any required data is missing (e.g., the block has a Team Roster but no Agent State), substitute defaults and add a note in `change_history` of the new team file: `v1->v2 migration: agent state not found in v1 block, initialized to idle.`

---

## Write sequence (atomic-ish, nested files before CLAUDE.md)

**Invariant:** do not touch `CLAUDE.md` until all nested files are successfully written. If any nested write fails, abort before CLAUDE.md edits. The v1 block in CLAUDE.md is the safety net — leave it intact.

### Step 1: Create `.claude/teamgenesis/config.md`

Use the schema from `file-format-spec.md §2`. Populate:

```yaml
---
schema: teamgenesis.config/v2
plugin_version: "2.0.0"
project: {parsed project name from v1 block or CLAUDE.md}
created: {today ISO8601 date}
migrated_from: "v1.0.0"
migrated_at: {now ISO8601 timestamp}
---
```

### Step 2: Create `.claude/teamgenesis/teams/core-team.md`

Use the schema from `file-format-spec.md §4`. Populate:

- `id: core-team`
- `name: "Core Team"`
- `created: {today}`
- `updated: {today}`
- `version: 1`
- `status: active`
- `scope_globs: ["**"]` (default — v1 had one team covering everything)
- `scope_excludes: []`
- `source_of_truth:` from parsed v1 data
- `members:` constructed from v1 Team Roster. Map each v1 agent to a v2 member:
  - `id` = lowercase role (e.g., "Architect" → `architect`)
  - `name` = if the v1 row had a name in quotes, use it; otherwise generate from a fixed list: Architect → "Lev", Implementer → "Imo", Critic → "Kai", or pick a new distinct name for specialists.
  - `role` = v1 role capitalized
  - `owns` = infer from v1 role defaults (Architect → `["prisma/**", "src/types/**"]`, Implementer → `["src/**"]`, Critic → `[]`, specialist → ask user via AskUserQuestion if unclear).
  - `shared_with: []`
- `contracts:` from parsed v1 Handoff Contracts, with `from` / `to` remapped to member IDs.
- `tags: [core, migrated-from-v1]`

Body:

```markdown
# Core Team

## Purpose
{Extract from v1 CLAUDE.md if any purpose line exists, else generate from project name + goal: "Default development team for {PROJECT_NAME}, migrated from TeamGenesis v1."}

## Member detail

### {Role} "{Name}"
- **Responsibilities:** [inferred from v1 role profile or left as TODO]
- **Must NOT:** [from v1 if specified, else defaults from references/project-type-profiles.md]
- **DoD:** [from v1 if specified, else role defaults]
- **Stop conditions:** [from v1 if specified, else role defaults]

[repeat for every member]

## Change history
- v1 ({today}): migrated from TeamGenesis v1.0.0 — roster, contracts, and state preserved; member detail filled from role-profile defaults where v1 did not specify.
```

**Note on member detail:** v1 compressed agent boundaries to fit the 80-line budget. v2 team files have room for full detail. For fields v1 didn't specify, use `references/project-type-profiles.md` defaults for the core roles. For specialists, either read the v1 role profile if one was embedded or emit a TODO line with a comment explaining what to fill in (user can edit later).

### Step 3: Create `.claude/teamgenesis/teams/_index.md`

Per `file-format-spec.md §3`. At migration time, one row for Core Team.

### Step 4: Create `.claude/teamgenesis/state/agent-state.md`

Per `file-format-spec.md §5`. Populate the Core Team table from parsed v1 Agent State data. If v1 had empty state (all agents idle), write a table with all rows as idle and `updated: {today}`.

### Step 5: Verify all four files exist and parse

Read each file back and validate frontmatter against the schema. If any validation fails, abort and print recovery instructions (see below).

### Step 6: Rewrite CLAUDE.md

Only now, after nested files are validated, touch CLAUDE.md:

1. Read current CLAUDE.md.
2. Extract the v1 `## Team Governance` block (from `## Team Governance` heading through the closing of the governance section — up to the next top-level heading or EOF).
3. Build the v2 block per `file-format-spec.md §1`.
4. Replace the v1 block with the v2 block.
5. Append the preserved v1 block at the bottom, wrapped in HTML comments:

```markdown
<!-- v1-backup: original TeamGenesis v1.0.0 block preserved below, do not edit -->
<!--
{ORIGINAL_V1_BLOCK}
-->
```

6. Write the new CLAUDE.md.

### Step 7: Confirmation summary

Print to the user:

```
✓ Migrated to TeamGenesis v2.0.0.
  Created: .claude/teamgenesis/config.md
  Created: .claude/teamgenesis/teams/_index.md
  Created: .claude/teamgenesis/teams/core-team.md
  Created: .claude/teamgenesis/state/agent-state.md
  Updated: CLAUDE.md (v2 block added; v1 block preserved as backup at bottom)

Next steps:
  - Run /teamify "<task>" to emit per-task team prompts using the new roster.
  - Add a specialized team: run /team-genesis again.
  - Roll back: delete .claude/teamgenesis/, then uncomment the <!-- v1-backup: ... --> block in CLAUDE.md.
```

---

## Partial-failure handling

### Failure in steps 1–4 (nested file write)

Abort immediately. Do not touch CLAUDE.md. Print:

```
✗ Migration failed at step {N}: {error}.
  Files created so far: {list}.
  CLAUDE.md is untouched and still reflects v1.
  To retry: re-run /team-genesis. Cleanup of partial files is safe to skip — retry will overwrite them.
  To abort: delete .claude/teamgenesis/ directory if you prefer a clean state.
```

### Failure in step 5 (validation)

Nested files exist but don't validate. Print:

```
✗ Migration wrote files but validation failed: {specific error in {file}}.
  CLAUDE.md is untouched.
  The nested files may be corrupt or incomplete.
  To investigate: inspect the file listed above. Field requirements are in
  skills/team-genesis/references/file-format-spec.md.
  To retry cleanly: delete .claude/teamgenesis/ and re-run /team-genesis.
```

### Failure in step 6 (CLAUDE.md rewrite)

Nested files are valid but CLAUDE.md write failed. This is the most dangerous state: the user has v1 governance in CLAUDE.md AND orphan v2 files. Print:

```
⚠ Migration partially complete:
  Nested v2 files created and validated: .claude/teamgenesis/**
  CLAUDE.md rewrite FAILED: {error}.

  Current state: CLAUDE.md still has v1 block, but v2 nested files exist.
  /teamify will prefer v2 detection (if marker is added later) but currently runs in v1 mode.

  To complete manually: replace the v1 block in CLAUDE.md with the v2 block template
  from skills/team-genesis/references/file-format-spec.md §1, then append the original
  v1 block as HTML-commented backup.

  To roll back: delete .claude/teamgenesis/ directory. Your v1 state is unchanged.
```

**Do not auto-rollback** — the v2 files may have taken minutes for the user to review. Preserving them and giving recovery instructions is safer than deleting work.

---

## Idempotence (re-run safety)

If `/team-genesis` runs on a project that already has a v2 marker, it must not re-migrate. Check order in `/team-genesis` Step 1:

1. v2 marker present → fall through to v2 continue/update/new flow.
2. v1 marker present (and no v2 marker) → migration mode.
3. Bare `## Team Governance` heading without marker → migration mode with warning.
4. No governance block → fresh install flow.

Migration writes the v2 marker as the **very last thing** (step 6, as part of the CLAUDE.md rewrite). So if step 6 fails, the next `/team-genesis` run still sees v1 and retries from step 1 — no double-migration risk.

---

## Rollback procedure (user-initiated)

If a user decides they want to revert to v1 after a successful migration:

1. Delete `.claude/teamgenesis/` directory.
2. Open `CLAUDE.md`, locate the `<!-- v1-backup: ... -->` block at the bottom.
3. Uncomment the inner block (remove the outer `<!--` and `-->` wrappers).
4. Delete the v2 block above it.
5. Optional: remove the `<!-- v1-backup: original ... -->` header comment.

v1 `/teamify` and `/team-genesis` continue to work against the restored v1 CLAUDE.md.

---

## Migration is **not** cross-version batching

One v1 → v2 migration per project, run once. `/team-genesis` doesn't support v2 → v1 downgrade (the rollback procedure above is user-driven, not automated). v2.1 will ship with its own v2.0 → v2.1 migration when needed.
