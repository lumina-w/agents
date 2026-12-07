# Checkpoint

## Contents

<!-- toc -->
- [Current state](#current-state)
- [Last change (issue #132)](#last-change-issue-132)
- [Pending](#pending)
<!-- tocstop -->

## Current state

- Reusable AI agent workflows (`dev-agent.yml`, `docs-sync.yml`, `qa-agent.yml`,
  `shared-claude-code-review.yml`) released automatically from `main`.
- The repo carries `.agents/agent-standard.md`, a byte-for-byte copy of
  `docs/agent-standard.md` from `lumina-w/engineering-standards` (identical to
  v1.11.2), and `AGENTS.md` points to it.
- Dependency updates go through Renovate (`renovate.json`). The repo never had
  `.github/dependabot.yml`.
- Every file the Documentation Standard requires for a Tooling repo exists:
  `README.md`, `AGENTS.md`, `CLAUDE.md`, `SECURITY.md`, `LICENSE` (MIT),
  `CONTRIBUTING.md`, `CHANGELOG.md`.

## Last change (issue #132)

Adoption of the pending engineering-standards sections (v1.3.0, v1.4.0,
v1.6.0, v1.7.0, v1.9.0):

- Added `CLAUDE.md` (imports `@AGENTS.md` and `@.agents/agent-standard.md`,
  plus a Critical section), `SECURITY.md` from the template and `LICENSE`
  (MIT, 2026, as the standard's table says for `agents`).
- `README.md` now opens with `# Lúmina W Agents` and repeats the GitHub
  description from `rules/repo-metadata.json`; added Contributing, Security
  and License sections.
- `CONTRIBUTING.md` carries the template's "Branches and commits" section
  unchanged (v1.7.0).
- `AGENTS.md` got a Commands section (the YAML lint commands moved there from
  `CONTRIBUTING.md`) and links the commit rules instead of repeating them.
- Tables of contents written by hand, following `docs_toc.py`'s format, in
  `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md` and this file.
- The agent standard recopies (v1.4.0, v1.6.0, v1.9.0) and `renovate.json`
  were already done by earlier upgrade PRs.

## Pending

- Run `python3 scripts/docs_toc.py` and `python3 scripts/docs_check.py
  --enforce` from engineering-standards on this repo: the dev agent could not
  run them. External URLs were not checked.
- Decide whether this repo gets a `shared-docs-check.yml` caller with
  `enforce: true` (none exists today, so there was nothing to set).
- `AGENTS.md` still does not follow the template's section layout (Project,
  Architecture map, Testing, Constraints, Related repositories), and the
  README does not have the template's badges or Overview/Stack/Getting started
  sections.
- `.claude/settings.json` with the layer 2 hooks.
- Close issue #132 once the PR merges and the checks above pass.
