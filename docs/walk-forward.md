# Walk-forward validation

`walk_forward(base, train_window=..., test_window=...,
step_window=..., purge_bars=N?, optimize=sweep(...)?)` is the cheapest OOS
sanity-check you can run on a backtest: split the data into
rolling train / test windows, optionally pick the best parameters
on each train slice, and **only report the test-slice metrics**.

This document covers what walk-forward actually proves, how to
read the F4 ALPHA → BCKT view, and the v1 limits to be aware of.

## TL;DR

```qe
let fast = 10
let slow = 50
let base = backtest(
  data     = yahoo("SPY", "1d", "2018-01-01", "2024-12-31"),
  strategy = signal(
    entry  = cross_above(sma(close, fast), sma(close, slow)),
    exit   = cross_below(sma(close, fast), sma(close, slow)),
    symbol = "SPY",
  ),
  execution = execution(capital = 100_000),
  output    = output(results = "out/wf_spy.json"),
)

walk_forward(base,
  train_window = "365d",      # 1 year IS
  test_window  = "90d",       # 3 months OOS
  step_window  = "90d",       # walk by 3 months → non-overlapping
  optimize     = sweep(base,
    axes = [axis("fast", values = [5, 10, 15, 20]),
            axis("slow", values = [50, 100, 150, 200])],
    metric = "sharpe",
  ),
)
```

Result on F4 ALPHA → BCKT:

- **Main equity panel** shows the OOS-only stitched curve with
  vertical grey rules at every test-window boundary, badge
  `· OOS · N windows · optimized|fixed`.
- **Right panel** is `WALK-FORWARD · IS vs OOS`: per-window
  table of IS Sharpe / OOS Sharpe / Δ / OOS Return / chosen
  params. A sweep-optimized run also carries the selected value
  of each axis per window — the "param drift" read: an axis that
  jumps around is an optimizer picking noise.

## Fixed-parameter rolling validation

