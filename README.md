# Lúmina W Agents

Lúmina W Agents: reusable GitHub workflows for the Claude dev, QA, code review and docs sync agents.

Central repo of the AI agent workflows of the `lumina-w` organization: the
Claude dev agent, the Claude QA agent, the Claude code review and the daily
docs sync. Every AI workflow here declares only `on: workflow_call`: it does
nothing by itself. Each product repo keeps a thin caller that sets the
triggers and calls the workflow pinned to the major tag, so the logic lives
once, here. The repo's own `automerge.yml` and `release.yml` are callers of
engineering-standards workflows (see [Versioning](#versioning)).

- **Current version:** `v5`, moved automatically on every release (the first
  is `v5.0.0`). `v4` is frozen at `v4.21.0`; see [Versioning](#versioning).
- **Docs in this repo:**
  - `README.md` (this file): what each workflow does, who uses it, how to call it.
  - [`AGENTS.md`](AGENTS.md): the dev agent in detail (modes, layers, guardrails, checkpoint), and the commands.
  - [`CLAUDE.md`](CLAUDE.md): what Claude Code must not miss here.
  - [`CONTRIBUTING.md`](CONTRIBUTING.md): how to change a workflow, test it and release it.
  - [`SECURITY.md`](SECURITY.md): how to report a vulnerability.
  - [`docs/roadmap.md`](docs/roadmap.md): pending work.

What does not live here: the git conventions (commit format, scopes,
`dev -> stg -> main` rules) and the shared CI/CD and flow workflows belong to
[`lumina-w/engineering-standards`](https://github.com/lumina-w/engineering-standards), and
the personal Claude Code configuration belongs to `wavival-coding-config`.

## Contents

<!-- toc -->
- [Catalog](#catalog)
- [Moved to engineering-standards](#moved-to-engineering-standards)
- [Who calls what](#who-calls-what)
- [Calling a workflow](#calling-a-workflow)
  - [Runner selection (`runner-label`)](#runner-selection-runner-label)
  - [Secrets by workflow](#secrets-by-workflow)
- [Dev agent (`dev-agent.yml`)](#dev-agent-dev-agentyml)
  - [Minimal caller (`.github/workflows/claude.yml`)](#minimal-caller-githubworkflowsclaudeyml)
  - [Inputs](#inputs)
  - [Callers today](#callers-today)
  - [Trying it](#trying-it)
- [Other workflows](#other-workflows)
  - [`docs-sync.yml`](#docs-syncyml)
  - [`shared-claude-code-review.yml`](#shared-claude-code-reviewyml)
- [Versioning](#versioning)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
<!-- tocstop -->

## Catalog

| Workflow | Purpose | Status |
|---|---|---|
| `dev-agent.yml` | Claude dev agent: implements labeled issues, iterates on `@claude` comments, fixes its own PRs when CI fails. Opens PRs against `dev`, never merges. | In use by the 8 product repos, Lumina OS and Mikairo |
| `qa-agent.yml` | Claude QA agent: validates a change already merged into `dev` when an issue gets `testing-qa-ready`; closes it as completed when it passes, files a `bug` + `dev-ft-ready` issue for the dev agent when it fails. Never writes code. | Rolling out: luminaw-os-back, luminaw-os-front, mikairo-back, mikairo-front, mikairo-page |
| `docs-sync.yml` | Daily sync of a project's internal docs folder from the `dev` branch of its source repos. | In use by luminaw-os-back (see [Who calls what](#who-calls-what)) |
| `shared-claude-code-review.yml` | Claude code review with inline comments on the PR. Skips PRs from Renovate, Dependabot and `lumina-w-release`; reviews agent PRs. | In use by 7 repos |

## Moved to engineering-standards

On 2026-12-05 every workflow that is not an AI agent moved to
[`lumina-w/engineering-standards`](https://github.com/lumina-w/engineering-standards):
`automerge-dev.yml`, `delete-merged-branches.yml`, `repo-sync.yml` (with
`.github/repo-sync.config.yml`), every `shared-*.yml` except
`shared-claude-code-review.yml`, and the `start-postgres` action. Their
reference is `docs/shared-workflows.md` there.

The files are gone from `main` here. Migrated callers point to
`lumina-w/engineering-standards/...@vX.Y.Z`; the repos that still call
`lumina-w/agents/.github/workflows/<file>@v4` (resolved to `v4.21.0`, the
last release that contains them) keep working from that tag. That is why `v4` must not move past `v4.21.0` until no caller
in the organization references a moved file.

## Who calls what

Verified on 2026-12-05 on the `dev` branch of every repo in the
organization. Every caller below pins `@v5`, except terracore-back,
mikairo-back, mikairo-front, mikairo-page and mikairo-docs, which still pin `@v4` until
their move to engineering-standards (`v4.21.0` has the same inputs, so they
keep working).

| Workflow | Callers (on `dev` and `stg`) |
|---|---|
| `dev-agent.yml` | terracore-back, terracore-front, terracore-page, okroot-back, okroot-front, okroot-page, blog-w, luminaw-page, luminaw-os-back, luminaw-os-front, mikairo-back, mikairo-front, mikairo-page (`claude.yml`) |
| `qa-agent.yml` | luminaw-os-back, luminaw-os-front, mikairo-back, mikairo-front, mikairo-page (`qa.yml`) |
| `shared-claude-code-review.yml` | terracore-back, terracore-front, okroot-back, okroot-front, okroot-page, blog-w, luminaw-page (`claude-code-review.yml`) |
| `docs-sync.yml` | luminaw-os-back (`docs-sync.yml`, one job per project: `docs/lumina-w`, `docs/products/okroot`, `docs/products/terracore`), pinned to `@v5`; its first run, on 2026-12-05, opened luminaw-os-back#67. The `*-docs` repos removed their caller (`docs-daily-sync.yml`) and `docs-sync.config.yml` from `dev` on 2026-12-04, when they became public user guides; both files are still on `stg` and `main` of okroot-docs and terracore-docs until the next promotions (luminaw-docs and mikairo-docs no longer have them on any branch) |

`wavival/wavival.dev` is in the personal account, not in the organization,
and does not call any of these workflows.

## Calling a workflow

The caller lives in the consumer repo's `.github/workflows/`, sets the
triggers and pins the major tag:

```yaml
name: Claude code review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
permissions:
  contents: read
  pull-requests: read
  issues: read
  id-token: write
jobs:
  review:
    uses: lumina-w/agents/.github/workflows/shared-claude-code-review.yml@v5
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Rules that apply to every workflow:

- **Pin `@v5`,** never `@main` or a branch. `@v5.Y.Z` pins one exact release.
- **Triggers belong to the caller.** The workflows only declare
  `workflow_call`.
- **Permissions:** each job here declares its minimum permissions, and the
  caller job must grant at least those (a reusable workflow cannot get more
  than its caller).
- **Secrets:** pass them one by one under `secrets:`, or `secrets: inherit`
  (what `dev-agent.yml` and `docs-sync.yml` callers do). Secrets are not
  available to workflows triggered by Dependabot unless they also exist in the
  Dependabot secret store.
- **Check names** show up as `<caller job> / <job name>`. Moving a repo to a
  shared workflow changes the names, so the required checks of its branch
  protection must be updated in the same change.


### Runner selection (`runner-label`)

`dev-agent.yml`, `qa-agent.yml`, `shared-claude-code-review.yml` and
`docs-sync.yml` accept `runner-label`, with the same values as the shared
workflows of engineering-standards: empty (default) is `ubuntu-latest`, a
single label picks the self-hosted runner with that label, and a JSON array
such as `'["self-hosted", "build", "lumina-w"]'` picks a runner with all of
those labels. A private caller needs a self-hosted runner, since the
organization has no GitHub-hosted minutes for private repos. The runner
standard is `docs/runner-standard.md` in engineering-standards.

### Secrets by workflow

| Workflow | Secret | Required | Use |
|---|---|---|---|
| `dev-agent.yml` | `CLAUDE_CODE_OAUTH_TOKEN` | yes | Claude authentication |
| | `AGENTS_APP_PRIVATE_KEY` | yes | With the org variable `AGENTS_APP_CLIENT_ID`, the `luminaw-agents` App token the agent checks out, pushes and opens its PR with (it needs Workflows write, so it can change `.github/workflows/`) |
| | `DOCS_SOURCES_READ_TOKEN` | no | Read-only org token to clone `<project>-docs` as context |
| | `PROMOTE_TOKEN` | no | Commits the checkpoint and marks the PR ready so PR workflows run again |
| `qa-agent.yml` | `CLAUDE_CODE_OAUTH_TOKEN` | yes | Claude authentication |
| | `PROMOTE_TOKEN` | no | Files the bug issue as a person, so the dev agent starts (writes by `GITHUB_TOKEN` start no workflow) |
| | `DOCS_SOURCES_READ_TOKEN`, `NPM_PACKAGES_TOKEN` | no | Project docs as context; private `@lumina-w` packages |
| `docs-sync.yml` | `CLAUDE_CODE_OAUTH_TOKEN` | yes | Claude authentication |
| | `DOCS_SOURCES_READ_TOKEN` | yes | Reads the source repos |
| | `PROMOTE_TOKEN` | no, needed in practice | Pushes the sync branch and opens its PR so the base branch's required checks run; without it the PR uses the workflow token and its checks never start |
| `shared-claude-code-review.yml` | `CLAUDE_CODE_OAUTH_TOKEN` | yes | Claude authentication |

`CLAUDE_CODE_OAUTH_TOKEN`, `AGENTS_APP_PRIVATE_KEY`, `DOCS_SOURCES_READ_TOKEN` and
`PROMOTE_TOKEN` are organization secrets. `DOCS_SOURCES_READ_TOKEN` is a fine-grained PAT with
Contents read-only on the code repos, `agents` and the `*-docs` repos.

<!-- dev-agent:start -->
## Dev agent (`dev-agent.yml`)

Summary here; the full reference (modes, trigger rules, the nine layers,
guardrails, checkpoint, labels) is in [`AGENTS.md`](AGENTS.md).

Events sent by a bot are ignored to avoid loops, except bots listed in the
org variable `AGENT_TRUSTED_BOTS` (comma separated logins, for example the
Lumina OS GitHub App `<app-slug>[bot]`), which dispatches issues and `@claude`
comments from the virtual office. The same list is passed to
`claude-code-action` as `allowed_bots`, which otherwise refuses any run a bot
started. `qa-agent.yml` follows the same rule.

The agent works from a labeled issue to a PR against `dev`, and stops there.
The rest of the flow belongs to the repo's workflows:

```
issue + label --> dev agent --> PR into dev --> CI --(green)--> automerge-dev --> merge commit into dev
                                   ^             |                                       |
                                   |           (red)                                     v
                                   +-- fix mode (max 2) <--+          delete-merged-branches (every 12 h)
                                                                                         |
                                            promote-dev-to-stg (10:00 UTC) --> stg --(person)--> main
```

| Event | Mode | Default model | Turns |
|---|---|---|---|
| Label `dev-ft-ready` on an issue | implement | `opus` | 80 |
| Label `dev-ft-small` on an issue | implement | `sonnet` | 40 |
| Comment containing `@claude` on a PR | iterate | `sonnet` | 40 |
| The `CI` workflow fails on a PR labeled `dev-agent` | fix | `opus` | 80 |

### Minimal caller (`.github/workflows/claude.yml`)

```yaml
name: Claude Code
on:
  issues:
    types: [labeled]
  issue_comment:
    types: [created]
  workflow_run:
    workflows: [CI]
    types: [completed]
jobs:
  claude:
    if: >-
      (github.event_name == 'issues' && (github.event.label.name == 'dev-ft-ready' || github.event.label.name == 'dev-ft-small')) ||
      (github.event_name == 'issue_comment' && github.event.issue.pull_request && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'workflow_run' && github.event.workflow_run.event == 'pull_request' && github.event.workflow_run.conclusion == 'failure')
    uses: lumina-w/agents/.github/workflows/dev-agent.yml@v5
    permissions:
      contents: write
      pull-requests: write
      issues: write
      packages: read
      id-token: write
      actions: read
    secrets: inherit
    with:
      docs_repo: terracore-docs
      toolchain: npm
      node_version: "20.x"
      install_command: npm ci
      verify_commands: |
        npm run lint
        npm run test
        npm run build
```

Fix mode needs the `workflow_run` trigger in the caller, listing the names of
the repo's PR check workflows (`[CI]`, or `[CI, Product CI]` when there are
more). luminaw-page has a `CI` workflow (`ci.yml` on `dev` and `stg`, not
yet on `main`), but its `claude.yml` only listens to `issues` and
`issue_comment`, so it still has no fix mode. The other seven callers have
both.

### Inputs

| Input | Required | Default | Use |
|---|---|---|---|
| `toolchain` | yes | | `python`, `npm`, `pnpm` or `none` |
| `python_version` / `python_version_file` | | | Python version, or a file such as `.python-version` (used when `python_version` is empty) |
| `python_cache_path` | | | Requirements file used as the pip cache key |
| `node_version` / `node_version_file` | | | Node version, or a file such as `.nvmrc` (used when `node_version` is empty) |
| `install_command` | | | Installs dependencies before the agent starts (`npm ci`, `pnpm install --frozen-lockfile`, `pip install -r ...`) |
| `setup_command` | | | Extra setup after install, e.g. `pnpm exec playwright install --with-deps chromium` |
| `postgres` / `redis` | | `false` | Start PostgreSQL 16 on `localhost:5432` (`test_db`, `test_user`, `test_pass`) / Redis 7 on `localhost:6379` |
| `env_vars` | | | `KEY=value` per line for local checks. Never secrets |
| `verify_commands` | yes | | The repo's done-criteria commands from its `CLAUDE.md`, one per line. The only checks the agent may run |
| `extra_allowed_tools` | | | Extra Claude Code permission rules, one per line (`Bash(npm run format)`) |
| `context_files` | | | Repo docs to read besides `CLAUDE.md` and `AGENTS.md` |
| `docs_repo` | | | The project's docs repo (`terracore-docs`, `okroot-docs`, `luminaw-docs`), read-only context |
| `docs_path` | | | Folder of the same repo with the product docs (`docs` in a product monorepo). Use it instead of `docs_repo`, never both |
| `standards_repo` / `standards_ref` | | `engineering-standards` / `main` | Engineering standards read before every run, starting with `docs/claude-instructions.md` (how the owner works). Cloned read-only with `DOCS_SOURCES_READ_TOKEN` when set, anonymously otherwise. Empty `standards_repo` skips it. The QA agent takes the same inputs |
| `checkpoint_file` | | `.claude/CHECKPOINT.md` | Checkpoint the workflow commits to each PR |
| `base_branch` | | `dev` | Branch the agent starts from and opens PRs against |
| `model` / `small_model` | | `opus` / `sonnet` | Model for full runs, and for `dev-ft-small` and iterate |
| `max_turns` / `small_max_turns` | | `80` / `40` | Turn limit per size |
| `max_fix_rounds` | | `2` | Maximum fix rounds per PR |
| `timeout_minutes` | | `30` | Job time limit |
| `runner-label` | | `''` | Runner label, see [Runner selection](#runner-selection-runner-label). Empty runs on `ubuntu-latest` |

### Callers today

| Repo | Toolchain | Verification (`verify_commands`) | Docs repo |
|---|---|---|---|
| terracore-back | Python 3.14 | ruff, black, `make test`, `make check`, `makemigrations --check` | terracore-docs |
| terracore-front | npm, Node 20.x | format:check, lint, type-check, test, build | terracore-docs |
| terracore-page | pnpm, `.nvmrc` | format:check, lint, typecheck, test, build | terracore-docs |
| okroot-back | Python 3.12 | `make lint`, `ruff format --check`, `make test`, `makemigrations --check` | okroot-docs |
| okroot-front | pnpm, Node 20 | typecheck, lint, test, build | okroot-docs |
| okroot-page | npm, Node 22 | lint, build | okroot-docs |
| blog-w | npm, Node 20 | lint, build | luminaw-docs |
| luminaw-page | npm, `.nvmrc` | format:check, build | luminaw-docs |
| luminaw-os-back | Python, `.python-version` | check, `makemigrations --check`, test | |
| luminaw-os-front | pnpm, Node 24 | format:check, lint, typecheck, test, build | |
| mikairo-back | Python 3.12, PostgreSQL, Redis | pytest, ruff, black, mypy, check, `makemigrations --check` | mikairo-docs |
| mikairo-front | pnpm, `.nvmrc`, Playwright | api:check, lint, format:check, typecheck, test, build, test:e2e | mikairo-docs |
| mikairo-page | pnpm, `.nvmrc`, Playwright | typecheck, lint, format:check, test, build, test:e2e | mikairo-docs |

### Trying it

1. Open a small issue in a repo that calls it and add the `dev-ft-small` label.
2. Follow the run in the repo's Actions tab (job `claude / agent`).
3. The PR must arrive with the `dev-agent` label, the updated checkpoint and
   only the checks it actually ran marked as done.
<!-- dev-agent:end -->

## Other workflows

<!-- docs-sync:start -->
### `docs-sync.yml`

Keeps the internal docs of each Lúmina W project current from the `dev`
branch of the project's source repos. The docs live in `luminaw-os-back`
(`docs/lumina-w/`, `docs/products/<product>/`) since 2026-12-04; before that
each project had a `lumina-w/<project>-docs` repo, now public user guides.

Each project has a `docs-sync.config.yml` in its docs folder that lists the
source repos, the managed and protected docs, the weekday of the full audit
and, since `v5.0.0`, `docs.dir`: the folder that holds the docs (default the
repo root, the old layout). The caller passes it as `config_path`. Everything
the sync reads or writes is relative to that folder: the dated docs, the
state in `<dir>/.docs-sync/` and the report. One repo can host several
projects with one job each; the PR branch and title carry the project slug
(`docs/daily-sync-<project>-<date>-<run>`) so parallel jobs do not collide.
In luminaw-os-back the jobs are staggered an hour apart, because `dev`
requires branches to be up to date and a second PR would wait for the first.

| Case | What happens | Model |
|---|---|---|
| No new commits | Nothing runs | |
| Dependency bumps only (Dependabot, lockfiles) | No Claude. Script updates `changelog` (one row per repo with the count of bumps) and `checkpoint` | |
| Code commits | Script builds `changelog` (from `git log`) and `checkpoint` (from each repo's `.claude/CHECKPOINT.md`). Claude gets `_changes.md` with the diff and updates only the affected docs | `sonnet`, 70 turns |
| Full audit: `full_audit_weekday` (Sunday in all three configs), first sync of a repo, or `force: true` | Claude reviews every managed doc | `opus`, 150 turns |

- The `opus` and `sonnet` aliases resolve to the latest model that
  `CLAUDE_CODE_OAUTH_TOKEN` can use.
- The incremental limit was 40 turns until v4.6.0. The scheduled run of
  luminaw-docs on 2026-09-24 needed 53 and failed, so it is 70 now.
- Optional inputs `model` and `max_turns` override both modes. `auto_merge`
  (`true`), `config_path` (`docs-sync.config.yml`) and `runner-label` (empty,
  `ubuntu-latest`) are also inputs.
- Report: `<dir>/.docs-sync/last-report.md` is written by Claude, followed by a
  section written by the script. Each run starts without the previous report.
  If Claude runs but writes none, the script says so, instead of reporting
  "no changes that need Claude" next to the docs assigned to Claude. The sync
  of 2026-09-23 in luminaw-docs produced that contradiction before v4.6.0.
- Manual edits: the docs are also edited by hand, so Claude keeps text the
  code does not contradict, never changes a `[DECISIÓN]` line, a price, an
  editorial rule, the positioning, authorized claims or objections, and marks
  a conflict with the code as `[PENDIENTE]` instead of fixing it. Types in
  `docs.bounded` (for example `commercial`) are managed, but Claude may only
  change what depends on the code there: features per plan, limits, verified
  URLs and contradictions between code and offer.
- Guards: only `.md` files directly in `docs.dir` and its `.docs-sync/`
  report may change, so in a code repo nothing outside the folder can; Claude
  cannot touch `changelog`, `checkpoint` or protected docs; one current file
  per managed doc type (other dated files in the folder are left alone).
- Publishing: a PR against `base_branch` (default `dev`, so the sync follows
  `dev -> stg -> main` like any other change) with auto-merge, or a direct push
  to that branch if the organization does not let Actions open PRs. The sync
  also reads its state (`<dir>/.docs-sync/state.json`) from `base_branch`; a
  project's first sync starts without one. Before
  v4.15.0 it always targeted `main`, which `validate-pr-base` rejects.
- No Google Drive mirror (removed on 2026-09-23): the docs live only in
  GitHub.
- The `lumina-w` project (`docs/lumina-w/` in luminaw-os-back) also reads
  this repo (`agents`, branch `main`) as a source.
<!-- docs-sync:end -->

### `shared-claude-code-review.yml`

Origin: `claude-code-review.yml` (okroot-*, blog-w, luminaw-page). Runs the
`code-review` plugin, which posts inline comments on the PR. A newer push to
the same ref cancels the review in progress. PRs opened by the allowed
agent Apps get the full review when their branch is in the same repository;
a fork PR keeps the action's restriction on commands that run code.

- Caller trigger: `pull_request: types: [opened, synchronize, ready_for_review, reopened]`
- Permissions: `contents: read`, `pull-requests: read`, `issues: read`, `id-token: write`
- Secrets: `CLAUDE_CODE_OAUTH_TOKEN` (required)

| Input | Type | Default | Use |
|---|---|---|---|
| `runner-label` | string | `''` | Runner label |
| `model` | string | `''` | Passed as `--model` (`claude-sonnet-5`, `sonnet`). Empty uses the action's default |
| `timeout-minutes` | number | `15` | Job time limit |

## Versioning

Callers always point to the major tag (`@v5`), never to `main`. Releases are
automatic: every PR into `main` gets auto-merge armed (`automerge.yml`), and
every merge into `main` runs `release.yml`, which calls engineering-standards'
`shared-release-main-only.yml`. It reads the titles of the PRs merged since
the last `vN.Y.Z` tag, creates the next immutable tag and its GitHub release,
and moves the major tag to it, the same scheme as GitHub's official actions.
Nobody tags by hand. The PR title decides the increment:

| PR title | Examples | Release | Callers |
|---|---|---|---|
| `fix`, `perf` | A bug fix | `vN.Y.(Z+1)`, `vN` moves | No change |
| `feat` | A new optional input or secret, a new workflow | `vN.(Y+1).0`, `vN` moves | No change |
| `!` after the type, or `BREAKING CHANGE:` in the PR body | A new required input or secret, renaming or removing an input or a workflow, a changed check name callers depend on | `v(N+1).0.0` and a new `vN+1` | A PR in each caller to move to the new major |
| Anything else (`docs`, `ci`, `refactor`, `chore`, ...) | Docs-only changes | None; rides with the next release | No change |

**`v4` is frozen at `v4.21.0`.** The move to engineering-standards removed
workflows that callers still use, which is a breaking change: moving `v4`
past `v4.21.0` would break every caller that has not migrated. So the first
release after the move is `v5.0.0`, with a new `v5` tag, and each caller of
the AI workflows moves from `@v4` to `@v5` in its own PR, ideally the same PR
that moves its other callers to engineering-standards. Until a repo moves,
it keeps running the AI workflows as of `v4.21.0`.

Rollback: move the major tag back to the previous `vN.Y.Z` by hand.

Tags: `v4.0.0` to `v4.21.0` (manual), with `v4` frozen on `v4.21.0`;
`v5.0.0` onward are created by `release.yml`, with `v5` on the latest. The
older majors `v2` and `v3` still exist; no caller in the organization uses
them.

The full procedure is in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Contributing

See [`CONTRIBUTING.md`](/CONTRIBUTING.md).

## Security

Report vulnerabilities privately, as [`SECURITY.md`](/SECURITY.md) says.

## License

MIT, see [`LICENSE`](/LICENSE).
