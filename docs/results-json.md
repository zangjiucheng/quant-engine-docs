# `results.json` schema reference

Stable typed reference for everything `qe_run` writes. Use this when
your Python aggregation script needs to know whether a field is
`max_drawdown` or `max_dd`, what `n_*` keys count which thing, and
which shape the equity curve will be in.

Three writers emit results.json with different top-level shapes —
they share the same per-cell / per-leg `summary` block schema:

| Shape | Writer | Top-level emitted by |
|---|---|---|
| Multi-asset run | `qe::io::write_multi_results_json` | `qe_run <backtest.qe>` |
| Multi-strategy portfolio run | `qe::io::write_portfolio_results_json` | `qe_run <backtest.qe>` whose `strategy = portfolio(...)` |
| Walk-forward run | `qe::io::write_walk_forward_results_json` | `qe_run <walk_forward.qe>` |
| Sweep aggregate | inline in `qe_run.cpp` | `qe_run <sweep.qe>` |

`factor_report.json` has its own [schema](factor-research.md);
its per-leg block uses the same key names as the `summary` block
below (`max_drawdown`, not `max_dd`).

## Canonical `summary` block

Every `summary` (top-level and per-leg) uses the SAME key set —
populated by `qe::analytics::summarize_equity_only()` so they can't
drift. NaN / inf values serialize as JSON `null`.

