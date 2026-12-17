# Sharpe Climb Desk Round: 17 December 2026 Entry

[![Make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![Rank](https://make.fun/badge/desk-sharpe-climb-20261217/Jhoni1098/desk-sharpe-climb-20261217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![Reward](https://make.fun/badge/desk-sharpe-climb-20261217/Jhoni1098/desk-sharpe-climb-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

Entry for the 17 December 2026 round of the sharpe-climb campaign on make.fun. Per the kit rules the entry
carries no work: it is a single `DESK.json` naming the campaign, beside this README and its `LICENSE`. Points
come from changes to the campaign's shared trading strategy (`strategy/` in the campaign repository, eight
symbols on hourly bars, net of fees, slippage and price impact) that the desk credits during the 168-hour
round, each checked by a paired Sharpe-ratio test against the campaign head on simulated market paths.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file, a
README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to
the desk, never the entry.

## Run

Join the round through the desk (this sends the one-file entry through make.fun's ordinary submit path):

```sh
makefun desk join --campaign sharpe-climb
```

Then read the campaign repository's `DESIGN.md` and the head's `strategy/`, and send strategy changes to the
desk while the round is open:

```sh
makefun desk next --campaign sharpe-climb
```
