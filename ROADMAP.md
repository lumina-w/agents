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
- **Decide the future of `docs-sync.yml`.** It has had no caller on `dev`
  since 2026-12-04, when the three `*-docs` repos became public user guides
  and removed `docs-daily-sync.yml` and `docs-sync.config.yml`; the internal
  docs it maintained moved to `luminaw-os-back` (`docs/products/<product>/`).
  Either retire it (delete the workflow and its README section, and remove
  the leftover callers from the `main` branch of the docs repos), or point it
  at `luminaw-os-back`. The second needs the docs folder to be configurable:
  today it globs and validates `*.md` only at the root of the target repo
  (`ls *.md`, `^[^/]+\.md$`), so add a config key (for example `docs.dir`,
  default the root) used by the glob, the guardrail, the rename step and the
  prompt.
