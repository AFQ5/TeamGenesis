# TeamGenesis Plugin — Review Brief

> Audience: another agent reading this cold to understand the plugin and form an opinion.
> Source repo: `D:\Projects-POC\claude-code\TeamGenesis` (branch `main`, version `2.2.0`).
> Author of this brief reviewed: `plugin.json`, `marketplace.json`, `README.md`, `CLAUDE.md`, all three `SKILL.md` files, and the references / templates directories.

---

## 1. TL;DR

TeamGenesis is a **Claude Code plugin** (markdown-only — no code, no build, no tests) that generates **multi-agent team governance artifacts inside a *consumer* project**. It ships three composable skills:

| Skill | Slash trigger | Writes files? | Purpose |
|---|---|---|---|
| `team-genesis` | `/team-genesis` | **Yes** | Generates / migrates / updates the governance layout (CLAUDE.md + `.claude/teamgenesis/`) and optionally installs Claude Code hooks. |
| `teamify` | `/teamify "<task>"` | **No** | Reads the governance, routes one raw task to the right team, and emits a 9-section ready-to-paste prompt. |
| `triage` | `/triage "<task>"` | **No** | Classifies a task as **SOLO / SUBAGENT / TEAM** and recommends the next step. Pure classifier. |

The plugin's selling point: a compact `## Team Governance` block (≤ 80 lines) auto-loads into every Claude Code session via `CLAUDE.md`, and deeper specs live under `.claude/teamgenesis/` for on-demand loading.

Current version is **v2.2.0**, with backward compatibility to v1 and v2.0/v2.1 projects.

---

## 2. What the Plugin Does (mechanically)

### 2.1 The three skills compose through shared artifacts

```
<consumer-project>/
├── CLAUDE.md                                # auto-loaded; ≤ 80 lines hydrated index
├── CLAUDE.local.md                          # gitignored, never overwritten
└── .claude/
    ├── settings.json                        # (v2.2) hooks if user opts in (committed)
    ├── settings.local.json                  # (v2.2) hooks if user picks personal
    └── teamgenesis/
        ├── config.md                        # plugin metadata
        ├── teams/
        │   ├── _index.md                    # one row per team
        │   ├── core-team.md                 # always exists
        │   └── [specialized-team].md
        ├── decisions/                       # (v2.1+) append-only decision log
        │   ├── _index.md
        │   └── YYYY-MM-DD-<slug>.md
        └── state/
            ├── agent-state.md               # live, sectioned by team
            └── snapshots/                   # (v2.1+) point-in-time captures
                └── YYYY-MM-DDTHHMM-<label>.md
```

### 2.2 Integration contracts (the load-bearing bits)

1. **HTML marker in CLAUDE.md** — `<!-- TeamGenesis v2.2.0 | {DATE} | {PROJECT_NAME} -->` is how all three skills detect project state (v1 / v2.0 / v2.1 / v2.2 / fresh).
2. **`references/file-format-spec.md`** — canonical YAML schemas for every artifact. Authoritative; do not redefine schemas elsewhere.
3. **`templates/*.tmpl`** — `{{PLACEHOLDER_NAME}}` source-of-truth files for output structure. `/team-genesis` reads templates and substitutes; never composes inline.
4. **Hook marker in prompt text** (v2.2) — every hook prompt embeds `{{TEAMGENESIS_HOOK_MARKER}}` so `/team-genesis uninstall-hooks` can find its own entries by grep without fragile JSON config diffs.

### 2.3 What v2.2 added on top of earlier versions

- **State-enforcement hooks** (Stop + PostToolUse) that nag (or block) agents who forget to update `agent-state.md`. Modes: `warn` (default) / `block`.
- **Domain-specific decision approvers** — team files can declare `reviewers: { security: [auditor], data: [dba] }`; tagged decisions need both Critic + the matching domain reviewer.
- **Agent-initiated snapshots** — agents can write `trigger: agent` snapshots before risky work.
- **`/team-genesis rebuild-index`** — regenerates `_index.md` files from canonical sources after manual drift / merge conflicts.
- **`/team-genesis uninstall-hooks`** — clean removal via the hook-marker grep.
- **`reviewed_by` is now a list** (was a single string in v2.1).

