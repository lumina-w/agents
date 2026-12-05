# Contributing to agents

Every workflow in this repo is an AI agent workflow that runs inside the
organization's repos through the major tag. Moving the major tag changes CI
for all callers at once, so changes follow the steps below.

The shared CI/CD and flow workflows (`shared-*.yml` except
`shared-claude-code-review.yml`, `automerge-dev.yml`,
`delete-merged-branches.yml`, `repo-sync.yml`, `start-postgres`) moved to
`lumina-w/engineering-standards` on 2026-12-05; change them there. `v4` is
frozen at `v4.21.0` until their callers migrate (see "Releasing").

## Workflow

1. Branch from `main`: `<type>/<short-kebab-case-description>`.
2. Make the change. Keep the conventions of the existing workflows:
   - `on: workflow_call` only; triggers belong to the callers.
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
   for workflows, `docs` for documentation), 72 characters max.
5. Open a PR against `main`. Never push to `main`.
6. After the merge, release it (below). Until a tag moves, callers keep
   running the previous version.

## Testing a change before release

There is no CI in this repo, and a reusable workflow only runs when a caller
calls it. Before tagging:

1. Lint the YAML: `actionlint .github/workflows/<file>.yml` if available
   (it also checks expressions and shell), otherwise at least parse it
   (`python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' <file>`).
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
moves `vN` to the same commit, like GitHub's official actions.

**`v4` is frozen at `v4.21.0`.** Removing the workflows that moved to
engineering-standards is a breaking change for the callers that still use
them, so `v4` never moves past `v4.21.0`. The next release is `v5.0.0` with a
new `v5`. An urgent fix for a `v4` caller is cut from `v4.21.0` on a branch,
tagged `v4.21.Z`, and `v4` moves to it; land the same fix on `main`.

| Kind of change | Examples | Tag |
|---|---|---|
| Compatible fix | A bug fix, removing a step | `vN.Y.(Z+1)`, move `vN` |
| Compatible feature | A new optional input or secret, a new workflow | `vN.(Y+1).0`, move `vN` |
| Breaking | A new required input or secret, renaming or removing an input or a workflow, a changed check name callers depend on | `vN+1.0.0` and a new `vN+1`; a PR in each caller to move to it |

```sh
git fetch origin --tags
git switch main && git pull
git tag vN.Y.Z            # on the merge commit
git push origin vN.Y.Z
git tag -f vN vN.Y.Z      # move the major tag
git push -f origin vN
```

- Tags `vN.Y.Z` are never moved or deleted.
- Rollback: move `vN` back to the previous `vN.Y.Z` (`git tag -f vN vN.Y.Z`
  and `git push -f origin vN`).
- A docs-only merge does not change what callers run. The precedent
  (agents#9) is that it has no tag of its own and rides with the next
  release.

Current tags: `v4.0.0` through `v4.21.0`; `v4` points to `v4.21.0`. `v2` and
`v3` still exist and have no callers in the organization.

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
