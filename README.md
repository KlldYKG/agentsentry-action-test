# agentsentry-action-test

Independent third-party verification repository for the **AgentSentry GitHub
Action** (`KlldYKG/agentsentry-cli@v0.2.1`).

This repo exists to prove that the published composite action works from a
repository that does not contain the action's own source code, on both
`ubuntu-latest` and `windows-latest`.

## What it contains

| Path | Purpose |
|---|---|
| `demo/` | Deliberately insecure fixture (fictional credentials only) — the action must **fail (exit 1)** here with findings ≥ 1 and a written JSON report |
| `clean/` | Harmless fixture — the action must **pass (exit 0)** with findings = 0 |

Every credential in this repository is **fictional and invalid** (AWS docs
canonical example, obviously sequential tokens). They are committed on
purpose so the failure path of the action can be exercised end-to-end.

## Workflow assertions

`.github/workflows/agentsentry.yml` runs two matrix jobs (ubuntu + windows):

1. `demo-scan-expect-fail` — scan `demo/` with default `fail-on: high`;
   asserts the step **outcome = failure**, `findings >= 1`, and that the
   JSON report parses with ≥ 1 finding.
2. `clean-scan-expect-pass` — scan `clean/`; asserts **exit 0**, `findings == 0`.

A green run therefore verifies: action resolution at a version tag, pip
install from the action path, JSON report output, findings output variable,
exit-code semantics, and Windows runner path handling — all in one shot.
