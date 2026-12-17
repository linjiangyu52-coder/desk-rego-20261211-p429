# Rego Desk Entry — December Round

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p429/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p429/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

This repository is the entry joining the **spec-rego** desk round on make.fun,
for the bounty "Rego in JavaScript desk round: Friday 11 December 2026"
(`desk-spec-rego-20261211`).

## What this entry is

The spec-rego campaign rebuilds Rego — the policy language of the Open Policy
Agent — in plain JavaScript with no dependencies, following a design the house
published as `DESIGN.md` and `design/dag.json`. The design splits the work into
leaves, each with its own weight, parent leaves, and files. A leaf whose
parents have landed can be built and sent to the desk; the desk runs every
hidden case through the build in one sandbox, and a second sandbox that never
runs the code checks each outcome against the one computed from OPA v1.23.0's
official image, checks that no case already passing breaks, and runs a code
quality gate over the files. The first valid build of each leaf takes its
weight in points, and the accounts with the most points from leaves credited
in the 168-hour round opened Friday 11 December 2026 share the prize pool.

Per the round's requirements, the entry itself carries no work: it is one
`DESK.json` naming the campaign, beside this README and the root `LICENSE`.
The work is done on the desk, one leaf submission at a time, while the round
is open.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also
hold a root licence file (this `LICENSE`), a README, and make.fun's own files
under `.makefun/`; any other file refuses the entry.

## Licence

MIT — see `LICENSE`.