---

## 3. Repository Layout

```
TeamGenesis/
├── .claude-plugin/
│   ├── plugin.json                          # name, version 2.2.0, keywords
│   └── marketplace.json                     # marketplace listing
├── skills/
│   ├── team-genesis/
│   │   ├── SKILL.md                         # 469 lines — the writer skill
│   │   ├── references/
│   │   │   ├── file-format-spec.md          # 697 lines — schemas
│   │   │   ├── decision-log-spec.md         # 380 lines
│   │   │   ├── snapshot-spec.md             # 315 lines
│   │   │   ├── hooks-spec.md                # 274 lines (v2.2)
│   │   │   ├── migration-v1-to-v2.md        # 275 lines
│   │   │   └── project-type-profiles.md     # 172 lines — role calibration
│   │   └── templates/                       # 9 .tmpl files, ~190 lines total
│   ├── teamify/
│   │   └── SKILL.md                         # 345 lines — task→prompt transformer
│   └── triage/
│       ├── SKILL.md                         # 276 lines — classifier
│       └── references/
│           └── triage-signals.md            # 157 lines
├── examples/                                # gitignored scratch (not shipped)
├── CLAUDE.md                                # 222 lines — meta-doc for editing the plugin
├── README.md                                # 84 lines — STALE, see §5
├── LICENSE                                  # MIT
└── .gitignore
```

**No build, no tests, no CI, no package manager.** Everything is markdown.

---

## 4. What It Does Well (Strengths)

### 4.1 Architecture & Discipline

- **Clear write/read separation.** Only `/team-genesis` writes files; `/teamify` and `/triage` are pure readers. This is enforced repeatedly in the SKILL.md files and CLAUDE.md ("Zero file output from `/teamify` and `/triage`. Any instinct to write a file from either skill is a bug").
- **Progressive disclosure built in.** Each `SKILL.md` references heavier docs (`references/`, `templates/`) only when needed. The main skill files stay focused on the protocol.
- **Templates as single source of truth** for output structure (`templates/*.tmpl` with `{{PLACEHOLDER}}` syntax). The "no unfilled `{{`" rule is repeated in self-validate checklists.
- **Strong invariants documented** in `CLAUDE.md` (e.g., "CLAUDE.md ≤ 80 lines", "nested files written before CLAUDE.md", "marker written last", "auto-snapshots before governance changes", "accepted decisions are append-only", "preserve other plugins' hook entries"). Each invariant has a clear *why*.
- **v1 → v2 migration with safety**. Nested files written first; CLAUDE.md only rewritten after validation; partial-failure recovery instructions; original v1 block preserved as HTML-commented backup.
- **Backward-compatible reads** (v2 `/teamify` and `/triage` work against v1 projects without forcing migration).

### 4.2 UX Contract

- **All user input via `AskUserQuestion`.** No free-text prompts. Forbidden phrasings are explicitly listed ("Please provide…", "Y/n?"). Batched questions (up to 4) with `preview` panels for shape comparison.
- **Hook installation gated by explicit consent** with full before/after diff. User picks committed (`settings.json`) vs personal (`settings.local.json`) vs skip. Never writes settings without confirmation.
- **Block-mode unblock path**: when hooks are in `block`, edits to `agent-state.md` are always allowed — the user can clear blocked state without being locked out.

### 4.3 Clever Mechanisms

