# Hooks Spec — TeamGenesis v2.2+

How the state-update enforcement hooks work: architecture, installation, behavior modes, failure handling, removal. Main `SKILL.md` loads this lazily when installing or updating hooks. Schema is in `file-format-spec.md §11`.

---

## Why hooks exist

The v2.0 governance rule "update your row in `agent-state.md` after every completed task" is the single most important rule for keeping live state useful. It's also the single most commonly forgotten rule. Agents finish work, move to the next task, and the state table drifts into fiction.

v2.0 and v2.1 could only ask nicely in the generated prompt. v2.2 uses Claude Code hooks to actually catch the lapse — the hook fires at end-of-turn (and configurably after every N edits), reads the state file, and prints a reminder into the agent's context if the file wasn't updated.

This is enforcement by nudge, not by force. The default mode (`warn`) never blocks work; it just makes forgetting expensive. Projects that want stricter behavior can flip to `block` and the same hooks refuse new Write/Edit calls until state catches up.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Consumer project                                           │
│                                                             │
│  .claude/                                                   │
│  ├── settings.json         ← hook entries registered here   │
│  │   OR                                                     │
│  ├── settings.local.json   ← (personal, gitignored)         │
│  │                                                          │
│  └── teamgenesis/                                           │
│      └── state/                                             │
│          └── agent-state.md   ← what hooks check            │
│                                                             │
└─────────────────────────────────────────────────────────────┘

         ▲                            ▲
         │                            │
    fires at end                 fires after every
    of each turn                Write / Edit tool call
    (Stop hook)                 (PostToolUse hook)
         │                            │
         └────────────┬───────────────┘
                      │
           reads agent-state.md + settings
                      │
                      ▼
         emits reminder or blocks next tool call
```

### Why prompt-based, not shell-script-based

TeamGenesis is a markdown-only plugin with no shell scripts, no binaries, no cross-platform shims. Shipping shell scripts for hooks would require:

- Per-platform variants (Windows `.bat`, Unix `.sh`).
- A way to reference them from settings.json that survives plugin upgrades (absolute paths break; relative paths depend on working directory).
- Regex/awk logic to parse the state file — fragile compared to Claude-reads-markdown.

Prompt-based hooks (where the hook is itself a Claude prompt) sidestep all of this. The hook's "logic" is the Claude instance evaluating the prompt with full markdown understanding. Zero scripts shipped. Cross-platform by construction.

### Why both Stop and PostToolUse

| Hook | When it fires | What it catches | Noise risk |
|---|---|---|---|
| **Stop** | End of each agent turn | The "completed a task, forgot to update" case | Low — once per turn |
| **PostToolUse** | After every Write or Edit | The "mid-turn sprawl, many edits without a state check" case | Medium — mitigated by threshold config |

Stop alone covers most lapses. PostToolUse catches the edge case where a single turn does N tasks' worth of work without updating state — the Stop reminder arrives, but by then the state table is multiply stale.

Users who find PostToolUse too noisy can set `teamgenesis.posttool_threshold: 0` to disable it entirely without removing it from settings. Reverting to Stop-only is one config line.

---

## Installation

### Via `/team-genesis install-hooks` (v2.2+)

When the user runs `/team-genesis` on a v2.2 project (fresh install or existing), the skill offers hook installation via `AskUserQuestion`:

```
question: "Install state-update hooks into your Claude Code settings?"
header: "Hooks"
options:
  - "Write to .claude/settings.json (committed, shared with team) — Recommended for team projects"
  - "Write to .claude/settings.local.json (gitignored, personal)"
  - "Skip — show me the config so I can copy manually"
