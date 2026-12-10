# DynShaper - A retrospective (re)view

A retrospective view of this code base, written about 2005-2006, alongside the diploma thesis it implements: *Using Case-based Reasoning to Control Traffic Consumption* (TU Chemnitz, January 2007).

## What it was

DynShaper was a dynamic traffic shaper for the Chemnitzer StudentenNetz (CSN) with about 1,900 users. The CSN's uplink had a hard monthly download quota from the university computing centre (URZ) which must not be exceeded. DynShaper shares that quota among the users. It ran in production for years, on the PostgreSQL backend, until the quota was abolished.

`Dynshaper/Evaluator/Predictive.pm` implements the thesis. `Dynshaper/Evaluator/Basic.pm` is the older average-based strategy that the thesis analyses in chapter 3.

## How it works

**User classification** (`Evaluator.pm`, hourly)
- Users are ranked by their 14-day average download.
- They are sorted into 10 groups so that each group accounts for an equal share of the traffic.
- Group rates follow a geometric progression. Group 10 is sized so that running at full speed all month uses exactly 1/10 of the quota. Groups cannot borrow bandwidth from each other.
- In practice only the heaviest few percent of users (groups 9–10, sometimes down to 4) are below the speed at which shaping applies.

**Global control** (daily): a single bandwidth factor scales all group rates. It is kept between a minimum (12 kbit/s per user in the slowest group) and a maximum (the no-shaping cutoff).

- **`Basic`** steers the 14-day average towards *monthly quota ÷ days in month*. If the 7-day average is rising fast, it adds a cut to the power of 4. It doesn't know how much of the month's quota is left. The thesis documents its three failure modes:
  - a possible quota breach through slow creeping overuse (§3.4.1)
  - wasted quota in December (§3.4.2)
  - an overcorrection every January (§3.4.3)
- **`Predictive`**:
  - On the last day of each month it builds a day-by-day plan for the next month from the same month last year, 364 days back so weekdays line up. The plan is the average of plain linear scaling and a scaling that gives more traffic to days that were heavily throttled last year.
  - Each day it spreads yesterday's error from the plan over the next 7 days. It then divides the factor for all remaining days by the usage ratio (actual ÷ planned), raised to the power of 4 when usage was more than 10% over the plan. A damping term stops the factor from climbing too far while a backlog is being cleared.

**Execution** (`Execute.pm`): builds an HTB tree on the internal and external interfaces:
- one class per exception and per group
- one class per user inside their group
- users matched by fwmark filters, with marks computed as `person_id | manglemask`

## Did it work?

In short: yes. A hard monthly quota is a budgeting problem, and planning from last year's pattern with a daily correction against the plan was the right answer to it. It fixed what `Basic` got wrong: it knows how much of the month's quota is left, and it plans for seasonal effects such as Christmas. Penalising usage rather than people is fair and easy to explain. The equal-share group sizing confines throttling to the heaviest users.

The thesis only had three test months, one per configuration, and the first one exceeded the quota. The following years of production use settled that question.

## Gaps between thesis and code

1. **The damping trigger** (`Predictive.pm:58`, `:157`). The code fires on `$max_short > $allowed_per_day`, meaning a single day in the last seven over the daily limit. The thesis names this trigger as the cause of the January overcorrection. Its final controller (eq. 5.7) fires only when the 7-day average is above the daily limit. `$avg_short` is already loaded, so the fix is one line.
2. **The weighting when the plan has to remove traffic** (`Predictive.pm:254-255`). The code always weights by `1/factor`. When last year's traffic was above the current quota, the plan has to come down, and the days that were already heavily throttled then lose the most. The thesis (eq. 4.8/4.10) weights by `factor` in that case, and the comment in the code notes the swap is needed. It only matters in months where last year exceeded the current quota.

## Code bugs

- There are of course some. Also some things the code does are quite questionable, like passing database values directly into a root shell. But hey, it worked ;-)

## Design limits

- **The penalty lasts up to 14 days.** A user who stops downloading stays in a slow group until their 14-day average decays.
- **Absent users stay throttled.** Over holidays the slow groups hold users who aren't there, so throttling them has no effect.
- **The constants are tuned by hand.** The 1.1 threshold, the 1.01 rise threshold (`conf_dgl`), the power of 4 and the 7-day window worked for the CSN but would need re-tuning for other traffic or a different user base.

## If it were rebuilt today

- **Keep the plan built from last year's pattern.** It is the core idea and it worked. Base it on several weighted past years instead of one.
- **Per-user allowances instead of ranked groups.** Split each day's planned volume into per-user allowances. Users under their allowance run at full speed; users over it are throttled on a smooth curve. This removes the cliffs at group boundaries and handles absent users naturally, because their unused allowance goes to the people who are there.
- **A properly tuned budget controller instead of the hand-tuned constants.** Target the remaining budget spread over the remaining days, shaped by the plan. Adjust the log of the factor with a PI controller using symmetric gains, with a limit on change per day and protection against the integral term building up at the limits.
- **`cake` with per-host isolation for fairness among users active at the same moment and for low latency.** The volume mechanism then only sets each user's ceiling.