- **Hook marker embedded inside the hook prompt text** (`{{TEAMGENESIS_HOOK_MARKER}} v2.2.0 | <event>`). Lets uninstall + upgrade detection work via simple grep without comparing JSON shapes against other plugins'.
- **Domain reviewers via `reviewers:` map**. A team file can route security-tagged decisions to Auditor + Critic, data-tagged decisions to DBA + Critic, etc. Backward-compatible: teams without `reviewers:` keep Critic-only approval.
- **Append-only decision log via supersession.** Accepted decisions never edited in place; changes write a new file with `supersedes: [<old-id>]` and update the old file's `superseded_by`. This "freezes the why" — important for audit trails.
- **Auto-snapshots are *pre*-change**. The pre-change state is the only thing the snapshot can preserve; post-change snapshots are strictly less useful. This is called out explicitly.
- **Names in quotes** (Architect "Lev", Critic "Kai") — accountability anchor for `SendMessage` cross-talk in emitted prompts.
- **Shape-mismatch check in `/teamify`**. If the raw task looks SOLO or SUBAGENT, it asks via `AskUserQuestion` rather than silently emitting team scaffolding for trivial work.

### 4.4 Self-Documentation

- **`CLAUDE.md` (root)** is unusually thorough as a project-maintenance doc — explains architecture, invariants, what each SKILL.md change must preserve, what's deferred to v2.3+. Anyone editing the plugin has a strong starting context.

---

## 5. What's Not Good (Weaknesses & Concerns)

### 5.1 Documentation drift

- **`README.md` is stale and v1-shaped.**
  - Says: "TeamGenesis appends a `## Team Governance` section to your `CLAUDE.md`" — that's v1 behavior.
  - Lists only `/team-genesis` — never mentions `/teamify` or `/triage`.
  - Shows a "Plugin Structure" diagram missing `teamify/`, `triage/`, `templates/`, and most of `references/`.
  - Project is at v2.2.0 but the README reads as if v2 doesn't exist.
- **`plugin.json` description is one ~600-character paragraph.** Hard to scan from a marketplace listing; harder to extract the three-skill story.
- **`marketplace.json` description duplicates content** with slightly different phrasing from `plugin.json` — manual sync risk.
- **The two manifests must be bumped together** (`plugin.json` and `marketplace.json`) — `CLAUDE.md` warns about this, but there's no automation. Easy to forget on a release.

### 5.2 Validation gap

- **Zero automated validation.** No tests, no schema validators, no CI. Validation is "install plugin, run against scratch project, eyeball output." `CLAUDE.md` is honest about this: *"PR review is the only gate."*
- **The "no unfilled `{{...}}` after substitution" rule is manual.** A bad template change can ship if Step 3.5's self-validate is skipped.
- **CLAUDE.md ≤ 80 lines** is also a manual self-check. Easy to violate during template edits.
- **Migration is critical and untested**. v1 → v2 migration has carefully designed partial-failure handling — but there's no automated regression test that proves it still works after each edit.
- **Coordination risk across three skills.** Marker-detection logic lives in *three* places (`team-genesis/SKILL.md` Step 0, `teamify/SKILL.md` Step 1, `triage/SKILL.md` Step 1). `CLAUDE.md` flags this explicitly; without a test, drift is invisible until a user hits it.

### 5.3 Surface area & complexity

- **Concept count is high for an end user.** "Hydrated index", "scope globs", "scope_excludes", "shared_with", "tags routing", "domain reviewers", "snapshot triggers (auto/manual/agent)", "hook modes (warn/block)", "supersession graph", "reviewed_by list" — all need to be understood for full v2.2 use.
- **Four versions coexist** (v1, v2.0, v2.1, v2.2). `CLAUDE.md` defends the backward-compat pledge, but every read path now has a 4-way conditional.
- **Three slash-command-like skills, but they're skills, not commands.** Triggered via skill description matches and trigger phrases. The README says "Run `/team-genesis`" as if it were a slash command, which works only when the user types those characters. This is a subtle confusion point for newcomers.

### 5.4 Mechanism-level concerns

