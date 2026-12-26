# ADR 0020: Linters in the Hook and a Checks Workflow

* **Status:** Accepted
* **Date:** 2026-12-25

## Context

[ADR 0016](./0016-secret-scanning-with-git-hooks.md) put `gitleaks` and `yamllint` in the `pre-commit` hook.
`ansible-lint` and `markdownlint-cli2` were only documented: the Markdown had 298 findings. Hooks are not cloned
automatically either, so nothing checked a commit from a checkout without them.

## Decision

* The `pre-commit` hook runs `ansible-lint` (profile `production`, `.ansible-lint`) and `markdownlint-cli2` as well, and
  refuses to run when one of them is missing. `.ansible-lint` was git-ignored; it is tracked now.
* A workflow, `.github/workflows/checks.yml`, repeats the checks on a clean machine: `gitleaks` and `trufflehog` over the
  whole history, `actionlint`, `markdownlint-cli2`, `yamllint`, `ansible-lint` and `ansible-playbook --syntax-check` on
  every playbook. It runs on every push, on a pull request and by hand.
* The workflow only reads (`contents: read`), gets no secrets, executes no playbook and has a time limit per job. The
  versions of the tools and actions are pinned and equal to those on the control machine.
* A second workflow, `.github/workflows/codeql.yml`, runs CodeQL on the JavaScript, the Python and the workflows. It is
  free for a public repository with an open source licence, and it may write only its findings (`security-events:
  write`).

## Consequences

* **Positive:** a commit that does not lint cannot be made, and a checkout without the hooks, or a commit made with
  `--no-verify`, is found on GitHub.
* **Negative:** a commit takes about a minute, because `ansible-lint` reads the whole repository, and the pinned versions
  have to be raised by hand.
