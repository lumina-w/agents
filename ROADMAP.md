# Roadmap

Pending work for this repo.

## Next

- **Finish moving the AI callers to `@v5`.** `v4` stays frozen at `v4.21.0`
  (see `CONTRIBUTING.md`); `v5.0.0` and `v5` were cut by `release.yml` on
  2026-12-05. Each repo's `dev-agent.yml`, `qa-agent.yml` and
  `shared-claude-code-review.yml` callers move to `@v5` in the same PR that
  moves its other callers to engineering-standards. Done on `dev` in every
  repo but terracore-back, mikairo-back, mikairo-front and mikairo-docs
  (mikairo-page's PR is open); engineering-standards' `ROADMAP.md` lists
  what each one waits for.
- **Drop the old docs sync files from `stg` and `main` of the `*-docs`
  repos.** `docs-sync.yml` runs from luminaw-os-back since 2026-12-05 (first
  run: luminaw-os-back#67). `docs-daily-sync.yml` and `docs-sync.config.yml`
  are gone from `dev` everywhere but still on `stg` and `main` of okroot-docs
  and terracore-docs; they leave with the normal promotions. okroot-docs'
  daily `dev -> stg` promotion failed on 2026-12-03 and 2026-12-04 because
  the job never started (account billing, before the repo went public);
  check the next run.
