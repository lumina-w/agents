# Security policy: agents

## Contents

<!-- toc -->
- [Reporting a vulnerability](#reporting-a-vulnerability)
- [Scope](#scope)
- [Supported versions](#supported-versions)
- [What to expect](#what-to-expect)
- [Safe harbor](#safe-harbor)
<!-- tocstop -->

## Reporting a vulnerability

Report it privately through
[GitHub private vulnerability reporting](https://github.com/lumina-w/agents/security/advisories/new).
Do not open a public issue, pull request or discussion about it.

Include what is affected, how to reproduce it and what an attacker could do
with it. A working proof of concept helps; keep it to what is needed to show
the problem.

## Scope

In scope:

- The code on the default branch of this repository.
- The reusable workflows released from it (`dev-agent.yml`, `qa-agent.yml`,
  `docs-sync.yml`, `shared-claude-code-review.yml`) as they run in a caller
  pinned to a released tag: for example a prompt injection that gets an agent
  past its guardrails, or a path that leaks a secret into logs, comments or
  commits.

Out of scope:

- Third-party services and libraries (report those to their maintainers),
  including `anthropics/claude-code-action` and GitHub Actions itself.
- Social engineering, physical attacks and denial of service.
- Output of automated scanners without a working proof.
- Misconfiguration in a caller repository that this repository's docs warn
  against (report it to that repository instead).

## Supported versions

The latest minor version of each supported major version receives security
fixes. Today that is `v5`; `v4` is frozen at `v4.21.0` and only receives
fixes cut by hand, as [`CONTRIBUTING.md`](/CONTRIBUTING.md#releasing)
describes.

## What to expect

- Acknowledgement within 3 business days.
- A first assessment, with severity and next steps, within 10 business days.
- Fixes within the vulnerability targets of the Lúmina W Engineering
  Standard, and a note in the advisory once released.

Days and times are in Colombia time (`America/Bogota`, UTC-5).

## Safe harbor

Good-faith research that stays within the scope above, avoids privacy
violations and service disruption, and is reported privately will not be
pursued.
