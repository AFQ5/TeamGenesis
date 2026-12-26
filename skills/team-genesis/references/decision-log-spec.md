# Decision Log Spec — TeamGenesis v2.1+

How `.claude/teamgenesis/decisions/` works: authority rules, workflow, slug conventions, supersession, `/teamify` integration. Main `SKILL.md` loads this lazily when creating or updating decisions. Schema is in `file-format-spec.md §7`.

---

## Why decisions live in files, not in chat

Decisions made in conversation evaporate. The next session's agents have no idea *why* a particular library was chosen, why a migration was shaped a certain way, or what alternatives were considered. Un-logged decisions get undone by later agents who don't know the history — this is the single biggest silent failure mode in multi-agent projects.

Decision files exist to freeze the "why" at the moment it was decided. An agent reading `.claude/teamgenesis/decisions/2026-04-22-auth-provider.md` six months later sees:

- What situation triggered the decision.
- What options were considered and rejected.
- Which option won and why.
- What downstream consequences follow.

This is non-negotiable context for any serious long-running project.

---

## Authority model

### Who writes

**Any agent** can draft a decision file. This is deliberate — capture should be low-friction. An Architect deciding between schema options, a Backend Specialist deciding between rate-limiter libraries, an Implementer deciding between retry strategies — all can write decision files as they work.

### Who approves

**Default (v2.1 and v2.2 backward-compat):** Only the Critic can flip `status: proposed → accepted` or `status: proposed → rejected`. The Critic's role is plan and decision review; approval authority aligns with that existing responsibility.

**Domain-specific approvers (v2.2+):** A team may declare a `reviewers:` map in its team file frontmatter (see `file-format-spec.md §4`). The map routes decision tags to member-ids authorized to approve alongside — or in place of — the Critic.

```yaml
# In team file frontmatter
reviewers:
  security: [auditor]
  data: [dba]
  performance: [profiler]
```

With this configured, a decision file with `tags: [security]` can be approved by the member with id `auditor`. The approval flow:

1. Any agent drafts the decision with `status: proposed`.
2. The drafter checks the decision's tags against the team's `reviewers:` map.
3. If any tag has a domain reviewer, **both** the Critic AND the domain reviewer must approve before `status: accepted` can be set. Frontmatter captures both:

```yaml
reviewed_by: [critic, auditor]
reviewed_at: 2026-04-22T15:30:00Z
```

`reviewed_by` becomes a list in v2.2 (was a single member-id string in v2.1). A single-reviewer case stays backward-compat readable — v2.2 loaders treat the string form as `[<member-id>]`.

4. If the decision has tags but none match any `reviewers:` entry, fall back to Critic-only approval (the v2.1 default).
5. If the decision has no tags at all, Critic-only approval (unchanged).

### Why both, not "either"

A domain reviewer replacing the Critic would let the Critic lose sight of decisions in their team's scope — governance drift by delegation. Requiring both preserves the Critic's end-to-end visibility while adding a real gate where domain competence matters.

A domain reviewer approving *alongside* the Critic also catches the case where the Critic doesn't catch domain-specific issues (a Critic strong on architecture might miss a subtle auth vulnerability that the Security specialist would immediately flag).

Workflow:

```
Any agent drafts (status: proposed, reviewed_by: [])
                 │
                 ▼
   Critic reviews, sets reviewed_by: [critic]
                 │
                 ├── Decision has domain tags in reviewers: map?
                 │        │
                 │   Yes  ▼               No ─→ status: accepted, reviewed_by: [critic]
                 │   Domain reviewer adds themselves
                 │   to reviewed_by.
                 │        │
                 │        ▼
                 │   All required approvers present?
                 │        │
                 │    Yes ▼
                 │   status: accepted
                 │
                 ▼
(Or at any point: Critic or domain reviewer rejects → status: rejected, reviewed_by: [whoever reviewed], rationale appended to body)
```

The order (Critic first vs. domain reviewer first) is not enforced — whoever reviews first adds themselves, the last required reviewer flips the status.

### Why split drafter and approver

The pattern mirrors plan-before-code (any agent drafts plans, Critic approves before implementation). It keeps capture fast while preventing casual decisions from becoming authoritative without a review gate.

Compare alternatives:
- **Critic-only writes:** fewest bad decisions logged, but slow capture — context gets lost while waiting for Critic bandwidth.
- **Any agent accepts too:** fast capture but premature decisions ship, then get silently reversed when Critic eventually reviews (worse than if they were never logged).
- **Multi-reviewer:** more rigor but adds coordination overhead for little marginal value on most decisions.

The drafter/approver split is the Pareto-optimal choice for v2.1.

---

## Workflow

### 1. Draft (any agent)

An agent makes a decision during work. Before acting on it, they write a decision file:

```
.claude/teamgenesis/decisions/2026-04-22-auth-provider.md
```

Frontmatter starts as:

