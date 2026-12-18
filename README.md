# Rego in JavaScript — desk round entry (18 December 2026)

[![make.fun competition](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![make.fun rank](https://make.fun/badge/desk-spec-rego-20261218/vickyair1/desk-spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![make.fun reward](https://make.fun/badge/desk-spec-rego-20261218/vickyair1/desk-spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

Bounty page: https://make.fun/bounty/desk-spec-rego-20261218

This repository is the entry joining the 18 December 2026 round of the
spec-rego campaign on make.fun. The whole entry is one file, `DESK.json`,
naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The entry itself carries no code. Points in this round come from leaves of
the house design for reimplementing Rego (the Open Policy Agent policy
language, reference OPA v1.23.0) in plain JavaScript that the campaign desk
credits to this account while the round is open: each leaf is built on the
campaign repository's current head, touching only that leaf's own files, and
checked on hidden cases against OPA's own outcomes, with no regression and
through a code quality gate. The first valid build of a leaf takes its
weight in points; the round pays $250 over the top 50 places by points.

Beside `DESK.json` this tree holds only this README and its `LICENSE`, as
the round's rules require; the work itself goes to the desk, never here.

Round window: opens 18 December 2026 12:00 UTC, deadline 25 December 2026
12:00 UTC, then a 6-hour final re-checks every credit. Joining at the open
matters twice: only leaves credited from submissions received inside the
window count, and an exact tie on points goes to the account that reached
its points first. At the open, waves 1 and 2 of the design are posted and
every posted leaf has already landed, so the points race in this round is
for the first leaves of waves 3 and 4 when the house posts them — each one
built fresh on the then-current head and sent to the desk as soon as it
passes the public examples locally.
