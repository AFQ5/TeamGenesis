# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Meta-awareness (read this first)

TeamGenesis is a Claude Code **plugin** that *generates* agent-team governance inside **other** repositories (the "consumer projects"). Do not confuse:

- **This file** — tells Claude how to work *on* the TeamGenesis plugin itself.
- **The artifacts the skills emit** — written to a consumer project at runtime when a user runs `/team-genesis` (governance files) or `/teamify` (a one-off team prompt, no files). `/triage` writes nothing.

When editing any `SKILL.md` here, you are editing instructions that produce consumer-side artifacts; you are not editing this file.

## Repository shape

Markdown-only plugin. **No build, no lint, no test suite, no package manager, no CI.** Validation is manual: install the plugin locally and run each skill against a scratch project.

```
.claude-plugin/plugin.json              # Plugin manifest (name, version, keywords)
.claude-plugin/marketplace.json         # Marketplace listing
skills/team-genesis/
  SKILL.md                              # Multi-team governance + migration + decisions + snapshots + hooks (v2.2)
  references/
    project-type-profiles.md            # Core roles + domain calibration examples
    file-format-spec.md                 # Canonical YAML/JSON schemas for all v2.x artifacts including hooks
    migration-v1-to-v2.md               # Detailed migration procedure + partial-failure handling
    decision-log-spec.md                # Decision workflow + domain approvers (v2.2) + supersession
    snapshot-spec.md                    # Snapshot triggers (auto/manual/agent v2.2) + retention
    hooks-spec.md                       # (v2.2) Hook architecture, modes, install/uninstall, failure modes
  templates/                            # Shipped template assets with {{PLACEHOLDER}} syntax
    claude-md.tmpl
    config.tmpl
    team.tmpl
    teams-index.tmpl
    state.tmpl
    snapshot.tmpl
    decision.tmpl
    decisions-index.tmpl
    settings-hooks.json.tmpl            # (v2.2) Prompt-based Stop + PostToolUse hook config
skills/teamify/
  SKILL.md                              # Task-to-team prompt transformer; domain-reviewer aware (v2.2)
skills/triage/
  SKILL.md                              # Task shape classifier; surfaces decisions + domain reviewers (v2.2)
  references/
    triage-signals.md                   # Classification rules + worked examples per shape
examples/                               # Gitignored scratch/reference skills, not shipped
```

`examples/` is in `.gitignore` — local reference material only, not part of the released plugin.

## Local development

Install the plugin from this checkout and run it end-to-end:

```bash
claude --plugin-dir ./TeamGenesis
```

Open a Claude Code session on a **separate test project** (not this repo) and invoke one of:

- `/team-genesis` — generates the governance layout (CLAUDE.md + `.claude/teamgenesis/`).
- `/teamify "<task>"` — emits a team prompt.
- `/triage "<task>"` — classifies a task.

That separate session is where you verify generated artifacts, not this repo.

For marketplace-style install testing:

```bash
/plugin marketplace add AFQ5/TeamGenesis
/plugin install team-genesis
```

## Architecture of the plugin (v2)

### Three composable skills, two shared artifacts

Three skills compose through a shared artifact layout in the consumer project:

- **`skills/team-genesis/`** — project-scope, persistent setup. Writes a hydrated index into `CLAUDE.md` (auto-loaded every session, ≤ 80 lines) plus detailed team specs under `.claude/teamgenesis/teams/*.md` (loaded on-demand by other skills). Handles multi-team creation, v1 → v2 migration, team updates and archival.
- **`skills/teamify/`** — per-task, ephemeral. Reads `.claude/teamgenesis/teams/_index.md`, routes the raw task to the right team via scope globs, opens that team's file, emits one 9-section team prompt. Falls back to v1 inline parsing or fresh generation if no v2 layout exists. Writes nothing.
- **`skills/triage/`** — per-task, classifier. Reads `CLAUDE.md` + `_index.md` to know teams and their scope globs. Classifies a raw task as SOLO / SUBAGENT / TEAM and returns a recommendation. Never executes, never dispatches.

### The integration contracts

Three artifacts bind the skills together:

