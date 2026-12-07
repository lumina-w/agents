# Checkpoint

## Current state

- Reusable AI agent workflows (`dev-agent.yml`, `docs-sync.yml`, `qa-agent.yml`,
  `shared-claude-code-review.yml`) released automatically from `main`.
- The repo carries `.agents/agent-standard.md`, a byte-for-byte copy of
  `docs/agent-standard.md` from `lumina-w/engineering-standards` v1.9.0, and
  `AGENTS.md` points to it.
- Dependency updates go through Renovate (`renovate.json`, extending the
  shared `configs/renovate/default.json` preset). The repo never had
  `.github/dependabot.yml`.

## Last change (issue #121)

- Adopted engineering-standards v1.9.0: added `renovate.json` from
  `templates/renovate/renovate.json` and recopied `.agents/agent-standard.md`
  (new `docs_check.py --enforce` rules in "Documentation").
- The workflow refs to v1.9.0 were upgraded separately in PR #120.
- No `shared-docs-check.yml` caller exists here, so there was no
  `enforce: true` to set.

## Pending

- Run `python3 scripts/docs_check.py --enforce` (v1.9.0) on this repo: the
  dev agent could not run it. Relative links and anchors were checked by
  hand and resolve; external URLs were not checked.
- Decide whether this repo gets a `shared-docs-check.yml` caller with
  `enforce: true`.
- Files the docs check requires for every repo and missing here:
  `CLAUDE.md`, `SECURITY.md`, `LICENSE`, `CHANGELOG.md`.
- Remaining items of the standard for main-only repos: `CLAUDE.md` importing
  only `@AGENTS.md`, `.claude/settings.json` with the layer 2 hooks, the
  `AGENTS.md` layout of the Documentation Standard template, and the
  "Branches and commits" section of `CONTRIBUTING.md` from v1.7.0.
