# Maintaining cleanroom

cleanroom lets you paste a GitHub repository link, get a risk report,
run the code in a disposable sandbox with scrubbed secrets, and wipe it
on exit. This document describes how the project is maintained.

## Maintainer

- Primary maintainer: [@amanvicky](https://github.com/amanvicky)
- Security reports: private vulnerability reporting only — see
  [SECURITY.md](SECURITY.md).
- General help: see [SUPPORT.md](SUPPORT.md).

## Triage

Bugs and feature requests arrive through structured issue templates.
Triage is best-effort: issues are reproduced where possible, labelled,
and either scheduled, answered, or closed with a reason. Reports that
include secrets or live malicious samples will be edited or closed for
safety.

## Pull requests

- CI must pass before merge.
- Sandbox, scrubbing, fetching, or wipe-on-exit changes need tests
  proving the boundary still holds.
- No change may weaken isolation defaults for convenience.

## Dependencies

Dependabot checks GitHub Actions and Python dependencies weekly. Patch
and minor updates with green CI are merged after review; major updates
are evaluated individually and deferred if CI fails or behaviour changes
need investigation.

## Priorities

1. Sandbox isolation and secret-scrubbing correctness.
2. Risk-report accuracy — fewer false reassurances.
3. Safe handling of hostile repository layouts and URLs.
4. Documentation and test coverage.