1. **HTML marker in CLAUDE.md:** `<!-- TeamGenesis v2.2.0 | {DATE} | {PROJECT_NAME} -->` (current). All three skills detect v2.2 / v2.1 / v2.0 / v1 / fresh. Format changes require coordinated updates in all three skills' detection logic AND a migration path.
2. **File format spec:** `skills/team-genesis/references/file-format-spec.md` defines every YAML schema — `teamgenesis.team/v2` (with v2.2 `reviewers:` field), `teamgenesis.state/v2`, `teamgenesis.teams-index/v2`, `teamgenesis.config/v2`, `teamgenesis.decision/v2` (v2.1+, `reviewed_by` list in v2.2), `teamgenesis.decisions-index/v2` (v2.1+), `teamgenesis.snapshot/v2` (v2.1+, `agent` trigger in v2.2) — and the v2.2 hooks + `teamgenesis:` config schema. Authoritative source; do not redefine schemas elsewhere.
3. **Templates:** `skills/team-genesis/templates/*.tmpl` with `{{PLACEHOLDER_NAME}}` syntax. `/team-genesis` reads templates and fills placeholders rather than composing files inline. Includes v2.2's `settings-hooks.json.tmpl` for hook installation. Schema change → template + spec updated together in the same edit.
4. **Hook marker (v2.2):** `{{TEAMGENESIS_HOOK_MARKER}}` embedded in every written hook's prompt text lets `/team-genesis uninstall-hooks` and upgrade detection work reliably without fragile config comparisons.

The shared vocabulary — Team Roster, Handoff Contracts, Agent State, `SendMessage`, scope globs, `shared_with`, decision status (proposed/accepted/rejected/superseded), snapshot triggers (auto/manual/agent), hook modes (warn/block), `reviewers:` map — is deliberate. A user who learns one skill understands the others.

### Consumer-side file layout (what the skills write)

```
<consumer-project>/
├── CLAUDE.md                                   # 45–70 lines, auto-loaded, hydrated index
├── CLAUDE.local.md                             # gitignored (Claude Code default), private
└── .claude/
    ├── settings.json                           # (v2.2) hook entries + teamgenesis config — if user chose committed
    ├── settings.local.json                     # (v2.2) hook entries + teamgenesis config — if user chose local
    └── teamgenesis/
        ├── config.md                           # plugin metadata + migration forensics
        ├── teams/
        │   ├── _index.md                       # O(1) team enumeration
        │   ├── core-team.md                    # default team; may include reviewers: map (v2.2)
        │   ├── [specialized-team].md           # optional (Frontend Squad, etc.)
        │   └── _archive/
        │       └── YYYY-MM-DD-<id>.md          # superseded versions
        ├── decisions/                          # (v2.1) decision log
        │   ├── _index.md                       # sorted: proposed first, then accepted by date
        │   └── YYYY-MM-DD-<slug>.md            # reviewed_by is now a list (v2.2)
        └── state/
            ├── agent-state.md                  # live state, sectioned by team
            └── snapshots/                      # (v2.1+) point-in-time captures
                └── YYYY-MM-DDTHHMM-<label>.md  # auto | manual | agent (v2.2)
```

**Only `CLAUDE.md` and `CLAUDE.local.md` auto-load.** `.claude/teamgenesis/` is dead weight until a skill reads it. That's why CLAUDE.md is a "hydrated index" (minimum viable roster + rules summary + pointers), not a pure index — agents on turn 1 must have enough to work without opening nested files.

### Progressive disclosure across skills