`optimize` is optional. Omit it and walk-forward becomes a much
simpler tool: run the *same* fixed parameters on every test slice
and report stitched OOS metrics. No optimizer, no param drift to
read, no IS-vs-OOS Sharpe gap (because there's no IS pick).

```qe
let base = backtest(
  data     = yahoo("SPY", "1d", "2018-01-01", "2024-12-31"),
  strategy = signal(
    entry  = cross_above(sma(close, 10), sma(close, 50)),
    exit   = cross_below(sma(close, 10), sma(close, 50)),
    symbol = "SPY",
  ),
  execution = execution(capital = 100_000),
  output    = output(results = "out/wf_fixed.json"),
)

walk_forward(base,
  train_window = "365d",
  test_window  = "90d",
  step_window  = "90d",
)
```

Use this when you already trust a parameter choice and you want to
see how it would have held up rolled forward, without re-fitting at
every window. Two things you still get for free vs. a single
backtest:

- **Stitched OOS curve**, identical in shape to the optimized form
  (badge reads `· OOS · N windows · fixed`).
- **Per-window OOS metrics table** — same columns minus IS Sharpe /
  Δ / PARAMS, since none of those apply.

When to reach for fixed instead of optimized:

- The strategy has no tunable hyperparameters worth sweeping
  (e.g. a hard-coded rule).
- You already have a winning parameter set from prior research and
  you're sanity-checking persistence, not re-deriving the choice.
- The sweep would be cost-prohibitive (`N_windows × M_cells`) but a
  single fixed run is fine.

The `best_params` field in the schema v5 output is `{}` for fixed
runs — that's the structural marker downstream consumers use to
distinguish fixed vs. optimized.

## What walk-forward proves

A single backtest tells you how a strategy did on a fixed series
with one parameter set. If you pick those parameters by running a
sweep on the same series and choosing the highest-Sharpe cell,
you've **overfit**: the sweep saw the data; the "winning"
parameters reflect noise as much as signal.

Walk-forward fixes this by structurally separating the data the
optimizer sees from the data it gets graded on. For every
window:

1. Train slice (the "IS" or "in-sample" window) — the sweep runs
   here. Pick the best params by `optimize.metric`.
2. Test slice (the "OOS" or "out-of-sample" window) — apply
   those exact params, run, report the result. **The optimizer
   never sees this segment.**
3. Roll the windows forward by `step_window` and repeat.

The stitched OOS equity curve is what your account would have
looked like if you'd retrained at every window boundary and
traded with the result. The IS-vs-OOS Sharpe delta is the
honesty check: large positive delta means the parameters worked
better in training than in real use, i.e. you were probably
fitting noise.

### When the metric cannot rank anything

Step 1 assumes `optimize.metric` produces a number for each cell.
Sometimes it produces none: `sharpe` is undefined on a
zero-variance train window, `win_rate` is undefined for a cell
that booked no round trip, and neither `win_rate` nor
`avg_win_loss` is computed at all on a multi-symbol universe
(round trips do not pair across symbols).

Two rules cover it, and neither invents a number:

- **A cell the metric measured always outranks one it did not.**
  An unmeasured cell used to win outright when it happened to be
  enumerated first, because every comparison against a NaN is
  false.
- **A window where *nothing* was rankable reports `"best_score":
  null`** and `qe_run` prints an error naming the metric and the
  window count. `best_params` still names a cell — the test slice
  has to run on something — but nothing measured it, so do not
  read it as an optimum. The OOS segment stays in the stitched
  curve either way, which is why the console says so rather than
  leaving it to whoever opens the JSON.

`optimize = sweep(..., metric = "win_rate")` on a multi-symbol
universe is refused before the run starts, since every cell of
every window would be unrankable and the whole run would produce
nothing but arbitrary parameters.

> **Walk-forward proves nothing about future returns.** It
> proves that *given this data*, the strategy and the optimizer
> together generalized inside the data window. It doesn't say
> anything about regime changes after the data ends.

## Reading the results

Everything below is about the NUMBERS, which are in `results.json`
and unchanged. It was written against the retired dashboard's F4
panels, so where it says "column" or "chart", read "field" — F4 ALPHA → BCKT
in QE Fleet renders the same report, and the judgement calls are the
same ones.

### IS vs OOS, per window

Each row is one window:

| Column | What to look at |
|---|---|
| IS SHARPE | What the sweep picked. By construction, this is a high-Sharpe cell — it's the best of the training-window cartesian product. |
| OOS SHARPE | What that choice produced on the held-out test slice. The number that actually matters. |
| Δ | `OOS - IS`. Strong negative Δ across many windows = overfitting. Mild negative is normal (peak IS Sharpe is always optimistic). |
| OOS RET | OOS total return on that test slice (sign-aware). |
| PARAMS | The best params chosen for this window. Compare them across windows: that comparison is the param-drift read. |

### PARAM DRIFT mini-charts (sweep-optimized runs)

One thin line plot per axis, horizontal axis is window number,
vertical axis is the chosen value. Two patterns to recognize:

- **Flat-ish line.** Optimizer picks roughly the same value every
  window → the strategy is stable in this parameter (the IS
  surface has a clear peak that's not migrating).
- **Saw-tooth / noisy line.** Optimizer chases different cells
  every window → the IS surface is flat or multi-modal, the
  "best" param is dominated by noise. This is often a louder
  overfitting signal than a small IS-OOS Sharpe gap.

A high OOS Sharpe with a wandering PARAM DRIFT chart is a flag,
not a green light. The strategy may have worked despite the
optimizer being random.

## Window math gotchas

- **Calendar approximations.** `mo` = 30 days, `y` = 365 days.
  Walk-forward aligns by **bar index**, not wall-clock, so the
  approximation slop is bounded to "the rolling window is roughly
  this many bars" — fine for OOS validation. Don't expect month
  boundaries to snap to actual calendar months.
- **Partial tail windows are discarded.** If the data ends in the
  middle of a test slice, that segment is dropped — OOS metrics
  on a short tail are too noisy to be honest. If you see
  `N windows` but expected `N+1`, that's why; lengthen the data
  range or shorten `test_window`.
- **Train slice must have ≥ 2 bars.** Otherwise no indicator can
  warm up. Errors out at `compute_walk_forward_windows` rather
  than producing garbage.
- **Window warmup.** Each test slice is extended *backwards*
  by the config's own indicator warmup — the maximum `min_history`
  across every expression a leg evaluates (`entry`, `exit`, a `size`
  expression, an `inverse_vol` `weight_expr`) — and trading is
  suppressed across that padding, so the book still starts flat and
  windows stay comparable. An optimized run (`optimize = ...`) warms
  each window for the cell it chose on that window's training slice,
  not for the base config. An entry the padding drops leaves the
  strategy flat as well, so if the entry still holds on the first
  scored bar it buys there. Until EPIC-112 T112.4e (2026-12-03) this
  held only for a single `signal(...)`: in a `portfolio(...)` or
  `signalize_universe(...)` base every leg traded on the padding, which
  is the tail of the training window, and those fills were scored as
  out-of-sample. Until T112.4f (also 2026-12-03) the optimized form did
  not pad its test windows at all, and the warmup ignored `size` and
  `weight_expr`, so those windows started cold while both counters read
  zero. Before PER-21, a window was a hard slice and
  indicators restarted from zero at its first bar: on a 252-day factor
  with a 2-year test window, 256 of 503 test bars were dead before the
  first fill. Each window in `results.json` carries `warmup_bars` (what
  the parameters it ran need) and `warmed_bars` (what it was given);
  `strategy.params.warmup_bars` is the maximum over windows, and
  `windows_short_of_warmup` counts windows given less than their own
  need, which is a window the series was too short to warm; **a non-zero count means the
  estimate is still biased** (in a direction
  nobody has measured; see EPIC-112 T112.4d) and must be read before the Sharpe is.
- **Purge is opt-in.** `purge_bars = N` drops N bars between train and
  test, belonging to neither. The default is **0**, which reproduces
  the old adjacency — so an unchanged config still has
  `test_start == train_end`, and a long-lookback factor still scores
  its first test bar from history the optimizer just trained on.
- **Overlapping windows** (`step_window < test_window`) are
  supported. The stitched OOS curve skips duplicate timestamps
  from overlapping segments so the chart stays monotonic in
  time, but per-window IS/OOS metrics in the table count
  overlapping bars in both windows.

## Typical ratios

There's no canonical train/test ratio. Some rules of thumb that
work for daily-bar strategies:

- **3:1 IS:OOS** (`train_window = "1y"`, `test_window = "4mo"`) —
  conservative, large train slice gives the sweep enough room to
  produce a stable best cell. Use when the sweep grid is large
  (>50 cells).
- **1:1 IS:OOS** (`train_window = "180d"`, `test_window = "180d"`) —
  more windows out of the same data, useful when the strategy is
  fast (intraday, weekly rebalance) and you want statistical
  power.
- **Overlapping** (`step_window = test_window / 2`) — doubles the
  window count without changing IS/OOS sizes. Useful when data is
  short. Accept that per-window metrics aren't independent
  observations.

For sweep-optimized walk-forward, the cell count multiplies the
runtime: `N_windows × M_cells` backtests. 12 windows × 200 cells
= 2400 backtests; daily SPY at <10ms each = ~24 seconds. The
runner is single-threaded for now — concurrency is a follow-up.

## Search methods

`optimize = sweep(...)` defaults to grid search (full cartesian
product). Two other methods cut runtime when the parameter space
gets big:

- **`method = "random"`**: sample `n_samples` cells uniformly from
  the axes' joint distribution. Deterministic — same `seed`
  produces the same sample list. Useful when a 2-axis grid is
  fine but a 4-axis grid blows up cell count.

  ```qe
  optimize = sweep(base,
    axes      = [axis("fast", values = [3, 5, 8, 13, 21]),
                 axis("slow", values = [20, 30, 50, 80, 130]),
                 axis("commission_bps", values = [0.5, 1.0, 1.5, 2.0])],
    method    = "random",
    n_samples = 20,            # 20 of 100 cells per train slice
    seed      = 42,            # optional; default = stable hash of axes
    metric    = "sharpe",
  )
  ```

- **`method = "coarse_to_fine"`**: run the coarse grid (stage 1),
  pick the top-K winners by metric, then refine around each by
  interpolating midpoints between the winner and its axis
  neighbors (stage 2). Integer-only axes have refined midpoints
  rounded so window kwargs (`sma(close, fast)`) keep working.

  ```qe
  optimize = sweep(base,
    axes   = [axis("fast", values = [5, 10, 20]),
              axis("slow", values = [50, 100, 200])],
    method = "coarse_to_fine",
    levels = 2,                # 1 refinement pass after the coarse grid
    top_k  = 3,                # zoom around top 3 winners
    metric = "sharpe",
  )
  ```

  Approximately `coarse_grid + top_k × neighbor_count` train runs
  per window. `coarse_to_fine` is walk-forward-only — the F4 ALPHA → BCKT
  manual heatmap rejects it (the UX doesn't fit auto-refinement).

## Universe-based bases (`signalize_universe` + per-leg data)

A `base = backtest(...)` whose strategy is `signalize_universe(...)`
— or any `portfolio(...)` whose legs carry their own `data = ...`
templates — works in `walk_forward` end to end. Example:

```qe
let mom = factor("mom", expr = lag_return(close, 252))

let base = backtest(
  data = [],                                # ← legal: every leg supplies its own data
  strategy = signalize_universe(mom,
    universe = universe(
      symbols = ["XLK", "XLF", "XLE", "XLV", "XLY"],
      data    = yahoo_template("1d", "2018-01-01", "2024-12-31")),
    top_k    = 2,
    bottom_k = 0),                          # long-only rotation
  execution = execution(capital = 100_000),
  output    = output(results = "out/wf_universe.json"),
)

walk_forward(base,
  train_window = "365d",
  test_window  = "90d",
  step_window  = "90d",
)
```

What happens:

1. The runner loads every symbol in the universe via the per-leg
   data templates (one yahoo / file fetch per symbol). `base.data
   = []` is legal when every leg supplies its own data.
2. `align_intersection` runs once across all symbols; train + test
   windows are computed on the aligned bar grid.
3. Each window runs the whole universe through the engine (every
   leg sees that window's slice of data). OOS metrics are
   computed on the combined per-window equity curve, same as a
   `portfolio()` base.
4. `optimize = sweep(base, ...)` works on top: each train slice
   re-runs the sweep, picks the best params, applies them to the
   test slice.

This makes sector-rotation / long-only momentum strategies
walk-forward-testable without the user having to manually fan
out N copies of `signal(...)`.

## v1 limits

| | Status |
|---|---|
| Continuous-portfolio forward-test (each window keeps the previous balance) | Not supported. Every test slice starts from `execution.capital` fresh. Forward-test is its own runner (future). |
| Concurrent windows / cells | Single-threaded. Trivial concurrency available later (windows are independent). |
| Bayesian / Hyperband search inside each train slice | Out of scope — random + coarse-to-fine cover the common "shrink the grid" cases; Bayesian would mean ML deps the project doesn't need. |
| HTML report for walk-forward | Not yet — the JSON is there (schema v5) but `templates/report.html` only knows v3 / v4. F4 ALPHA → BCKT is the canonical view for now. |

## Schema v5 result shape

```jsonc
{
  "schema_version": 5,
  "strategy": {"name": "walk_forward",
               "params": {"train_ns":..., "test_ns":...,
                          "step_ns":..., "purge_bars":...,
                          "optimized": true|false,
                          "warmup_bars":..., 
                          "windows_short_of_warmup":...}},
  "summary":         { ...OOS stitched... },
  "equity_curve":    [...OOS stitched...],
  "initial_capital": 100000.0,
  "walk_forward": {
    "n_windows": N,
    "windows": [
      { "train": {"start_ns":..., "end_ns":...},
        "test":  {"start_ns":..., "end_ns":...},
        "in_sample_metrics":     { ... },
        "out_of_sample_metrics": { ... },
        "best_params": {"strategy.fast": 15, ...},
        "best_score": 1.42,
        "warmup_bars": 25, "warmed_bars": 20,
        "oos_trades": [...] },
      ...
    ]
  }
}
```

`best_params` is `{}` for the fixed-param runner (no
`optimize`); populated for the sweep-optimized runner. Keys are
the axis paths from the `optimize.axes` array. The whole array
is sorted by axis name so the JSON round-trips deterministically.

`best_score` is `optimize.metric` measured on the train slice for
the cell that won — the answer to "was `best_params` selected, or
just enumerated first?". It is `null` when no cell on that window
produced a finite metric (see [When the metric cannot rank
anything](#when-the-metric-cannot-rank-anything)), and always
`null` for the fixed-param runner, which selects nothing.

## See also

- [`docs/qe-language.md`](qe-language.md) — `walk_forward(...)`
  reference in the language guide.
- [`docs/multi-strategy.md`](multi-strategy.md) — sibling feature;
  `walk_forward(base = backtest(strategy = portfolio(...)))` is
  supported.
