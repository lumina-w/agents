# Checkpoint

## Current state

- Reusable AI agent workflows (`dev-agent.yml`, `docs-sync.yml`, `qa-agent.yml`,
  `shared-claude-code-review.yml`) released automatically from `main`.
- The repo carries `.agents/agent-standard.md`, a byte-for-byte copy of
  `docs/agent-standard.md` from `lumina-w/engineering-standards` v1.6.0, and
  `AGENTS.md` points to it.

## Last change (issue #115)

- Adopted engineering-standards v1.6.0: copied `.agents/agent-standard.md`
  and added the pointer in `AGENTS.md`, "Working on this repo".
- The workflow refs to v1.6.0 are upgraded separately in PR #114.

## Pending

- `cmp` of `.agents/agent-standard.md` against the `v1.6.0` tag itself (the
  copy was checked against the engineering-standards checkout; v1.7.0 did not
  change the file).
- Remaining items of the standard for main-only repos: `CLAUDE.md` importing
  only `@AGENTS.md`, `.claude/settings.json` with the layer 2 hooks, the
  `AGENTS.md` layout of the Documentation Standard template, and the
  "Branches and commits" section of `CONTRIBUTING.md` from v1.7.0.
