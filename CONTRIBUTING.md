# Contributing to Agent Recovery Bench

## Choose and claim one task

Read the [guide](docs/GUIDE.md) and [issue-picking guidance](README.md#pick-a-github-issue).
Choose a ready issue, check its assignee, recent comments, linked PRs and
[open pull requests](https://github.com/ankitgoelcmu/agent-recovery-bench/pulls).
Comment on the issue with your proposed scope, synthetic reproducer, expected
outcome and test command; wait for the maintainer to confirm the claim if
ownership is unclear. Do not start a competing or on-hold task.

Discuss the design first if a change affects scoring, case inventories,
verdict rules, evidence formats, compatibility or safety controls. Keep the
240 scored cases, 51 Lab cases and mandatory safety floor unchanged during
Stage 2. For a new gallery example, follow the
[Recovery Lab contribution guide](arb_recovery_lab/CONTRIBUTING.md).

## Verify from a clean checkout

Use Python 3.12 or later with SQLite. No package installation, credentials,
telemetry or live model calls are needed for the core check. From the
checkout root, run:

```sh
python3.12 scripts/check.py
```

The runner checks the required test inventory, rejects socket connections
during discovery and execution, and exits nonzero for failures or incomplete
discovery. It allows optional integration skips; report their actual reasons.
For zero-skip verification, install the pinned optional LangGraph and
OpenTelemetry dependencies using [the testing guide](docs/TESTING.md#optional-langgraph)
before running `python scripts/check.py --full` in that environment.
Dependency installation may need a cache or package index; run the checks
offline afterward. Follow the [testing guide](docs/TESTING.md) for any
additional checks relevant to your change.

## Open a focused pull request

Use a separate branch for the agreed task and keep unrelated changes out.
Use deterministic, hashable synthetic evidence and describe the expected and
actual behavior, the reproduction command, tests and any skipped checks.
Explain any compatibility or evidence impact. A missing measurement is not a
zero, and passing synthetic cases is not a production-safety or compliance
claim.

For a defect, use the [synthetic reproduction template](.github/ISSUE_TEMPLATE/reproduction.md);
for a recovery case, use the [case proposal template](.github/ISSUE_TEMPLATE/recovery-case.md).
Read [SUPPORT.md](SUPPORT.md) and [security and data flow](docs/SECURITY_AND_DATA_FLOW.md)
before sharing results. Keep credentials, customer data, private traces,
raw logs and internal paths out of public issues and PRs. For suspected
exposure or security issues, use the organization's private security incident
channel described in SUPPORT.md, not a public issue.