```yaml
---
schema: teamgenesis.decision/v2
id: 2026-04-22-auth-provider
date: 2026-04-22
status: proposed
team: core-team
authors: [architect]          # the drafter's member-id
reviewed_by: null
reviewed_at: null
supersedes: []
superseded_by: null
tags: [auth, security]
---
```

Body populated with Context / Options / Decision / Consequences sections per `file-format-spec.md §7`.

### 2. Index update (the same agent or /team-genesis)

The drafter adds a row to `.claude/teamgenesis/decisions/_index.md`. Since `_index.md` regeneration is what keeps the enumeration cheap, agents who write decisions should also append the index row — it's two file writes, both small.

Alternative: a user running `/team-genesis rebuild-index` regenerates `_index.md` by globbing the decisions directory. Use this after batch edits or manual cleanup.

### 3. Critic reviews

The Critic opens the decision file, evaluates against Context / Options / Consequences, and updates frontmatter:

- **Accept:**
  ```yaml
  status: accepted
  reviewed_by: critic
  reviewed_at: 2026-04-22T15:30:00Z
  ```
- **Reject:**
  ```yaml
  status: rejected
  reviewed_by: critic
  reviewed_at: 2026-04-22T15:30:00Z
  ```
  Plus: append a "## Rejection rationale" section to the body.

The index row updates to reflect the new status.

### 4. (Later) Supersession

When circumstances change and a previously accepted decision no longer holds, an agent writes a **new** decision file with `supersedes: [<old-id>]`. The old file's frontmatter gets `superseded_by: <new-id>` appended; body stays intact as the historical record.

This is append-history, not mutation. A reader can trace every decision's lineage by walking `supersedes` / `superseded_by`.

---

## Slug conventions

Decision IDs follow `YYYY-MM-DD-<slug>` where `<slug>` is:

- Lowercase ASCII letters, digits, hyphens only.
- Describes the decision topic in 2–6 words.
- ≤ 40 characters after the date prefix.
- Unique within the project (if a topic recurs on the same day, suffix `-v2`, `-v3`).

Good slugs: `auth-provider`, `event-bus-choice`, `prisma-v5-upgrade`, `rate-limiter-redis-vs-memory`, `api-versioning-strategy`.

Bad slugs: `decision-1`, `thinking-about-auth`, `we-decided-to-use-redis-for-the-rate-limiter-because-of-latency` (too long), `AuthProvider` (wrong case), `auth_provider` (underscores).

---

## When to write a decision

An agent writes a decision file when **any** of these holds:

- The choice involves tradeoffs between ≥ 2 viable options.
- The choice affects more than one agent's work (e.g., changes a contract).
- The choice would be hard to reconstruct later if reviewed cold ("why did we pick X?").
- A library, framework, pattern, or architectural approach was picked among alternatives.
- A plan was rejected and replaced with a different plan.

An agent does **not** write a decision file for:

- Routine implementation picks (variable names, local function structure).
- Literal translations of the spec ("PROJECT_BRIEF.md says use PostgreSQL" isn't a decision).
- Bug fixes with obvious causes.
- Stylistic conventions already encoded in project config.

The floor is: "could this decision be undone by a future agent who doesn't know why we did it this way?" If yes, log it. If no, skip.

---

## `/teamify` integration

When `/teamify` emits a team prompt in v2.1+, the **Team rules** section of the emitted prompt includes a decision-writing clause:

> Any agent who makes a non-trivial choice (library, pattern, architectural approach, rejected alternative) writes a decision file at `.claude/teamgenesis/decisions/YYYY-MM-DD-<slug>.md` with `status: proposed`. The Critic reviews and flips to `status: accepted` or `status: rejected` before downstream work proceeds.

This line is boilerplate — `/teamify` inserts it verbatim for v2.1+ projects. The presence of the rule in every emitted prompt is what makes decision logging consistent across tasks rather than opportunistic.

---

## `/triage` integration

`/triage` reads `.claude/teamgenesis/decisions/_index.md` when classifying a task. If the raw task matches tags of recent `accepted` decisions, the classification output adds a line:

```
RELATED DECISIONS: 2026-04-22-auth-provider (accepted), 2026-04-18-session-migration (accepted) — agents should read these before starting.
```

This prevents tasks from silently re-deciding things the team has already decided. It's advisory, not blocking — the user can proceed regardless.

---

## Index management

`_index.md` sort order (described in `file-format-spec.md §8`):

1. `proposed` decisions first (they need review — visibility matters).
2. `accepted` decisions by date, newest first.
3. `rejected` and `superseded` at the bottom, newest first within each group.

Cap the displayed table at 30 rows. Older entries remain as files on disk but aren't enumerated in the main index table. If you need full history, glob `.claude/teamgenesis/decisions/*.md`.

### Regeneration triggers

`/team-genesis` regenerates `_index.md` when:

- A new decision file is written.
- A decision's status changes (propose → accept/reject, accept → superseded).
- The user runs `/team-genesis rebuild-index` explicitly.

Agents writing decisions mid-task should write the index row incrementally (append, don't regenerate the whole table) — cheaper and avoids contention.

---

## Common failure modes to watch for

1. **Drafting without approving.** Decision files accumulate in `status: proposed` because the Critic never reviews. `/triage` flags this when a task relates to a stale proposed decision; `/team-genesis` can be extended in v2.2 to report "N decisions waiting on Critic review."
2. **Silent supersession.** An agent makes a new choice but doesn't write a new decision file that supersedes the old one. The old decision's `status: accepted` misleads future agents. Mitigation: the `/teamify` boilerplate rule makes decision-writing explicit in every team prompt.
3. **Slug collision.** Two agents draft decisions on the same topic the same day with the same slug. File write collides. Mitigation: agents check the existing directory before writing; if a file with the intended slug exists, suffix `-v2` / `-v3` on the new draft.
4. **Content drift between decision body and team file.** A decision says "use Redis for rate limiting" but the team file's contracts still specify in-memory rate limiter. Mitigation: accepted decisions that change contracts require a corresponding team file update as part of the acceptance — `/team-genesis update` can batch both.

---

## Example decision files

### Example 1: Critic-only accepted (v2.1 format, still valid in v2.2)

```yaml
---
schema: teamgenesis.decision/v2
id: 2026-04-22-auth-provider
date: 2026-04-22
status: accepted
team: core-team
authors: [architect]
reviewed_by: [critic]                  # v2.2: list form; v2.1 single-string form still accepted
reviewed_at: 2026-04-22T15:30:00Z
supersedes: []
superseded_by: null
tags: [auth, security]
---

# Auth provider choice

## Context
Need password reset flow. Existing auth is homegrown session cookies. Adding reset securely requires either extending homegrown code or adopting a framework.

## Options considered
1. Keep homegrown, add reset endpoints. Cost: 2–3 days. Risk: security-sensitive code we own.
2. Adopt Auth.js. Cost: ~1 week migration + 2-week stabilization. Risk: vendor churn.
3. Adopt Clerk. Cost: ~3 days. Risk: pricing model + egress lock-in.

## Decision
Option 2 (Auth.js). Owning auth code is risk we don't need; Clerk's lock-in is worse than Auth.js's OSS churn.

## Consequences
- Migration owned by a new team: Migration Strike (created separately).
- Breaks existing session cookie logic — tracked in a separate decision (2026-04-22-session-migration).
- Critic must re-validate security invariants post-migration against PROJECT_BRIEF.md §4.2.

## References
- PROJECT_BRIEF.md §4.2 (authentication requirements)
- .claude/teamgenesis/teams/migration-strike.md
```

### Example 1b: dual approval (v2.2 domain reviewer)

Core Team's file declares `reviewers: {security: [auditor]}`. A decision tagged `[auth, security]` requires both Critic and Auditor approval before `status: accepted`:

```yaml
---
schema: teamgenesis.decision/v2
id: 2026-05-02-jwt-algorithm
date: 2026-05-02
status: accepted
team: core-team
authors: [architect]
reviewed_by: [critic, auditor]         # both required because "security" tag maps to auditor
reviewed_at: 2026-05-02T11:45:00Z      # timestamp of the second (final) approval
supersedes: []
superseded_by: null
tags: [auth, security]
---

# JWT signing algorithm choice

## Context
Auth.js migration (2026-04-22-auth-provider) requires picking a JWT signing algorithm. Options have different security and operational tradeoffs.

## Options considered
1. HS256 (HMAC, shared secret). Simpler ops, but any service holding the secret can forge tokens.
2. RS256 (RSA asymmetric). Private key signs, public key verifies. Harder to operate, safer separation.
3. EdDSA (Ed25519). Newer, smaller signatures, comparable security to RS256, growing library support.

## Decision
RS256. Ecosystem maturity outweighs EdDSA's operational niceties for v1.

## Consequences
- Need to generate + rotate RSA key pair at deploy time.
- Adds `jose` dependency to the auth path.
- Critic re-validates key rotation plan before release.
- Auditor confirms HS256-vulnerability class is fully avoided.
```

### Example 2: superseded

```yaml
---
schema: teamgenesis.decision/v2
id: 2026-03-10-prisma-v5
date: 2026-03-10
status: superseded
team: core-team
authors: [architect]
reviewed_by: critic
reviewed_at: 2026-03-10T10:00:00Z
supersedes: []
superseded_by: 2026-06-15-drizzle-migration
tags: [data, orm]
---

# Upgrade to Prisma v5

[...body unchanged from acceptance, reads as historical record...]
```

And the successor:

```yaml
---
schema: teamgenesis.decision/v2
id: 2026-06-15-drizzle-migration
date: 2026-06-15
status: accepted
team: core-team
authors: [architect, backend]
reviewed_by: critic
reviewed_at: 2026-06-15T14:00:00Z
supersedes: [2026-03-10-prisma-v5]
superseded_by: null
tags: [data, orm, migration]
---

# Migrate from Prisma to Drizzle

## Context
Prisma v5 upgrade (decision 2026-03-10-prisma-v5) proved to have... [etc]
```