```

The preview on each "write" option shows the full diff: current settings content (if any) vs proposed content after write. No surprises.

### What gets written

Two hook entries plus a `teamgenesis:` config block. See `file-format-spec.md §11` for canonical JSON. The writes are merged with existing hook entries — `/team-genesis` does not overwrite unrelated hook configurations.

### Idempotence

Re-running hook installation is safe:

- If TeamGenesis hook entries already exist, the skill detects them (by their prompt content or a marker comment) and offers to update or skip.
- Config values (`hook_mode`, thresholds) are never overwritten on re-run unless the user explicitly chose "replace" in the AskUserQuestion preview.

### Marker for detection

Each TeamGenesis hook entry carries an inline marker comment in the `prompt:` value:

```
{{TEAMGENESIS_HOOK_MARKER}} v2.2.0 | stop
<actual prompt text follows>
```

Future `/team-genesis` runs grep for this marker to avoid duplicate installations and to drive `uninstall-hooks`.

---

## Behavior modes

Set via `teamgenesis.hook_mode` in settings. Default is `warn`.

### `warn` (default)

- Stop: if turn modified team-scoped files without updating agent-state.md, emit reminder into agent context for next turn.
- PostToolUse: if edits-since-last-state-update exceeds threshold, emit reminder.
- Never blocks tool calls.
- Failure mode: agent ignores reminders, state keeps drifting. Mitigation: user escalates to `block` mode.

### `block`

- Stop: same detection, but on stale state the hook sets a state-flag that prevents the next user-initiated turn from running tool calls until agent-state.md is updated. Agent sees "⛔ Blocked: update agent-state.md first" and must handle it before proceeding.
- PostToolUse: if threshold exceeded, the hook refuses the attempted Write/Edit tool call with the same message.
- Failure mode: agent cannot update agent-state.md because the block is too aggressive. Mitigation: `block` mode always allows edits to `.claude/teamgenesis/state/agent-state.md` itself — the "unblock" path is never blocked.

### How to flip modes

User edits their settings file:

```json
{
  "teamgenesis": {
    "hook_mode": "block"
  }
}
```

No `/team-genesis` re-run needed — the hook prompts read this config at fire time, so the change takes effect on the next hook firing.

---

## PostToolUse threshold tuning

`teamgenesis.posttool_threshold` controls when PostToolUse fires. Default `3`.

| Value | Effect |
|---|---|
| `0` | PostToolUse never fires. Stop-only enforcement. |
| `1` | Fires after every Write/Edit that wasn't to agent-state.md. Maximum coverage, maximum noise. Not recommended. |
| `3` (default) | Fires after 3 consecutive edits without state update. Catches real sprawl without spamming routine work. |
| `5`+ | Low noise; may miss the "five-file quick fix without state update" case. |

For agent-heavy workflows (teams that make many small edits per task), raising to `5` often improves the signal/noise. For decision-heavy workflows (teams that reason a lot before writing), `3` is usually correct.

---

## Stale threshold (Stop hook only)

`teamgenesis.stale_threshold_minutes` controls how old an agent's `updated:` timestamp must be before the Stop hook considers it stale. Default `30`.

The Stop hook triggers a reminder when both:

1. The current turn modified files matching a team's scope globs.
2. The agent row that would "own" those files (via scope overlap) has `updated:` older than the threshold.

Setting `stale_threshold_minutes: 0` disables the age-based check — the hook fires on any team-scope modification without a corresponding state update this turn, regardless of when state was last touched.

Setting it higher (e.g., `120`) is appropriate for projects with long-running background work where agents genuinely stay idle for long stretches.

---

## Hook failure modes to watch for

1. **Hook prompt fails to parse settings.** The hook prompts read `.claude/settings.json` or `.local.json`. If the file is malformed JSON, the hook silently exits clean (no reminder). Mitigation: `/team-genesis` validates settings JSON before writing.

2. **State file missing.** If `.claude/teamgenesis/state/agent-state.md` doesn't exist (user deleted it, or v2.1+ wasn't set up), the hook exits clean. It does not recreate the file — that's `/team-genesis`'s job.

3. **Ambiguous agent ownership.** A turn modifies files matching multiple teams' scope globs. Which team's row should have been updated? The hook emits a generic reminder ("state file not updated this turn") rather than naming an agent, because over-specific reminders that misidentify the owner are worse than generic ones.

4. **Scope-glob false positives.** A turn modifies `README.md` (not in any team's scope globs) and touches no team-scoped file. Stop hook exits silently — no reminder needed for non-team-scope work.

5. **Block mode deadlock.** Agent in block mode tries to update agent-state.md. The hook sees the edit attempt, checks the threshold, and... the exception `block` mode always allows edits to `.claude/teamgenesis/state/agent-state.md` specifically. This exception is non-negotiable — without it, the user can't unblock themselves.

6. **Hook firing during plugin installation.** `/team-genesis install-hooks` writes the settings.json, then the next hook invocation uses the new settings. If the user switches to block mode and then the next action is a long planning phase without edits, nothing blocks. If the next action is an edit to agent-state.md, the exception allows it. No deadlock.

---

## Uninstallation

### Via `/team-genesis uninstall-hooks` (v2.2+)

The skill greps settings files for the TeamGenesis marker (`{{TEAMGENESIS_HOOK_MARKER}}`) and removes:

- TeamGenesis hook entries under `hooks.Stop`.
- TeamGenesis hook entries under `hooks.PostToolUse`.
- The `teamgenesis:` top-level config block.

Other hook entries (from other plugins, user customizations) are preserved exactly.

### Manual removal

Users can remove hooks by hand. Grep for `{{TEAMGENESIS_HOOK_MARKER}}` in `.claude/settings.json` and `.claude/settings.local.json`, remove the entries containing it, and delete the `teamgenesis:` top-level config key.

### Reinstallation after uninstall

Safe — `/team-genesis install-hooks` behaves exactly like first-time install when no markers are present.

---

## Interaction with v2.0 / v2.1 projects

Hooks only work on v2.2+ projects because the hook prompts reference `.claude/teamgenesis/state/agent-state.md` (introduced in v2.0) and the `teamgenesis:` config key (introduced in v2.2). Running `/team-genesis install-hooks` on a v1 project is blocked — the skill prints instructions to migrate to v2.x first.

On v2.0 or v2.1 projects, `/team-genesis` offers to upgrade to v2.2 (adding the hook config option without disturbing existing governance). The upgrade is additive — no schema changes to existing team files, no snapshot disruption.

---

## Example: agent turn that would trigger Stop hook

```
Turn start: agent is Implementer "Imo", current task "add password reset"
Tool calls this turn:
  - Read .claude/teamgenesis/teams/core-team.md
  - Write src/auth/reset.ts (matches core-team scope_globs: src/**)
  - Write src/auth/reset.test.ts (also matches)
  - Bash npm test
Turn ends.

Stop hook fires:
  - Reads agent-state.md
  - Parses: Imo's row last updated at 2026-04-22T10:00, 45 minutes ago (stale_threshold: 30)
  - Checks: did this turn modify agent-state.md? No.
  - Checks: did this turn modify files matching a team's scope_globs? Yes (src/auth/*).
  - Mode: warn (default).
  - Emits: "⚠ State reminder: this turn modified src/auth/** but .claude/teamgenesis/state/agent-state.md was not updated. Update your row in the Core Team table."

Next turn:
  - User: "continue with reset flow"
  - Agent sees the reminder in context.
  - Agent (Imo) updates their row: Current task "password reset tests green", Last output "src/auth/reset.test.ts", Status "awaiting-critic", Updated {now}.
  - Agent proceeds with follow-up work.

Stop hook fires again:
  - Reads agent-state.md.
  - Checks: was agent-state.md modified this turn? Yes.
  - Exits silently.
```

---

## Example: block mode in action

```
Settings: teamgenesis.hook_mode = "block"

Turn 1: agent makes 4 edits to src/auth/*, no state update.
Turn ends.
Stop hook fires, sees block mode + stale state, sets block flag.

Turn 2 starts: user says "now add session expiry."
Agent attempts: Write src/auth/session.ts.
PostToolUse hook fires BEFORE the write:
  - Sees posttool_threshold exceeded.
  - Mode: block.
  - Refuses the tool call: "⛔ Blocked: 4 edits since last agent-state.md update. Update state first."
Agent sees the refusal, pivots to Write .claude/teamgenesis/state/agent-state.md (always allowed in block mode).
After state is updated, Stop hook clears the block flag.
Turn 3: agent proceeds with the original work normally.
```

The block is self-healing — the agent can always write the state file, and once state is fresh, edits resume.
