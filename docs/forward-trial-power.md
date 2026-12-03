# What a 60-session forward trial can and cannot decide

The deployment gate requires 60 forward sessions. Use those sessions to
measure evaluation continuity, broker reconciliation, fills, fees and recovery.
A Sharpe comparison needs a paired statistical analysis with a benchmark.

The historical example below uses a cost-adjusted IT30 strategy and a matching
equal-weight buy-and-hold basket. Reproduce the descriptive results with the
strategy and benchmark `results.json` files:

```bash
python3 -I tools/qe-forward-power.py --strategy strategy.json --benchmark benchmark.json
```

## The statistical half

Measured over 2 515 aligned sessions and 2 456 overlapping 60-session
windows, with no distributional assumption — this is what the estimator
actually did on the realised series:

| | |
|---|---|
| Full-sample Sharpe, strategy | **+1.267** |
| Full-sample Sharpe, benchmark | +1.116 |
| The advantage the argument rests on | **+0.151** |
| Standard deviation of the 60-session Sharpe | **1.848** |
| Windows with negative strategy Sharpe | **19.3%** |
| Windows where the Sharpe difference has the full-sample sign | **49.6%** |

The overlapping windows describe this one historical sample. The percentage
that matches the full-sample sign measures agreement within that sample.

### On the earlier figures

The earlier analysis inverted a single Sharpe estimator's iid standard error
to get a 44-year figure. Retracted as a bound on the **difference** in Sharpe:
both Sharpes are estimated on the same sessions, and the uncertainty depends
on their covariance and time dependence. Use matched returns and a paired
time-series procedure. A forward power calculation also needs a specified
effect size, confidence level, power target, and assumptions about the joint
return process. [Ledoit and Wolf](https://www.ledoit.net/jef2008_abstract.htm)

## The operational half, and a contradiction it exposed

The gate also wanted ten completed round trips. Measured on the same
run: **291 round trips over 2 516 sessions**, or 0.116 per session.
Across 2 457 overlapping 60-session windows:

| min | p10 | median | mean | p90 | max |
|---|---|---|---|---|---|
| 3 | 4 | **7** | 7.02 | 10 | 11 |

| bar | share of windows reaching it |
|---|---|
| 3 | **100.0%** |
| 5 | 88.5% |
| 7 | 57.6% |
| 10 | **18.7%** |

So the gate held `min_forward_sessions = 60` and `round_trips >= 10` at
the same time, and that pair **refuses four operationally sound trials
out of five**. Two numbers in one file contradicting each other.

The bar is now `min_round_trips` in the policy, set to **3** — the
largest value that refuses none of the 2 457 measured windows. It is a
policy field rather than a literal in `gate.py` precisely so that
raising it is an informed choice against the table above, and
`validate_policy` refuses any bar the declared window cannot deliver at
the measured rate.

## What this means for how the trial is read

Use the forward receipt for continuity, incidents, round trips, realized cost,
and reconciliation. Interpret the trial's P&L alongside the benchmark and the
broader evidence. This example supplies no minimum duration for detecting an
edge. See the [deployment gate](deployment-gate.md).
