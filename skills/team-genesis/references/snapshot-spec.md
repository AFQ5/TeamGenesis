# Snapshot Spec — TeamGenesis v2.1+

How `.claude/teamgenesis/state/snapshots/` works: auto-triggers, manual creation, filename conventions, retention. Main `SKILL.md` loads this lazily when writing snapshots. Schema is in `file-format-spec.md §9`.

---

## Why snapshots exist

`.claude/teamgenesis/state/agent-state.md` is a single live file — agents overwrite it after every completed task. That's fine for "what's happening now" but terrible for "what was happening when X was added" or "what did the project look like before the Drizzle migration started."

Snapshots are point-in-time copies preserved at milestones. They enable three use cases:

1. **Forensics.** A regression appears; the last snapshot before the bad change shows what state looked like before.
2. **Audit trail.** "Show me the team's work in progress when Frontend Squad was added" — snapshot tagged `team-added-frontend-squad` answers this directly.
3. **Rollback reference.** A user reverting a governance change wants to see what active work existed at the prior state — the snapshot provides that reference without having to re-derive it from git history.

Snapshots are not meant to be exhaustive — they're triggered at moments that matter.

---

## Auto-snapshot triggers (v2.1)

`/team-genesis` creates an auto-snapshot **before** any of these governance changes:

| Trigger event | Filename label | When written |
|---|---|---|
| Team added | `team-added-<team-id>` | Before `teams/<team-id>.md` is written |
| Team archived | `team-archived-<team-id>` | Before the team file is moved to `_archive/` |
| Team superseded (new version) | `team-superseded-<team-id>-v<new-version>` | Before the new team file replaces the old |
| v1 → v2 migration | `pre-v2-migration` | Before any v2 file is written |

The snapshot captures `agent-state.md` verbatim at the moment before the governance change. Rollback from a snapshot restores the *pre-change* state, so a team-added snapshot is the "what did state look like **before** we added this team" record.

### Why snapshot before, not after

A post-change snapshot shows "the new state," which you can always see by just reading the current `agent-state.md`. The value is in the pre-change view — that's ephemeral without the snapshot. Always capture before the mutation.

### What counts as a governance event

Only changes that require `/team-genesis` to run: add / archive / supersede teams; migrate versions. Not:

- Agents updating their own rows in `agent-state.md` (happens constantly; snapshotting every edit would flood the directory).
- Decision file writes (decisions are already their own historical record).
- `_index.md` regeneration (derivable artifact; not interesting to freeze).

v2.2+ may expand triggers (mid-task snapshots, scheduled snapshots) — v2.1 ships the minimal set.

---

## Manual snapshots

User-initiated via a `/team-genesis` subcommand:

```
/team-genesis snapshot "my-label"
```

`my-label` is sanitized: lowercase, hyphens replace whitespace, non-ASCII stripped, ≤ 40 chars. The snapshot is written with `trigger: manual` and `trigger_reason: "manual: <sanitized-label>"`.

Common labels users pick:

- `before-auth-migration`
- `pre-release-v1.2`
- `friday-checkpoint`
- `before-breaking-refactor`

If the sanitized label collides with an existing snapshot from the same minute, append `-v2` / `-v3` to disambiguate. Labels are not required to be unique across days.

## Agent-initiated snapshots (v2.2+)

Agents can write snapshot files directly without going through `/team-genesis`. Use case: an agent is about to do risky work (major refactor, bulk file move, aggressive dependency change) and wants an explicit rollback anchor.

### When agents should snapshot

Before any of these:

- A refactor that touches > 10 files in one turn.
- A deletion of any team-owned file.
- A dependency upgrade that could break build-time or runtime invariants.
- Moving files across team scope boundaries.
- Running a destructive migration (DB schema change, file format change).

Agents should **not** snapshot before routine work (single-file edits, test additions, documentation changes) — snapshots on every edit flood the directory and dilute their forensic value.

### Mechanism

The agent writes a snapshot file directly to `.claude/teamgenesis/state/snapshots/` following the exact schema in `file-format-spec.md §9` and using `templates/snapshot.tmpl` with `trigger: agent`. The filename follows the standard `YYYY-MM-DDTHHMM-<label>.md` convention.

### Label conventions for agent-initiated snapshots