| Field | Type | Definition |
|---|---|---|
| `total_return` | number\|null | `equity[-1] / equity[0] - 1` (or `equity[-1] / capital - 1` when a `capital_override` applies — per-leg blocks use this against the leg's allocation) |
| `cagr` | number\|null | Annualized total return over the run's bar window |
| `sharpe` | number\|null | `mean(period_returns) / stddev(period_returns) * sqrt(periods_per_year)` |
| `sortino` | number\|null | Same as Sharpe but downside-only deviation. `+inf` when there's zero downside |
| `max_drawdown` | number | Worst peak-to-trough drawdown, positive fraction. `0.0` when monotonic non-decreasing |
| `win_rate` | number\|null | Fraction of round-trip trades with `pnl > 0`. `null` when no completed round-trips, or when the layer is multi-symbol / multi-leg (pairing isn't faithful) |
| `avg_win_loss` | number\|null | `mean(winning round-trips) / mean(losing round-trips)`. `null` when one side is empty |
| `n_trades` | integer ≥ 0 | Number of submitted trades on this layer |
| `n_bars` | integer ≥ 0 | Number of equity-curve points on this layer |

**Per-leg vs top-level**: `summary` inside `strategies[i]` carries
the same keys with the same semantics, scoped to that leg's equity
curve and trade list.

## Equity curve

By default (`output(format = "objects")` or omitted), `results.json`
contains:

```json
"equity_curve": [
  {"t": <int64 ns>, "equity": <double>},
  ...
]
```

With `output(format = "columnar")`, the same data is split
across two parallel arrays and `equity_curve` is omitted:

```json
"equity_ts":     [<int64 ns>, ...],
"equity_values": [<double>, ...]
```

`equity_ts.size() == equity_values.size()` is guaranteed; the
readers reject a file that has both. Per-leg
`strategies[i]` follows the same format as the top-level — never
mixed.

Use `columnar` when:
- The run is long-horizon (10y daily ≈ 2500 points, 1y minute ≈
  100k points) and you parse the result in Python — `equity_ts` +
  `equity_values` is ~10× faster to deserialize than the dict-per-
  point shape.
- You want a JSON that's smaller on disk (no repeated `"t"` /
  `"equity"` keys).

Use `objects` (the default) when:
- QE Fleet is your primary consumer and you have no reason to
  change.
- A downstream script you don't control depends on the legacy shape.

## Top-level versions

`schema_version` indicates the layout:

| Version | Writer | Notable additions |
|---|---|---|
| 1 | single-symbol `RunResult` | original |
| 2 | `MultiRunResult` without `bars` | `per_symbol[]` |
| 3 | `MultiRunResult` with `bars` | per-symbol Sharpe / Sortino / max_drawdown / win_rate; `per_sector[]` |
| 4 | `PortfolioRunResult` (pre-EPIC-89) | `strategies[]` with per-leg `summary` + `equity_curve` / columnar pair |
| 5 | `WalkForwardRunResult` | `walk_forward.windows[]` with IS / OOS metrics per fold, `best_params` + `best_score` |
| 6 | `PortfolioRunResult` (EPIC-89 T89.12) | identical to 4, plus the `provenance` block below |

Version 6 skips over 5 because these numbers are one namespace across
every writer, not a per-writer counter, and 5 was already taken. A
reader that handled 4 handles 6 unchanged — nothing was removed or
re-meant. Readers branch on the presence of `strategies[]`,
not on the number.

## `provenance` (EPIC-89 T89.12)

Backtest, portfolio, walk-forward **and sweep** artifacts all carry a
`provenance` block. Sweeps gained one later; the one part
a sweep genuinely omits is `data.series[]`, because an axis can reach
the data spec and different cells may therefore load different bars —
and that omission is **declared** as a `not_computed` entry keyed
`series` rather than left as an empty array a reader could mistake for
"no data was used". What is written is
**optional and additive**: files written before EPIC-89, and results
built programmatically by callers that don't populate it, simply don't
have one, and every reader must treat its absence as normal rather than
as an error.

```json
"provenance": {
  "provenance_version": 1,
  "engine":  {"version": "0.4.0",
              "git_commit": "abcdbacc33e4…",
              "git_dirty": true,
              "git_tree_state": "dirty"},
  "config":  {"path": "backtests/x.qe",
              "sha256": "d226509d5922…",
              "source": "backtest(\n  data = …",
              "overrides": {"lookback": "20"}},
  "data":    {"specs":  [{"source":"file","locator":"data/AAPL.csv",
                          "resolution":"1d","cache_dir":null}],
              "series": [{"symbol":"AAPL","n_bars":2516,
                          "first_ts_ns":…, "last_ts_ns":…,
                          "price_level_factor":1.0,
                          "sha256":"429ddd9006…"}]},
  "report":  {"schema_version": 6},
  "run":     {"started_utc":"2026-08-02T01:12:51Z",
              "started_local":"2026-08-01T21:12:51-0400",
              "timezone":"EDT", "utc_offset":"-0400"},
  "benchmark":    {"computed": false, "identifiers": ["AAPL"]},
  "warnings":     [{"severity":"warning","code":"price_level_vol",
                    "column":896,"message":"expression: line 22 col 14: …"}],
  "not_computed": [{"metric":"win_rate","reason":"portfolio run: …"}]
}
```

Field notes, in the order they tend to matter:

- **`engine.git_dirty` is tri-state.** `false` means the tree was
  checked and was clean; `true` means `git status --porcelain` printed
  something (a modified tracked file, or an untracked non-ignored one —
  the source globs are `CONFIGURE_DEPENDS`, so an untracked `.cpp` can
  really be in the binary); `null` means the question could not be
  asked at all, e.g. a source tarball with no `.git`. `null` is not a
  synonym for clean, and a consumer that renders it as one is asserting
  reproducibility nobody verified.
- **`config.sha256` is over `config.source` verbatim**, so
  `shasum -a 256 <the .qe file>` reproduces it exactly.
- **`config.source` + `config.overrides` are the "expanded" config.**
  `.qe` has no canonical serializer for an evaluated config value, so
  what ships is the exact text plus the `--set` overrides applied to
  it. Together they re-derive the run. A pretty-printed AST would look
  more expanded and reproduce less.
- **`data.series[].sha256` is over the ALIGNED bars** — the numbers the
  engine actually received, not the file on disk. Two runs over the
  same CSV with different date ranges are different inputs and get
  different digests. The layout is, per bar, little-endian
  `timestamp(int64), open, high, low, close, volume`, prefixed by the
  symbol name and a NUL, and followed by `price_level_factor` **when it
  is not 1.0**. Little-endian is not byte-swapped, so digests are
  comparable across the supported (little-endian) hosts only.
- **`price_level_factor` says which price LEVEL the factor saw**, and
  `1.0` is an honest value rather than a placeholder: on the engine
  basis the level *is* the vendor's. It matters because the two bases
  do not differ in the arrays above — the nominal basis changes what
  `price_level(...)` returns, not what is stored — so without this a
  vendor-basis run and an as-traded run over identical bars would be
  indistinguishable while producing, on
  `deploy_it_lowvol_rb1_25k_paper_pipeline.qe` (`rebalance = 1`), Sharpe
  1.2082 and 0.9975. That pair is an rb=1 result; EPIC-99's appendix
  re-ran it at `rebalance = 20`, the frequency the live book trades, and
  got 1.2408 → 1.1103. It is folded into the digest only when it is not
  `1.0`, which is what keeps every digest written before it
  byte-identical.
- **`price_level_per_bar` and `price_level_factor_newest` say which FORM
  of the correction ran** (EPIC-106). `price_level_factor` is the
  *oldest* bar's factor, and until 2026-11-03 that one number was
  applied to every bar — so it was exact at the oldest bar and ×40 too
  large at a newest bar whose true factor is 1.0. The correction is now
  per bar, and under that form `price_level_factor_newest` is `1.0` by
  construction while the scalar form reports the same value in both
  fields. That is the distinction, and it has to be a separate field
  rather than an inference: during the migration **both** forms are
  populated, so the scalar alone cannot say which one produced the run,
  and the two produce different numbers.

  The digest folds the per-bar table too — only its entries that are not
  `1.0`, each with its bar index. Two consequences. A scalar run and a
  per-bar run over identical bars are no longer the same fingerprint,
  which they would have been if only the scalar went in. And an
  all-`1.0` table still lands on exactly the bytes of a run with no
  table at all, because a correction that corrects nothing is the same
  input — the same rule the scalar follows, one level in. The bar index
  goes in with the value because without it `{40, 1}` and `{1, 40}`
  would collide: same multiset, different series.

  **An artifact with neither field is the scalar form by definition.**
  Nothing retroactively re-labels it.
- **`data.specs[]` and `data.series[]` are not parallel arrays.** Specs
  are per configured data entry; series are per loaded symbol. Once
  per-leg `data = …` and symbol inheritance are in play the two do not
  correspond one-to-one, and pretending they did would produce a
  confident wrong mapping.
- **`benchmark.computed` is `true` only when the config names a
  benchmark.** A single-signal backtest with `backtest(benchmark = ...)`
  computes that benchmark's returns for the [`capm` block](#capm-epic-111)
  and records `identifiers: [<its name>]`. Without one, the flag is
  `false` and `identifiers` records the universe a comparison would be
  built from, so the claim stays reconstructible.
- **`warnings[]` carries the findings that change what a result
  *means*.** **Seven codes exist**, from two sources.

  Two are measured or linted per run: `price_level_vol`, the
  config-eval AST lint described in `docs/qe-language.md`, and
  `sizing_basis_decay`, measured after the run rather than
  parsed from the
  config: with `execution(compound = false)` — the default — entries
  are keyed to the initial capital, so it reports the range of
  `equity / initial_capital` across the bars entries were sized on and
  fires when that range reaches 1.25×. Its `column` is `0`; unlike a
  lint it points at no source offset. Both ride in the artifact, print
  at the bottom of the `qe_run` summary block, and render as a banner
  above the KPI cards in `report.html`, not only as a log line that
  scrolls away. A reader who takes a drawdown out of this file and sets
  it beside a buy-and-hold number needs the second one in particular:
  it is the difference between a like-for-like comparison and the one
  retracted on 2026-08-01.
- **`not_computed[]` names things the run deliberately did not
  compute**, with the reason — usually a `summary` metric, which is
  then `null`. A sweep additionally declares the non-metric omission
  `series` (see the `provenance` note above), so the field is not
  exclusively about metrics.
  This pairing exists because a deliberate non-computation must not be
  indistinguishable from a measurement: portfolio and multi-symbol runs
  cannot pair round-trips across legs, so `win_rate` and
  `avg_win_loss` are `null` rather than `0.0`, and the console renders
  them as `—`. Multi-symbol walk-forward later joined that rule;
  it was the last path still writing the `0.0`, because the value fed
  the parameter-selection argmax. The same change gave each
  walk-forward window a `best_score`, `null` when no cell could be
  ranked — a selection nobody measured is the same defect one level
  up from a metric nobody computed.

  The other five are `signalize_universe` construction diagnostics,
  carried through from `PortfolioValue::diagnostics` so
  they survive into the artifact instead of existing only as console
  lines: `exit_rank_equals_universe`, `gross_unreachable`,
  `budget_vs_exit_rank`, `target_gross_vs_exit_rank` and
  `budget_vs_bottom_k`. The prose behind each may be improved; the
  code is the part a downstream filter matches on.

## `capm` (EPIC-111)

CAPM attribution of the run against a benchmark the config names:

```
r_strategy − rf = alpha + beta × (r_benchmark − rf) + error
```

fitted by OLS over same-session close-to-close simple returns, with
Newey–West 95% intervals. The specification is the research protocol
frozen on 2026-12-02 (`quant-research/experiments/2026-12-02-capm/`), and
`tests/test_capm.cpp` reproduces its published `mm_expanding` figures to
1e-10.

**Written by the multi-asset writer only** (`qe_run` on a single-signal
backtest, schema 3; the block is additive and the version did not move).
It is always present there, measured or not, so a missing block means an
older writer and never "measured as zero". A portfolio, sweep or
walk-forward config that sets `benchmark` is refused by `qe_run` rather
than run unattributed.

| Field | Type | Definition |
|---|---|---|
| `status` | `"measured"` \| `"unmeasured"` | Whether the fields below exist |
| `reason` | string | Unmeasured only. One of `no_benchmark`, `calendar_mismatch`, `missing_risk_free`, `not_daily`, `too_few_observations`, `invalid_return`, `flat_series`, `singular` |
| `detail` | string | Unmeasured only. One sentence naming the session or count |
| `benchmark` | string\|null | The benchmark's symbol, or its file stem; `null` when none is configured |
| `risk_free.basis` | `"series"` \| `"zero"` | `zero` when no risk-free CSV was given: rf = 0 |
| `risk_free.source` | string\|null | The risk-free CSV path as configured |
| `alpha_label` | string | `"Jensen alpha"`, or `"excess over zero, no risk-free series"` for the zero basis. BCKT and report.html print this text |
| `observations` | integer | Daily returns in the fit (sessions − 1) |
| `first_session`, `last_session` | `YYYY-MM-DD` | First and last return date, UTC |
| `hac_lags` | integer | `floor(4 × (n/100)^(2/9))` |
| `alpha_daily`, `alpha_daily_ci95` | number, `[lo, hi]` | Intercept per session and its interval |
| `alpha_annualized`, `alpha_annualized_ci95` | number, `[lo, hi]` | `252 × alpha_daily` (arithmetic), and the interval scaled the same way |
| `beta`, `beta_ci95` | number, `[lo, hi]` | Slope on the benchmark's excess return |
| `r_squared` | number | `1 − SSR / SST` of the excess-return regression |
| `trailing_beta.window` | integer | 63 sessions |
| `trailing_beta.final` | number\|null | Beta over the window ending on `last_session`; `null` when the run is shorter than the window or that window's benchmark excess return was flat |
| `trailing_beta.min`, `.median`, `.max` | number\|null | Over every measured window; `null` when there is none |
| `trailing_beta.series` | `[{t, beta}]` | One row per measured window, `t` in ns at the window's last session. Windows with a flat benchmark are omitted. QE Fleet does not carry this array to the screen |

**Calendar.** The benchmark is cut to the run's first..last day; inside
that interval both series must name exactly the same sessions, compared
by UTC day, or the fit is `calendar_mismatch`. One missing session would
pair a one-day return with a two-day one. With a risk-free series every
return date needs an observation (`missing_risk_free`). Two equity marks
on one day (an intraday run) is `not_daily`.

**Covariance.** Bartlett-weighted Newey–West with `hac_lags` lags,
`(X'X)⁻¹ S (X'X)⁻¹ × n/(n−2)`, intervals at z = 1.959964 — what
statsmodels computes for `cov_type="HAC", use_correction=True,
use_t=False`.

**What the benchmark is.** Whatever the `benchmark` data source loads.
A Yahoo-format CSV or `yahoo(...)` fetch has its `close` replaced by
`Adj Close`, so it is a total-return series, which is what CAPM wants.
A CSV whose `Adj Close` equals `Close` is a price-return series and the
alpha absorbs the missing dividends.

**The risk-free CSV.** `backtest(risk_free = "path")`, header
`date,risk_free_return`, one row per session, decimal (`0.0002`, not
`0.02`). The Kenneth French daily factors publish `RF` in percent;
convert with:

```
python3 -I tools/qe-french-rf.py F-F_Research_Data_Factors_daily_CSV.zip --output data/rf_daily.csv
```

A value of 1% a day or more is refused as a percent column read as a
decimal.

**What alpha is not.** It is the intercept of a constant-beta model.
Time-varying exposure and omitted factors move it even when its
interval excludes zero.

## `trades[]` per-fill fields (EPIC-77)

Every fill written under `trades[]` (and under each `strategies[i].trades`
in v4 portfolios, plus `walk_forward.windows[i].oos_trades` in v5)
carries the engine's view of the fill itself **and** the decision
context that produced it. Slippage and commission are emitted as
absolute dollar amounts (engine already converted from bp at fill
time); a downstream consumer can recover the bp-normalized slippage
from `(price - decision_price) / decision_price * 1e4` and break it
down by buy / sell side using the sign of `qty`.

| Field | Type | Description |
|---|---|---|
| `t` | int (ns) | Fill timestamp — the bar at which the engine executed the order. |
| `symbol_idx` / `symbol` | int / string | Per-symbol identifier (multi-symbol writers only). |
| `price` | number | Fill price (slippage already baked in via `effective_fill_price`). |
| `qty` | number | Signed quantity: positive = buy, negative = sell. |
| `commission` | number\|null | Commission paid on this leg, USD. |
| `slippage` | number\|null | Absolute slippage cost on this leg, USD. |
| `decision_t` | int (ns) | Bar timestamp at which the strategy emitted intent — the bar BEFORE this fill under `fill_model = "next_open"`. `0` when the trade was constructed without engine context (fixture-only). |
| `decision_price` | number\|null | Close price at the decision bar. `null` when no engine context. |

Sign convention for downstream slippage analysis:
`signed_slippage_bp = (qty > 0 ? +1 : -1) * (price - decision_price) / decision_price * 1e4`
— positive = unfavorable on either side.

`schema_version` is unchanged (the new fields are additive). Older
consumers can ignore `decision_t` / `decision_price` without
re-reading the schema; new consumers should treat the absence of
either field as "no decision context recorded for this fill" and
fall back to whatever reconstruction they used pre-EPIC-77.

## v4 portfolio correlation block (EPIC-78)

Every `qe_run <portfolio.qe>` output gains a top-level `correlation`
block computed from the per-leg equity curves at write time:

```json
"correlation": {
  "basis":  "daily_log_returns",
  "labels": ["lv", "mom", "carry"],
  "matrix": [
    [1.0, -0.15, 0.42],
    [-0.15, 1.0, 0.08],
    [0.42, 0.08, 1.0]
  ],
  "n_obs": 2543
}
```

| Field | Type | Description |
|---|---|---|
| `basis` | string | Always `"daily_log_returns"` in v1. Field exists so a future rolling / arithmetic-return variant can land without breaking JSON readers. |
| `labels` | string[] | Per-leg name, same order as `strategies[]`. `labels[i]` corresponds to `matrix[i][*]`. |
| `matrix` | number\|null[][] | NxN Pearson correlation matrix. Diagonal is exactly `1.0`; off-diagonal entries are `null` when the pair has fewer than 30 overlapping non-NaN return samples. Symmetric exactly. |
| `n_obs` | integer | Count of timestamps at which *every* leg's return is finite (the cross-strategy overlap, NOT per-pair). |

Sign convention follows the textbook: `+1.0` = perfectly co-moving,
`-1.0` = perfectly anti-correlated. Use for diversifier search by
inspecting `matrix[champion_idx][candidate_idx]` — values near `0`
indicate the candidate's returns are roughly independent of the
champion's.

`schema_version` is `6` for portfolio artifacts, and `correlation` is an additive top-level field. Older readers
that don't know about `correlation` keep working unchanged.
## `n_*` field meanings — at a glance

| Field | Layer | Counts |
|---|---|---|
| `summary.n_bars` | any | Equity-curve points on this layer |
| `summary.n_trades` | any | Submitted trades on this layer |
| `stats.n_cells` | sweep aggregate | Cells enumerated |
| `stats.n_ok` / `stats.n_failed` | sweep aggregate | Cell run-outcomes |
| `per_symbol[i].n_trades` | v2/v3 | Trades that hit this symbol |
| `per_sector[i].n_symbols` | v3 | Symbols mapped into this sector |

`factor_report.json` has `n_periods` (LS rebalance periods) — that's
a different unit from `n_bars` and intentionally stays distinct.

## See also

- `docs/factor-research.md` — `factor_report.json` schema.
- `docs/qe-language.md` — `output(...)` kwarg reference.
