# CLAUDE.md: agents

@AGENTS.md

@.agents/agent-standard.md

### Critical

- Every merge into `main` releases and can move the `v5` tag that every
  caller pins, so a bad merge breaks CI in all of them at once. Get the PR
  title type and `!` right ([`CONTRIBUTING.md`](/CONTRIBUTING.md#releasing)).
- `v4` stays at `v4.21.0`: callers still use workflows that only exist up to
  that release ([`AGENTS.md`](/AGENTS.md#working-on-this-repo)).
- Untrusted values (PR titles, labels, comments, branch names) go through
  `env:`, never into a `run:` script; they run with the callers' secrets
  ([`AGENTS.md`](/AGENTS.md#working-on-this-repo)).
- Never print a secret or weaken the dev agent's denied tools
  ([`AGENTS.md`](/AGENTS.md#tools-it-may-use)).
