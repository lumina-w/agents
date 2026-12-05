# Roadmap

Pending work for this repo.

## Next

- **Release `v5.0.0` and move the AI callers to `@v5`.** The shared CI/CD and
  flow workflows moved to `lumina-w/engineering-standards` on 2026-12-05, so
  `v4` stays frozen at `v4.21.0` (see `CONTRIBUTING.md`). Tag `v5.0.0` and
  `v5` on the first `main` commit worth releasing, and move each repo's
  `dev-agent.yml`, `qa-agent.yml` and `shared-claude-code-review.yml` callers
  to `@v5` in the same PR that moves its other callers to engineering-standards
  (plan in that repo's `ROADMAP.md`).
- **Point `docs-sync.yml` at luminaw-os-back.** `docs.dir` support is in
  `main` (unreleased); the caller in luminaw-os-back (one job per project)
  needs `v5`. Then remove the leftover `docs-daily-sync.yml` and
  `docs-sync.config.yml` from the `main` branch of the three `*-docs` repos
  through their normal promotion.