- `team-genesis/SKILL.md` loads `project-type-profiles.md` at Step 2 (role selection), `file-format-spec.md` at Step 3 (writes), `migration-v1-to-v2.md` at Step 1B (only if v1 marker), `decision-log-spec.md` when writing decisions (v2.1+) or approving decisions with domain reviewers (v2.2), `snapshot-spec.md` when writing snapshots (v2.1+), `hooks-spec.md` when installing/uninstalling hooks (v2.2). Templates in `templates/*.tmpl` loaded at write time per file being generated.
- `teamify/SKILL.md` reads `_index.md` once per run; opens only the winning team's file; in fresh mode opens `../team-genesis/references/project-type-profiles.md` for role calibration. v2.1 adds tag-based routing fallback when paths don't match. v2.2 also reads the team file's `reviewers:` map to include domain reviewers in emitted prompts.
- `triage/SKILL.md` loads `references/triage-signals.md` at Step 2 (classification). v2.1 also reads `_index.md` for teams + tags AND `.claude/teamgenesis/decisions/_index.md` to surface related accepted decisions. v2.2 also notes domain reviewers when tags match a team's `reviewers:` map.

Keep each SKILL.md focused on its own protocol. Push calibration examples, schemas, recipes, and templates into `references/` or `templates/`.

## The invariants v2 / v2.1 / v2.2 enforce

Change any of these only with deliberation — they shape most design decisions in the skills.

- **CLAUDE.md ≤ 80 lines.** Auto-load performance is the whole reason the plugin exists. Overflow rules in order: cap Active Teams at 3 rows → drop Team Rosters hydration section → ask user to archive a team via `AskUserQuestion`.
- **Nested files written before CLAUDE.md.** Especially in migration: if any nested write fails, CLAUDE.md stays untouched and the project keeps working in v1 mode. No half-migrated states.
- **v2.2 marker written last.** `<!-- TeamGenesis v2.2.0 -->` lands in CLAUDE.md only after every other write succeeds. A failure anywhere else leaves the project looking like a prior version, so the next `/team-genesis` run retries from the top.
- **Auto-snapshots before governance changes (v2.1+).** Adding/archiving/superseding a team writes a snapshot to `.claude/teamgenesis/state/snapshots/` *before* touching team files — the pre-change state is the only thing the snapshot can preserve. Post-change snapshots are strictly less useful (you can read the current state file).
- **Accepted decisions are append-only (v2.1+).** Never edit the Decision section of an accepted decision file. Changed context → write a new decision with `supersedes: [<old-id>]`. The `superseded_by` field on the old file gets updated to maintain the graph. Editing in place breaks "freeze the why."
- **Hook installation requires explicit consent (v2.2).** `/team-genesis install-hooks` never writes to `settings.json` without an `AskUserQuestion` showing the full before/after diff. The user picks the target file (`.claude/settings.json` committed vs `.claude/settings.local.json` personal) or skips entirely. Auto-writing settings without consent is a footgun — settings are user territory.
- **Hook marker in prompt text (v2.2).** Every written hook prompt contains `{{TEAMGENESIS_HOOK_MARKER}} v2.2.0 | <event>`. This is how `/team-genesis uninstall-hooks` and upgrade detection find TeamGenesis-owned entries without fragile config comparisons.
- **Block-mode state-edit exception (v2.2).** When hooks are in `block` mode, edits to `.claude/teamgenesis/state/agent-state.md` are ALWAYS allowed. This is the unblock path — without it, a user who triggers block mode cannot clear it, and they're locked out.
- **Preserve other plugins' hook entries (v2.2).** `/team-genesis install-hooks` and `uninstall-hooks` touch only entries carrying the TeamGenesis marker. Never wipe or modify sibling plugins' hooks. Good-citizen invariant.
- **Domain-reviewer dual approval (v2.2).** When a decision's tags match a team's `reviewers:` map, BOTH the Critic AND the domain reviewer must appear in `reviewed_by` before `status: accepted`. Not "either" — both. Domain-only approval would create governance drift by delegation.
- **Templates are the source of truth for file structure (v2.1+).** `/team-genesis` reads `templates/*.tmpl` and fills `{{PLACEHOLDER}}` values. Do not compose files inline in SKILL.md. Schema field added → template + `file-format-spec.md` updated in the same edit.
- **No unfilled `{{` in output.** After template substitution, validate that no placeholder remains. Any `{{` left is a bug — abort, do not write.
- **All user input via `AskUserQuestion`.** No free-text prompts ("Please provide…", "Y/n?"). Every skill batches related questions, uses preview panels where output shapes differ, and leaves "Other" for custom input. Hard UX contract.
- **`CLAUDE.local.md` is never overwritten** once present. Deliberate asymmetry with CLAUDE.md, which is merged/replaced.
- **Zero file output from `/teamify` and `/triage`.** Any instinct to write a file from either skill is a bug — they produce assistant text only.
- **Quality floors:** boundaries = concrete actions; DoD = binary checks; contracts = real artifacts with format; stop conditions = trigger + action. The "Reference Floor" sections at the bottom of each SKILL.md are the calibration standard.

