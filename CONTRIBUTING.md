# Contributing to agents

Every reusable workflow in this repo is an AI agent workflow that runs inside
the organization's repos through the major tag. Every merge into `main` can
move that tag automatically, which changes CI for all callers at once, so
changes follow the steps below. `automerge.yml` and `release.yml` are this
repo's own callers of engineering-standards workflows, not workflows for
other repos.

The shared CI/CD and flow workflows (`shared-*.yml` except
`shared-claude-code-review.yml`, `automerge-dev.yml`,
`delete-merged-branches.yml`, `repo-sync.yml`, `start-postgres`) moved to
`lumina-w/engineering-standards` on 2026-12-05; change them there. `v4` is
frozen at `v4.21.0` until their callers migrate (see "Releasing").

## Contents

<!-- toc -->
- [Branches and commits](#branches-and-commits)
  - [Branch names](#branch-names)
  - [Commit messages](#commit-messages)
- [Workflow](#workflow)
- [Testing a change before release](#testing-a-change-before-release)
- [Releasing](#releasing)
- [Secrets](#secrets)
- [Who reads this repo](#who-reads-this-repo)
<!-- tocstop -->

## Branches and commits

The values below come from `rules/flow.json` (`branch_naming`) and
`rules/commit-format.env` in `lumina-w/engineering-standards`, which the hooks
and CI enforce. A test there keeps this table identical to them.

### Branch names

Format: `<type>/<short-kebab-case-description>`, or
`<type>/<TICKET-123>-<description>` with a ticket.

| Type | Use it for |
|---|---|
| `feature` | A new capability (`feat` is accepted too) |
| `fix` | A bug fix |
| `chore` | Maintenance with no behaviour change |
| `refactor` | Restructuring code without changing behaviour |
| `docs` | Documentation only |
| `test` | Tests only |
| `security` | A security fix or hardening |

- One task, one branch, one pull request.
- Never a `claude/` prefix or any tool's auto-generated name.
- Exempt: `renovate/*` and `dependabot/*`, opened by bots.

### Commit messages

Format: `<type>(<scope>): <imperative description>`

| Rule | Value |
|---|---|
| Scope | Mandatory, from the list below |
| Header length | 72 characters at most (a trailing ` (#<number>)` does not count) |
| Description | Imperative, lowercase after `: `, no trailing period, no em dash |
| Body | Optional: why the change exists, not what the diff does |
| Breaking change | `!` after the scope and a `BREAKING CHANGE:` footer |

| Type | Use it for |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting with no logic change |
| `refactor` | Code change that neither fixes nor adds |
| `perf` | A performance improvement |
| `test` | Adding or fixing tests |
| `build` | Build system, packaging or dependency tooling |
| `ci` | CI configuration and workflows |
| `chore` | Maintenance that fits no other type |
| `revert` | Reverting an earlier commit |

| Scope | Area |
|---|---|
| `api` | API endpoints and contracts |
| `ui` | User interface |
| `db` | Database, models and migrations |
| `auth` | Authentication and authorization |
| `ci` | CI pipelines |
| `deploy` | Deployment and infrastructure |
| `docs` | Documentation |
| `config` | Configuration and rules |
| `tests` | Test suites and fixtures |
| `security` | Security controls |
| `deps` | Dependencies |
| `core` | Core domain logic |
| `seo` | Search engine optimization |
| `a11y` | Accessibility |
| `billing` | Billing and payments |
| `release` | Versions and releases |

Examples: `feat(auth): add password reset endpoint`,
`fix(ui): keep the toast above open dialogs`.

The pull request title uses the same format; it becomes the merge commit's
message.

## Workflow

1. Branch from `main`, named as in [Branch names](#branch-names).
2. Make the change. Keep the conventions of the existing workflows:
   - `on: workflow_call` only; triggers belong to the callers (the repo's
     own `automerge.yml` and `release.yml` are the exception).
   - `permissions: {}` at the workflow level, minimal permissions per job.
   - Untrusted values (PR titles, labels, comments, branch names) go through
     `env:`, never straight into a `run:` script.
   - Third-party actions pinned to a major tag or a commit SHA.
   - Every workflow with a job that can run on a self-hosted runner accepts
     `runner-label` with the same `runs-on` expression as engineering-standards
     (empty, a label, or a JSON array of labels).
   - Comments, step names and docs in English. No em dashes.
3. Update `README.md` in the same PR when inputs, secrets, triggers, checks
   or behavior change, and `AGENTS.md` when the dev agent changes. Keep the
   "Who calls what" table true.
4. Commit and title the PR as `<type>(<scope>): <description>` (scope `ci`
   for workflows, `docs` for documentation), 72 characters max. The PR title
   decides the release (below): get the type and the `!` right.
5. Open a PR against `main`. Never push to `main`. `automerge.yml` arms
   auto-merge; it merges once the required checks pass.
6. The merge releases it (below). Check the `Release` run on `main`.

## Testing a change before release

CI here is CodeQL only, and a reusable workflow only runs when a caller
calls it. Before the PR merges (the merge releases it):

1. Lint the YAML with the commands in
   [`AGENTS.md`, Commands](/AGENTS.md#commands).
2. Run it from a real caller without touching the major tag: on a throwaway branch of
   a consumer repo, point the caller at the branch or commit of this PR
   (`uses: lumina-w/agents/.github/workflows/<file>.yml@<branch-or-sha>`),
   trigger it, and check the result and the check names. Do not merge that
   caller change.
3. For a change to a check name, list the branch protection rules that
   require it in each consumer; they must be updated together with the tag.

Write what you ran and what you saw in the PR's test plan, and what you could
not run under "Not verified".

## Releasing

Callers pin the major tag. Each release gets an immutable `vN.Y.Z` tag and
moves `vN` to the same commit, like GitHub's official actions. Releases are
automatic: every merge into `main` runs `release.yml`, which calls
engineering-standards' `shared-release-main-only.yml`. It reads the titles of
the PRs merged since the last `vN.Y.Z` tag, creates the next tag and its
GitHub release, and moves `vN`. Nobody tags by hand.

| PR title | Examples | Release |
|---|---|---|
| `fix`, `perf` | A bug fix, removing a step | `vN.Y.(Z+1)`, `vN` moves |
| `feat` | A new optional input or secret, a new workflow | `vN.(Y+1).0`, `vN` moves |
| `!` after the type, or `BREAKING CHANGE:` in the body | A new required input or secret, renaming or removing an input or a workflow, a changed check name callers depend on | `v(N+1).0.0` and a new `vN+1`; a PR in each caller to move to it |
| Anything else (`docs`, `ci`, `refactor`, `chore`, ...) | Docs-only merges | None; rides with the next release |

**`v4` is frozen at `v4.21.0`.** Removing the workflows that moved to
engineering-standards is a breaking change for the callers that still use
them, so `v4` never moves past `v4.21.0`, and the first release after the
move is `v5.0.0` with a new `v5`. An urgent fix for a `v4` caller is cut by
hand from `v4.21.0` on a branch, tagged `v4.21.Z`, and `v4` moves to it; land
the same fix on `main`.

- Tags `vN.Y.Z` are never moved or deleted.
- Rollback, by hand: move `vN` back to the previous `vN.Y.Z`
  (`git tag -f vN vN.Y.Z` and `git push -f origin vN`).
- If a release run fails, fix the cause and rerun the `Release` run of that
  merge commit; it skips a commit that already has a version tag.

Tags: `v4.0.0` through `v4.21.0` (manual); `v4` points to `v4.21.0`.
`v5.0.0` onward are created by `release.yml`. `v2` and `v3` still exist and
have no callers in the organization.

## Secrets

Workflows read organization secrets (`CLAUDE_CODE_OAUTH_TOKEN`,
`DOCS_SOURCES_READ_TOKEN`, `PROMOTE_TOKEN`) or secrets the caller passes
(`NPM_PACKAGES_TOKEN`). A new required secret is a breaking change. Declare every
secret under `on.workflow_call.secrets` with `required` set, and never print
one: check its presence as the existing workflows do (a step that writes
`present=true|false` to `$GITHUB_OUTPUT`).

## Who reads this repo

Besides the callers, the `lumina-w` docs sync (`docs/lumina-w/` in
`luminaw-os-back`) lists `agents` (branch `main`) as a source, so the README
and `AGENTS.md` on `main` feed the organization's internal docs.
