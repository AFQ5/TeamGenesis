---
name: teamify
description: Use when user mentions teamify
---

Rewrite the user's raw task into a Claude Code prompt that uses an agent team, not subagents.

Treat everything after this instruction as the user’s raw request.

Output constraints:

- Return only one final prompt.
- No explanation.
- No intro text.
- No notes.
- No surrounding quotes unless needed inside the prompt itself.

Mandatory structure for the rewritten prompt:

1. Objective
2. Context
3. Team setup
4. Team rules
5. Detailed responsibilities
6. Collaboration rules
7. Files to inspect
8. Output rules
9. Final response expectation

Mandatory prompt behavior:

- Start with a clear instruction to use an agent team, not subagents.
- Create the best 3 to 5 teammates for the task.
- Give each teammate a role title and teammate name in quotes.
- Tell teammates to work in parallel where possible.
- Require cross-communication using SendMessage.
- If files or folders are mentioned, instruct the team to inspect them first.
- If output files or folders are mentioned, include exact write targets.
- If the task is evaluative, require a strict judgment, not a soft summary.
- If the task is design-oriented, require concrete design output.
- If the task is QA-oriented, require real QA standards and rejection reasoning.
- If the task is performance-oriented, require benchmarks, bottlenecks, and prioritized improvements.

Role selection guidance:

- Design: analyst, designer, architect, reviewer, lead
- QA: analyst, qa-reviewer, auditor, judge
- Performance: profiler, reviewer, benchmarker, lead
- Research/docs: researcher, extractor, validator, synthesizer, lead

Quality bar:

- Specific
- Strict
- Practical
- Ready to paste into Claude Code
- No vague filler