Include the agent name and the reason in the label for traceability:

- `imo-before-auth-refactor` (agent name + reason)
- `lev-pre-schema-split` (Architect snapshotting before structural change)
- `beck-pre-api-version-bump` (Backend Specialist before breaking change)

The `trigger_reason` field elaborates:

```yaml
trigger_reason: "agent-initiated: Implementer 'Imo' — about to refactor src/auth/** split into src/auth/core/ and src/auth/session/"
```

### `trigger` field values

v2.2 extends the trigger enum:

| Value | Who creates | Context |
|---|---|---|
| `auto` | `/team-genesis` | Governance event (team added, archived, migration) |
| `manual` | `/team-genesis snapshot "<label>"` | User-initiated at their discretion |
| `agent` | Agent directly via snapshot template | Agent about to do risky work, needs rollback anchor |

### Guardrails

Agent-initiated snapshots should be rare — if an agent is writing snapshots in most turns, something's wrong (either the agent is over-cautious, or the workflow is missing upstream safety nets). The generated team prompt from `/teamify` does NOT instruct agents to snapshot by default — snapshotting is documented as available, not required, and agents are expected to use judgment.

If a project generates > 10 agent-initiated snapshots per day consistently, the user should investigate whether tasks are too large and need to be split (many-small-tasks have natural completion anchors; one-big-risky-task needs explicit snapshots because it can't be naturally checkpointed).

---

## Filename convention

```
YYYY-MM-DDTHHMM-<label>.md
```

Example: `2026-04-22T1430-team-added-frontend-squad.md`

- Date + time to minute precision (timezone-free, UTC assumed).
- Label is the event or user-chosen tag.
- File extension `.md` — snapshots are markdown with YAML frontmatter, same as other v2 files.

Sort order in directory listings: chronological (default FS sort works). Latest snapshots are lexicographically later, which is the readable order.

---

## Snapshot file structure

See `file-format-spec.md §9` for the full schema. Summary:

### Frontmatter

```yaml
---
schema: teamgenesis.snapshot/v2
captured: 2026-04-22T14:30:00Z
trigger: auto                         # or manual
trigger_reason: "team-added: frontend-squad"
project: TaskFlow
snapshot_of:
  - file: .claude/teamgenesis/state/agent-state.md
    updated_at: 2026-04-22T14:28:15Z
label: team-added-frontend-squad
---
```

### Body

Verbatim copy of `agent-state.md`'s body at capture time. The snapshot **is** the historical record; it should read identically to how the live file read at the moment of capture.

```markdown
# State snapshot — team-added-frontend-squad

Captured: 2026-04-22T14:30:00Z
Trigger: auto
Reason: team-added: frontend-squad

---

<!-- verbatim agent-state.md body at capture time -->

## Core Team
| Agent | Current task | Last output | Status | Updated |
|---|---|---|---|---|
| Lev | auth schema v2 | prisma/schema.prisma | awaiting-critic | 2026-04-22T14:28 |
...
```

Preserving the verbatim body means snapshots can be diffed against each other cleanly with any standard diff tool. If the snapshot body transforms the live data (e.g., adds a summary line), the diff becomes noisy.

---

## Retention

**v2.1 ships no automatic pruning.** Snapshots accumulate in the directory indefinitely. Users prune manually if needed.

### Why no auto-pruning

Any auto-prune heuristic will occasionally delete the exact snapshot a user wanted for forensics. The failure mode is worse than disk usage. Users who want to trim can run:

```bash
# Example prune commands the user can run themselves (not shipped by the plugin)
# Keep all manual snapshots; delete auto-snapshots older than 90 days.
find .claude/teamgenesis/state/snapshots -name "*.md" -mtime +90 | \
  xargs grep -l "trigger: auto" | \
  xargs rm
```

### Suggested retention policy (not enforced)

- **Manual snapshots:** keep indefinitely — user explicitly created them.
- **Auto-snapshots ≤ 90 days old:** keep — recent enough to matter for active forensics.
- **Auto-snapshots 91–365 days old:** user discretion — forensic value fades.
- **Auto-snapshots > 365 days old:** candidate for deletion unless tagged as important.

v2.2+ may add an optional `retention_policy:` field per-project that the plugin honors, but v2.1 is explicitly hands-off.

---

## Restoring from a snapshot

**`/team-genesis` does not ship an automated restore command.** Restore is user-driven:

1. Open the snapshot file.
2. Copy the body (everything after the `---` separator).
3. Replace the body of `.claude/teamgenesis/state/agent-state.md` with that content.
4. Update the frontmatter `updated:` field to now.

Deliberate choice — auto-restore is dangerous (could clobber in-progress work). v2.1 provides the file; the user or Critic decides whether to use it.

---

## What snapshots don't capture (v2.1)

Snapshots in v2.1 are agent-state-only. They do NOT capture:

- Team file contents (`teams/*.md`) — use `_archive/` for superseded team versions.
- Decision files (`decisions/*.md`) — decisions are themselves immutable history.
- `CLAUDE.md` content — this is committed to git; rely on git for its history.
- `config.md` — metadata that rarely changes; git history covers it.

v2.2+ may extend `snapshot_of:` to include teams and decisions at the same moment — the schema already accepts a list for this reason. v2.1 ships the minimal useful set.

---

## Integration with migration

During v1 → v2 migration, `migration-v1-to-v2.md` Step 0.5 (now implicit in v2.1) creates a `pre-v2-migration` snapshot **before** any v2 writes begin. This means:

- If migration fails mid-flight, the snapshot shows the last v1-era state — useful for manual recovery.
- After migration, the snapshot remains as the "how we got here" record.
- Rollback instructions can reference the snapshot directly.

The migration flow creates the snapshot directory and writes the snapshot as its very first action after parsing the v1 block (before any nested-file writes).

---

## Common failure modes to watch for

1. **Snapshot directory doesn't exist.** Before writing the first snapshot, `/team-genesis` creates `.claude/teamgenesis/state/snapshots/` if absent. Subsequent writes assume it exists.
2. **Name collision from rapid events.** If two governance events happen in the same minute (rare but possible during batch operations), the second snapshot appends `-v2` to the label. v2.1 uses minute precision for the filename; v2.2+ may go to second precision to eliminate this.
3. **Live state file is stale when snapshotted.** The snapshot's `snapshot_of.updated_at` field records the `updated:` timestamp from the source file at capture time. If an agent is mid-edit, the snapshot may capture a slightly-older state than the agent intends. This is acceptable — snapshots are "a moment," not "the most recent second."
4. **User prunes the snapshot that migration needs for rollback.** If a user prunes `pre-v2-migration` and later wants to roll back, they have the v1 backup block in CLAUDE.md (see `migration-v1-to-v2.md`) but no state-table record. Mitigation: migration's CLAUDE.md backup section includes a one-line agent-state summary for this case.

---

## Examples

### Auto-snapshot on team add

```yaml
---
schema: teamgenesis.snapshot/v2
captured: 2026-04-22T14:30:00Z
trigger: auto
trigger_reason: "team-added: frontend-squad"
project: TaskFlow
snapshot_of:
  - file: .claude/teamgenesis/state/agent-state.md
    updated_at: 2026-04-22T14:28:15Z
label: team-added-frontend-squad
---

# State snapshot — team-added-frontend-squad

Captured: 2026-04-22T14:30:00Z
Trigger: auto
Reason: team-added: frontend-squad

---

## Core Team
| Agent | Current task | Last output | Status | Updated |
|---|---|---|---|---|
| Lev | - | - | idle | 2026-04-22T09:00 |
| Imo | auth reset flow | src/auth/reset.ts | active | 2026-04-22T14:28 |
| Kai | - | - | idle | 2026-04-22T09:00 |
| Beck | API contract | docs/api/reset.md | awaiting-critic | 2026-04-22T14:15 |
```

### Manual snapshot before a risky refactor

```yaml
---
schema: teamgenesis.snapshot/v2
captured: 2026-04-22T10:15:00Z
trigger: manual
trigger_reason: "manual: before-auth-refactor"
project: TaskFlow
snapshot_of:
  - file: .claude/teamgenesis/state/agent-state.md
    updated_at: 2026-04-22T10:10:00Z
label: before-auth-refactor
---

# State snapshot — before-auth-refactor

Captured: 2026-04-22T10:15:00Z
Trigger: manual
Reason: manual: before-auth-refactor

---

[body with full agent-state table at capture time]
```