## When editing `skills/team-genesis/SKILL.md`

- Preserve the Step 0 → Step 1 (A/B/C) → Step 2 → Step 3 → Step 3.5 → Step 4 structure. Consumer automation depends on step numbering staying stable within a major version.
- **Step 0 (detect project state) is the v1/v2/fresh gate.** Without it, migrations can double-run or fresh installs can append v2 under an existing v1 block. Do not skip.
- Never inline schemas in this file. Point at `references/file-format-spec.md`. Drift between files is the whole reason that reference exists.
- For migration changes, edit `references/migration-v1-to-v2.md` — the SKILL.md section is a short pointer, not a duplicate of the procedure.
- Self-validate checklist in Step 3.5 must stay aligned with the invariants list above. If you change an invariant, update the checklist in the same edit.

## When editing `skills/teamify/SKILL.md`

- **Step 1 (detect governance version) and Step 3 team selection (via `_index.md` + glob match) are load-bearing.** Without them, `/teamify` regresses to v1 behavior — one team, guessed roster, stale state.
- **Step 2 shape-mismatch check is the anti-friction hook.** When the task looks SOLO or SUBAGENT, do not silently emit a team prompt — use `AskUserQuestion` to offer `/triage` or "force team." Keeping this gate prevents users from training themselves to ignore the output.
- Keep the 9-section emitted-prompt structure (Objective → Context → Team setup → Team rules → Detailed responsibilities → Collaboration rules → Files to inspect → Output rules → Final response expectation). Reference Floor at the bottom calibrates the quality bar.
- Output constraints are absolute: **only the prompt, no preamble, no closing notes.** The entire value proposition is pasteability.
- Teammate-names-in-quotes (`Designer "Iris"`) is not cosmetic — it's the accountability anchor for `SendMessage` cross-talk. Don't drop it.
- Keep v1 fallback working — users migrate at their own pace. Ripping out v1 parsing breaks real installs.

## When editing `skills/triage/SKILL.md`

