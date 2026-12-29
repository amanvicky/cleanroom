# Security Policy

cleanroom exists to evaluate untrusted repositories safely, so security
reports about cleanroom itself are taken seriously.

## Reporting a vulnerability

Please report vulnerabilities privately using GitHub's private
vulnerability reporting for this repository (Security tab → Report a
vulnerability). Do not open a public issue for a suspected vulnerability,
and never attach live malware, credentials, tokens, or private repository
contents to any report.

Useful reports include:

- The cleanroom version or commit you tested.
- A minimal, harmless proof of concept (for example, a benign repository
  layout that triggers the issue) rather than a weaponised sample.
- What boundary you expected cleanroom to hold — secret scrubbing, sandbox
  isolation, network restrictions, or wipe-on-exit — and what happened
  instead.

## Supported versions

Security fixes are applied to the latest code on the default branch.
Older snapshots do not receive separate backports.

## Scope

In scope: sandbox escape, secret leakage from the host environment,
failure to wipe ephemeral state, SSRF or unsafe fetching of repository
URLs, and risk-report logic that can be trivially spoofed by a malicious
repository.

Out of scope: the safety of third-party repositories you choose to
inspect, and issues that require already having code execution on the
host outside cleanroom.
