# Contributing to cleanroom

Thanks for helping make untrusted-repository evaluation safer.

## Ground rules

- Never commit secrets, tokens, private repository contents, or live
  malicious samples. Test fixtures must be benign and clearly labelled.
- Changes to sandboxing, secret scrubbing, fetching, or wipe-on-exit
  behaviour need tests that demonstrate the boundary still holds.
- Keep changes scoped to one concern and update documentation where
  behaviour changes.

## Workflow

1. Open an issue first for anything larger than a small fix, so the
   approach can be agreed before code is written.
2. Fork, branch, and make your change with tests.
3. Make sure CI passes — the test suite and checks must be green.
4. Open a pull request using the template and describe how you verified
   the safety properties your change touches.

## Reporting problems

Bugs and feature requests go through the structured issue templates.
Security vulnerabilities go through private reporting only — see
[SECURITY.md](SECURITY.md).