- **Prompt-based hooks rely on Claude correctly executing the hook prompt every time** (no script determinism). Cross-platform by construction, but the "did you update agent-state.md?" check is a re-evaluated LLM judgment call, not a code check. False negatives (state was updated but hook complains) and false positives (hook misses staleness) are possible.
- **Block mode can frustrate users.** Even with the agent-state.md exception, a user whose hook fires incorrectly is now blocked from edits until they touch state. Recovery is fast but the surprise is real.
- **Snapshots only capture `agent-state.md`** — not team files, not decisions. `CLAUDE.md` acknowledges this is deferred to v2.3+. So "snapshot before risky work" doesn't actually preserve full governance state.
- **Domain-reviewer dual approval can deadlock.** A security decision needs both Critic AND Auditor in `reviewed_by`. If "Auditor 'Vera'" is just a name on paper (no human / agent actually playing the role today), tagged decisions can't accept. This isn't called out as a risk anywhere.
- **Plugin-name vs skill-name collision.** The plugin is `team-genesis`, and one of the three skills inside it is also `team-genesis`. Both manifests use the same name field. Conceptually fine; in conversations and search, can be confusing.

### 5.5 Minor issues

- `.gitignore` is essentially empty (11 bytes — just `examples/`).
- `examples/` is referenced in `CLAUDE.md` but gitignored. Loose convention for "shipped vs not".
- `CLAUDE.md` (root) is itself 222 lines — fine for maintainers, but it's the "instructions for Claude when editing this plugin" file, and it's long enough that future Claude sessions may not load all of it equally.
- Templates are short (~190 lines total across 9 files), but their `{{PLACEHOLDER}}` names are not enumerated anywhere except `file-format-spec.md §10` — a missing-placeholder bug requires reading both the template and the spec to diagnose.
- README's Plugin Structure diagram needs full rewrite (currently ~30% of the actual structure).

---

## 6. Quick "Verify Before Trusting" Checklist for the Reviewing Agent

If you're going to act on the plugin or recommend changes, sanity-check these first because they're the load-bearing claims:

- [ ] Confirm `plugin.json` `version` matches `marketplace.json` `metadata.version` (both should be `2.2.0`).
- [ ] Open `skills/team-genesis/SKILL.md` Step 0 and confirm the marker-detection table covers v2.2 / v2.1 / v2.0 / v1 / fresh.
- [ ] Open `skills/teamify/SKILL.md` Step 1 and `skills/triage/SKILL.md` Step 1 — confirm both detect the same marker variants. (Coordination risk per §5.2.)
- [ ] Run `grep -r "{{TEAMGENESIS_HOOK_MARKER}}" skills/` — should appear in `templates/settings-hooks.json.tmpl` and the team-genesis SKILL.md (install/uninstall sections).
- [ ] Open any `templates/*.tmpl` and confirm `{{PLACEHOLDER}}` names are documented in `references/file-format-spec.md §10`.
- [ ] Read `references/file-format-spec.md` first 100 lines — that's the contract; anything that contradicts it in `SKILL.md` files is the bug.
- [ ] Decide whether the README needs a v2 rewrite before any external user sees the marketplace listing.

---

## 7. Verdict (one paragraph)

The plugin is **architecturally sound and unusually well-documented for a markdown-only project**. The three-skill split, write/read asymmetry, AskUserQuestion contract, append-only decision log, and hook-marker mechanism are all thoughtful. The biggest real risk is **drift between coordinated files** (three SKILL.md files, six references, nine templates, two manifests) with **zero automated validation** and a **stale README** that a marketplace user will see first. The next agent's highest-value contributions would be: (1) rewriting `README.md` for v2.2, (2) adding even a tiny manual test script that exercises one fresh install + one v1→v2 migration in a scratch directory, and (3) auditing the three marker-detection sites for consistency. The deeper feature work (extended snapshots, auto-pruning, hook event extensions) is already correctly deferred to v2.3+ in `CLAUDE.md` — don't pull it forward.
