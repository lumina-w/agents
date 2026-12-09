# Roadmap

Pending work on this repository. Each item says what is missing and who it
depends on; a closed item is deleted (its history stays in git and the pull
requests).

## Contents

<!-- toc -->
- [Claude Code Review rejects release bot pull requests](#claude-code-review-rejects-release-bot-pull-requests)
<!-- tocstop -->

## Claude Code Review rejects release bot pull requests

`shared-claude-code-review.yml` passes
`allowed_bots: luminaw-agents,claude,lumina-w-automerge`, so a run started by
`lumina-w-release[bot]` fails with "Workflow initiated by non-human actor:
lumina-w-release (type: Bot)". A red review keeps a promotion PR out of `stg`.

- Seen on 2026-12-08: okroot-back #191 (run `48182944941`) and luminaw-docs
  #107 fail; terracore-front #365 and mikairo-docs #43 pass.
- Missing: add `lumina-w-release` to `allowed_bots` and release.
- Depends on: nobody, this repository's own change.