- Classification order is **SOLO → SUBAGENT → TEAM**, first match wins. Do not reorder — SOLO requires all signals, SUBAGENT requires all signals, TEAM triggers on any signal. Reordering breaks the monotonicity.
- **Low-confidence path uses `AskUserQuestion`, not a guess.** Wrong classification is more expensive than one user click. The AskUserQuestion preview panels (what each shape's output would look like) are load-bearing — keep them populated.
- Never execute the task. Never dispatch agents. This skill classifies and returns — that's it. Drift toward "while classifying, also search the codebase a bit" leads to a skill that does two jobs badly.
- Signal rules live in `references/triage-signals.md`. SKILL.md references them; don't duplicate.

## When editing `plugin.json` / `marketplace.json`

- Bump `version` in both together. They're read independently by the marketplace and the installer.
- Both manifests describe three skills as of v2.0.0. Keep the descriptions in sync — especially keyword additions.
- Major version bumps (v2 → v3) require a migration path in `team-genesis/SKILL.md` Step 1 and a new reference in `references/`. Do not ship a major without it.

## When editing `references/file-format-spec.md`

- This is the one file both `/team-genesis` and `/teamify` treat as authoritative. Any schema change cascades through both skills.
- **Schema tag format** (`teamgenesis.<artifact>/v<major>`) is part of the public contract. Consumer projects on disk have these tags in their YAML frontmatter. Don't rename without a migration.
- Reserved fields at the bottom (`decisions_dir`, `snapshots_dir`, `hooks`) are placeholders for v2.1/v2.2. Do not use them for anything in v2.0.

## Conventions that aren't obvious from a single file

- **v2 marker detection** in all three skills greps CLAUDE.md for `<!-- TeamGenesis v2.0.0`. If the marker format ever changes, update detection logic in team-genesis/SKILL.md (Step 0), teamify/SKILL.md (Step 1), and triage/SKILL.md (Step 1) together.
- **Consumer `.claude/teamgenesis/` namespace** is plugin-scoped deliberately to avoid collision with future Claude Code conventions (a hypothetical official `.claude/memory/` or `.claude/agents/` wouldn't touch our paths). If you add a new subdirectory, keep it under `teamgenesis/`.
- **No tests.** PR review is the only gate. When changing generation behavior, include a before/after example of the generated artifacts in the PR description — reviewers eyeball the 80-line budget, schema validity, and quality floors by hand.
- **Backward-compat pledge:** v2 `/teamify` and `/triage` work against v1 projects without migration. Users migrate when they want multi-team or decision log features (v2.1+). Do not remove v1 parsing until at least one major version after v1 adoption has dropped to near-zero.

## What v2.1 shipped

- **Decision log** — `.claude/teamgenesis/decisions/` with dated files and `_index.md`. Any agent drafts (status: proposed); Critic approves (status: accepted). Accepted decisions are append-only; changes via supersession.
- **State snapshots** — `.claude/teamgenesis/state/snapshots/` with auto-triggers (team added / archived / superseded / migration) and manual via `/team-genesis snapshot "<label>"`. No auto-pruning — user retention decision.
- **Template assets** — `skills/team-genesis/templates/*.tmpl` with `{{PLACEHOLDER_NAME}}` syntax. Source of truth for file structure.
- **Tags-based routing** — `/teamify` falls back to team `tags` field for path-less tasks before defaulting to Core Team.
- **Related-decisions surfacing** — `/triage` reads decisions index and adds `RELATED DECISIONS:` line when a task's scope overlaps with accepted decisions.

## What v2.2 shipped

- **State-enforcement hooks** — prompt-based Claude Code hooks (Stop + PostToolUse) that remind or block agents who forget to update `agent-state.md`. User-configurable via `teamgenesis.hook_mode` (warn default, block opt-in) and threshold settings. Installation gated by `AskUserQuestion` with full diff preview.
- **Domain-specific decision approvers** — team files can declare a `reviewers:` map routing decision tags to specialist members. Security-tagged decisions require both Critic and Auditor approval; data-tagged decisions require Critic and DBA; etc. Backward-compatible — teams without `reviewers:` keep Critic-only approval.
- **Agent-initiated snapshots** — agents can write snapshot files directly with `trigger: agent` before risky work (major refactor, bulk file move, destructive migration). Label convention includes agent name + reason.
- **Rebuild-index utility** — `/team-genesis rebuild-index` regenerates `teams/_index.md` and/or `decisions/_index.md` from the canonical files. Recovers from drift caused by manual edits or merge conflicts.
- **`/team-genesis uninstall-hooks`** — clean removal of hook config via marker-based detection.
- **`reviewed_by` as list** — v2.2 format; v2.1 single-string form still accepted on read.

## What's deferred to v2.3+

Do not implement these in v2.2:

- **Extended `snapshot_of:` beyond agent-state.** v2.2 snapshots only `agent-state.md`. v2.3+ may include teams + decisions for full governance snapshots at a moment.
- **Auto-pruning of snapshots.** v2.2 has retention guidance but no enforcement. v2.3+ may add a `retention_policy:` field.
- **Per-project hook-prompt overrides.** v2.2 ships canonical hook prompts only. v2.3+ may add `teamgenesis.custom_prompts:` for projects needing domain-specific reminder text.
- **Cross-project governance sharing.** v2.2 is per-project. v2.3+ may add a way to import team files from a sibling project or published template repo.
- **Hook event extensions.** v2.2 uses Stop + PostToolUse. v2.3+ may add UserPromptSubmit (catch stale state at turn start) and SessionEnd (session summary).

If you find yourself wanting any of these during v2.2 work, note it and defer. Scope creep on a minor release is how you get a late major release instead.
