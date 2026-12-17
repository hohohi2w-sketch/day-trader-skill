---
name: trader-senzone
description: >-
  Sen-Zone. Claude picks one buy level for the day on NQ/MNQ (the "sen-zone"),
  writes the rule next to it ("invalidated if it digs more than 25 pt") and
  puts it on the trader's Northtrader chart, the way the "first ever Claude to
  catch LOD" clip shows it. Ships a NorthScript indicator (Claude Sen-Zone:
  orange level, dotted invalidation line, Claude Long marker on the touch,
  "invalidiert" or "LOD erwischt" afterwards, a shaded box over the run, plus
  Gamma Flip, Put Wall, Call Wall and the prior day's VAH/VAL/POC) and a
  paper strategy (Claude Sen-Zone Long: limit buy at the zone, stop 25 points
  under it, target 50, one try a day). Use when the user says "sen-zone",
  "setz mir die Zone", "catch the LOD", "wo kaufe ich heute", "Claude level",
  "invalidated if it digs", or wants the setup from the video.
argument-hint: "[ZONE PRICE] [--inval 25] [--target 50] [--gamma-flip X] [--put-wall X] [--call-wall X]"
---

# trader-senzone

One level, one rule, decided before the open. Claude names the price where it
would buy the day's low, and the number of points past which the idea is
wrong. Then it stops talking and lets the chart decide. That is the whole
setup from the clip: price sells into the orange line, the long fills at the
line, the low holds inside the 25 points, and the day turns.

Nothing here places a live order. The strategy runs in Northtrader's
backtests and paper runners that the trader starts. Day trading loses most
people money, and one good clip does not change that.

`${CLAUDE_SKILL_DIR}` below is this skill's folder (where this SKILL.md lives).

## Files

| file | what |
| --- | --- |
| `senzone_indicator.ns` | NorthScript indicator **Claude Sen-Zone**: draws the zone, the invalidation, the markers, the run box and the dealer levels |
| `senzone_strategy.ns` | NorthScript strategy **Claude Sen-Zone Long**: limit long at the zone, `stopLoss("points", 25)`, `takeProfit("points", 50)`, `maxTradesPerDay(1)`, flat at 15:55 New York |

Both are already saved in the trader's Northtrader library under those
names. To change them, use the Northtrader NorthScript tools
(`list_northscripts`, `get_northscript`, `compile_northscript`,
`save_northscript` with the scriptId and `baseUpdatedAt`).

## Inputs

| input | default | meaning |
| --- | --- | --- |
| Quelle der Sen-Zone | Manuell | `Manuell`, `VAL Vortag`, `Tief Vortag`, `Overnight-Tief` |
| Sen-Zone Preis | 0 | the price Claude picked; 0 falls back to the source above (VAL of the prior day) |
| Invalidiert nach X Punkten | 25 | the stop: the idea is wrong once price digs this far under the zone |
| Ziel in Punkten | 50 | when the run from the zone reaches this, the indicator marks "LOD erwischt" |
| Gamma Flip / Put Wall / Call Wall | 0 (off) | options-dealer levels; Northtrader has no options data, so Claude or the trader types them in |

## How Claude picks the zone

1. Collect the levels under the current price: the prior day's VAL and low,
   the overnight low, the put wall, the gamma flip if it sits below price.
2. Pick the level where two or more of them sit within about 10 points of
   each other. Confluence is the reason. One lonely level is not a zone.
3. If nothing clusters, say so and use the prior day's VAL. Do not invent a
   reason.
4. Write the zone, the invalidation (zone minus 25) and the target (zone
   plus 50) in one line, before the open, and do not move the zone after the
   open. A level that moves after the fact is not a call.
5. Put it on the chart: set the indicator's and the strategy's
   "Sen-Zone Preis" input in Northtrader (or, with the user's yes, save the
   script again with the new default via `save_northscript`).

## What the chart shows

- Orange line: the sen-zone, with the label `sen-zone` and a price tag.
- Dotted orange line 25 points below: `invalidated if it digs more than 25 pt`.
- **Claude Long** marker on the first touch of the zone in the cash session.
- **invalidiert** (red) if a later low goes more than 25 points under it.
- **LOD erwischt ✓** (green) once price runs 50 points above the zone
  without invalidating, plus a blue shaded box from the touch to the run high.
- A table top right: zone, invalidation, status (wartet, im Trade,
  invalidiert, LOD erwischt). Alerts: "Sen-Zone berührt", "Sen-Zone invalidiert".

## Steps

1. Ask for the instrument (default MNQ, 5-minute chart) and, if the user has
   them, today's gamma flip and put/call walls.
2. Pick the zone as above and say it in one line:
   `Sen-Zone 25,625 · invalidiert unter 25,600 · Ziel 25,675`.
3. Have the user add **Claude Sen-Zone** to the chart and type the zone into
   the input, or update the default with their yes.
4. For a test, run **Claude Sen-Zone Long** in a backtest or the paper Algo
   Runner. Never in a live account without the user's own decision.
5. After the session, report what happened in one line: touched or not,
   invalidated or not, how far it ran.

## Rules

- One zone per day, long side only, decided before the open.
- The 25 points are the stop, not a suggestion. Price under it means the
  call was wrong. Say it plainly.
- A touch in the first 5 minutes counts in the indicator, but the strategy
  only takes entries from 09:35 to 15:30 New York.
- The gamma levels are only as good as the source they were copied from.
  Name the source and the time.
- Nothing promises that the zone holds. The clip shows a day it worked.

## What it never does

It never places a live order, never moves the zone after the open, never
widens the stop once a trade is on, and never claims a win before the run
has reached the target.

## Safety

- Education and tooling, not financial advice.
- Paper trading by default. Going live is the user's own decision, in their own account.
- Nothing in this skill places an order. A Northtrader strategy only trades in a backtest or a runner
  the user starts, and a live runner needs the user's explicit yes in the chat first.
- No options, margin or leverage unless the user's own config allows it and the user confirms.
