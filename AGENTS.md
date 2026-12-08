# AGENTS.md

Guidance for people and agents working in this repository.

## Issue coordination (people and agents)

People and several agents work issues in this repository. Labels and assignees decide who works on what.

### Labels

- `agent-ok`: a person marked this issue as fine for agents to work.
- `agent:in-progress`: an agent is working on this right now.
- `human`: only people work this issue; agents stay off it.
- `needs-info`: too vague to act on until open questions are answered.

### Rules

1. **Triage is always allowed.** You may add type and priority labels, flag duplicates, link related issues and PRs, and leave one comment with a short plan or questions. If the issue is too vague, add `needs-info`. Triage never counts as claiming the issue.
2. **Only work an issue when all of these are true:** it has `agent-ok`, no person is assigned, and it has none of `human`, `agent:in-progress` or `needs-info`.
3. **Claim it before you start.** Add `agent:in-progress` and comment with who is working it (agent name, plus a session or cloud agent link if there is one).
4. **Check again right before you open a PR.** If someone was assigned, or `human` was added, while you worked, stop. Comment with what you have and do not open the PR.
5. **Link the PR to the issue.** Put `Fixes #<number>` in the PR body. Remove `agent:in-progress` when the PR is opened, or when you stop working the issue.
6. **Leave other work alone.** Never reassign, relabel or close an issue someone else claimed, and never remove `human`.
7. **Never create a missing label.** Triage without it and mention in your comment that it is missing.
