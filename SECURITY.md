# Security Policy

Detect Project runs inside your workflows with access to your checked-out code, so security reports are handled ahead of other work.

## Supported versions

Security fixes are released for the latest version of the current major line. Reference the floating major tag (`emilgruzalski/detect-project@v1`) to receive them automatically, or pin a full commit SHA and update it with Dependabot.

| Version | Supported |
| --- | --- |
| `v1` (latest `1.x` release) | :white_check_mark: |
| Older `1.x` tags | :x: — update to the latest release |

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests or discussions.**

Report them privately through GitHub's [private vulnerability reporting](https://github.com/emilgruzalski/detect-project/security/advisories/new) (*Security* tab → *Report a vulnerability*). Only the maintainer can see the report.

Please include as much of the following as you can, to help us understand the nature and scope of the issue:

- Type of issue (for example command or output injection from crafted manifest files, path traversal outside the workspace, leaking environment variables or secrets into outputs or logs, a vulnerable bundled dependency)
- Affected version or commit
- Full paths of the source files related to the issue, or the location of the affected code (tag, branch, commit or direct URL)
- The workflow and repository layout needed to reproduce the issue — **never** include real secrets
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code, if possible
- Impact of the issue, including how an attacker might exploit it (for example through a pull request from a fork)

## What to expect

This project is maintained by one person in their spare time, so these are goals rather than guarantees:

- An acknowledgement of your report within **5 business days**.
- An initial assessment, and a fix timeline for confirmed issues, within **14 days**.
- Fixes are released as a patch version, the `v1` tag is moved to it, and the fix is published with a `Security` entry in the [CHANGELOG](CHANGELOG.md) and a [GitHub Security Advisory](https://github.com/emilgruzalski/detect-project/security/advisories). With your permission, you will be credited in the advisory.

Please keep the report confidential until a fix is released or 90 days have passed, whichever comes first, and do not test against repositories you do not own.

## Scope

In scope: the code in this repository, including the bundled `dist/index.js`.

Out of scope — please report these upstream:

- Vulnerabilities in GitHub Actions itself or the runner: report to the [GitHub Security Bug Bounty](https://bounty.github.com/).
- Vulnerabilities in dependencies that are not reachable from this action: report them to the dependency. A pull request bumping the dependency is welcome.

## Using the action safely

- The action only reads files and runs `git describe`; it does not execute the project's build scripts or install anything. `install-command` is a string for **your** workflow to run — running it in a `pull_request_target` workflow on untrusted code executes that code with your secrets.
- Outputs such as `name` and `version` come from files in the repository. Pass them to shell steps through `env:` instead of interpolating `${{ steps.project.outputs.* }}` directly into `run:` scripts, as recommended in GitHub's [security hardening guide](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#understanding-the-risk-of-script-injections).
- For the strongest supply-chain guarantees, pin the action to a full commit SHA.
