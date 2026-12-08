# CI/CD Security — remediation log

Mapped to the **OWASP Top 10 CI/CD Security Risks**.

## CICD-SEC-1 — Insufficient Flow Control Mechanisms

Goal: no single identity can ship code/artifacts to production without an
independent review or approval.

| # | Control | Where | Status |
|---|---------|-------|--------|
| 1 | Require a pull request + 1 approval before merge to `main` | Branch ruleset | ☐ |
| 2 | Require review from someone other than the author | Branch ruleset | ☐ |
| 3 | Dismiss stale approvals when new commits are pushed | Branch ruleset | ☐ |
| 4 | Require Code Owner review (`.github/CODEOWNERS`) | Branch ruleset | ☑ file added |
| 5 | Require status checks to pass | Branch ruleset | ☐ |
| 6 | Block force pushes and branch deletion | Branch ruleset | ☐ |
| 7 | Enforce the ruleset for admins too (no bypass) | Branch ruleset | ☐ |
| 8 | Require signed commits | Branch ruleset | ☐ |
| 9 | Gate deploy on a protected `github-pages` environment w/ required reviewers | Environment | ☑ workflow added |

Items marked ☐ are configured in the GitHub UI / API — see the project notes.
