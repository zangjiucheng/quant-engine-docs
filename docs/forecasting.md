# Forecasting layer

> This page covers the rolling-ridge and rolling-lasso predictors
> (v1 + the v2 kwarg-form extensions from EPIC-50a and EPIC-50b),
> and the gradient-boosted `gbdt` method.
>
> The three are not the same shape. Ridge and lasso **learn online**:
> every bar pushes a training pair and refits, so the score at bar `t`
> reflects data through `t-1`. `gbdt` is **trained offline in Python and
> fixed at load** — it never learns during a run. That difference is why
> `lookback` is **rejected** for `gbdt` rather than merely unused: it is
> the rolling fit window, a boosted model has no fit, and accepting a
> number the run discards is what makes a config look tuned when it is
> not.

Rolling-fit linear predictors (`RollingRidge`, `RollingLasso`)
exposed to `.qe` configs as `predict_return(...)`. The motivation
is to start data-driven strategy research from a known baseline —
ridge / lasso regression — that any later ML approach has to beat
to justify its complexity.

The function has two parse forms that produce the same machinery:

- **v1 positional** — `predict_return(lookback, alpha, f1, ...)`.
  Backward-compatible with every fixture in the repo. Forecasts
  next-bar close-to-close return, ridge-solved.
- **v2 kwarg** (EPIC-50a + EPIC-50b) — `predict_return(lookback =
  ..., features = [...], alpha = ... | lambda = ..., horizon = H,
  target = E, method = "ridge" | "lasso" | "gbdt", model = "<path>")`.
  Unlocks these extensions:
    * `horizon = H` — forecast `H` bars ahead instead of one.
    * `target = E` — replace the hardcoded close-to-close return
      with any signal-context expression (e.g. volatility,
      multi-bar return, sign of return).
    * `method = "lasso"` + `lambda = L` — switch the per-call-site
      solver to a coordinate-descent L1-regularized fit. Same span-
      taking API, sparse coefficients, sklearn-matching to 1e-6.
    * `method = "ridge"` (the default) keeps existing fixtures and
      walk-forward results bit-for-bit identical.

The two forms cannot be mixed in a single call — pick one. v1
calls stay bit-for-bit identical; the binder asserts
`horizon = 1` kwarg ≡ v1 positional on the same features.

## Quick start

```qe
backtest(
  data = yahoo("SPY", "1d", "2018-01-01", "2024-12-31"),
  strategy = signal(
    entry = predict_return(
              252, 1.0,
              lag_return(close, 1),
              lag_return(close, 5),
              rolling_zscore(close, 20),
              rsi(close, 14) / 100.0
            ) > 0.001,
    exit  = predict_return(
              252, 1.0,
              lag_return(close, 1),
              lag_return(close, 5),
              rolling_zscore(close, 20),
              rsi(close, 14) / 100.0
            ) < 0,
    symbol = "SPY",
  ),
  execution = execution(capital = 100_000),
  output    = output(results = "out/forecast.json"),
)
```

What this does, per bar:

1. Compute the four feature values from the bar's `close`.
2. If a prior bar's features are stashed, push
   `(features_{t-1}, return_t)` into the ridge — keeping the training
   pair causal — and refit.
3. Predict `return_{t+1}` from this bar's features.
4. Compare the prediction to the entry / exit thresholds, which
   becomes the strategy's signal for the next bar's fill.

The first `lookback + feature_warmup` bars produce NaN forecasts; the
strategy stays flat through warm-up.

## API

### `predict_return(lookback, alpha, f1, f2, ..., fN)` — v1 positional

| Arg          | Type          | Constraints                          |
|--------------|---------------|--------------------------------------|
| `lookback`   | int literal   | `> 0`, `>= n_features + 1`           |
| `alpha`      | double literal| `>= 0` (use `0` for plain OLS)       |
| `f1..fN`     | signal expr   | at least one; at most 64             |

Returns a `double` — the next-bar forecast. Warm-up returns NaN; any
feature being NaN this bar also returns NaN and breaks the causal
training chain for one bar (better than corrupting the ring with
garbage). Each call site allocates an independent `RollingRidge`
instance; an `entry` and `exit` that both call `predict_return(...)`
do not share state in v1 — they train in parallel on the same data
and converge to similar coefficients.

### `predict_return(lookback = ..., features = [...], method = ..., ...)` — kwarg form (EPIC-50a + EPIC-50b)

The kwarg form unlocks four extensions and accepts every original
v1 feature unchanged:

| Kwarg      | Type             | Default      | Constraint                          |
|------------|------------------|--------------|-------------------------------------|
| `lookback` | int literal      | required for ridge / lasso; **rejected** for gbdt | `>= n_features + 1` (linear solvers only — gbdt has no fit window, so the under-determination guard is skipped) |
| `features` | array literal    | — required   | `[expr, expr, ...]`, 1 to 64 entries |
| `method`   | string literal   | `"ridge"`    | `"ridge"`, `"lasso"` or `"gbdt"`    |
| `model`    | string literal   | —            | required iff `method = "gbdt"`, rejected otherwise; path to the offline-trained ensemble, loaded and validated at **bind** time, and its `n_features` must equal `features.size()` |
| `alpha`    | double literal   | required if `method = "ridge"`; rejected for lasso and gbdt | `>= 0` |
| `lambda`   | double literal   | required if `method = "lasso"`; rejected for ridge and gbdt | `> 0` |
| `horizon`  | int literal      | `1`          | `>= 1`                              |
| `target`   | signal-context expression | next-bar close-to-close return | causal (backward-looking) |

`method` and `model` are the only two signal-context kwargs that accept
a string literal — strings remain rejected everywhere else in the signal
layer. Both are read **once at bind time** rather than evaluated per
bar, which is what makes them safe exceptions rather than a widening of
the rule. The binder gives a targeted error if a string sneaks into any
other position.

**Horizon (`horizon = H`)** — forecast `H` bars ahead instead of one.
At bar `t`, the predictor returns its forecast for `target_{t+H}`.
Training pairs are `(features_{t-H}, target_t)` — the causal lag
matches the forecast horizon, so a trace recorded with `horizon = 5`
pairs each `y_hat` with the realized target observed exactly five
bars later. Warm-up grows by `H - 1` bars (the ring must accumulate
`H` past feature vectors before the first training pair can push).

**Target (`target = <expr>`)** — replace the v1 default
(`(close - prev_close) / prev_close`) with any signal-context
expression. Backward-looking forms (`lag_return`, `rolling_return`,
`rolling_zscore`, etc.) are causal by construction. Try volatility
prediction with `target = realized_vol(close, 20)`, or longer-horizon
return prediction with `target = lag_return(close, 5)` paired with
`horizon = 5`.

> This example named `rolling_vol(close, 20)` until EPIC-86. That is
> the std-dev of the **price level in dollars**, not of returns — a
> model trained on it predicts price level, not volatility. Use
> `realized_vol`. See
> [Feature primitives](#feature-primitives) below.

```qe
# Predict the 5-day-ahead close-to-close return from a few
# rolling features. Output is causal at bar t for bar t+5.
predict_return(
  lookback = 100,
  alpha    = 1.0,
  horizon  = 5,
  features = [
    lag_return(close, 1),
    rolling_zscore(close, 20),
    rsi(close, 14),
  ],
  target = lag_return(close, 5),
)
```

**Method (`method = "ridge" | "lasso" | "gbdt"`)** — pick the solver. Ridge
(the default) uses the closed-form `(XᵀX + αI′)⁻¹Xᵀy` via Cholesky.
Lasso uses coordinate descent on the centered design matrix and
matches `sklearn.linear_model.Lasso(alpha = λ, fit_intercept = True)`
to ~1e-6 on the canonical 100×5 test design. The crucial behavioral
difference is **sparsity**: at moderate `lambda`, lasso pushes
irrelevant feature coefficients to exact zero, which both removes
noise from the forecast and makes the learned model trivially
inspectable. Use lasso when the feature set is wide or includes
candidates you suspect are noise; use ridge when every feature has
prior justification and you mostly want shrinkage.

```qe
# Same features, lasso-solved with a tighter penalty. Coefficients
# of features that aren't pulling weight collapse to exact zero.
predict_return(
  lookback = 252,
  method   = "lasso",
  lambda   = 0.01,
  features = [
    lag_return(close, 1),
    lag_return(close, 5),
    rolling_zscore(close, 20),
    rsi(close, 14) / 100.0,
  ],
)
```

**`gbdt`** is the odd one out and is documented as such. It does not
fit anything at run time: the ensemble is trained offline in Python,
serialised to JSON, and loaded once at bind time. `push()` and `fit()`
on it are deliberate no-ops, so unlike ridge and lasso its score at bar
`t` depends only on that bar's features and not on any history.

```qe
# No lookback, no alpha, no lambda — all three are refused here,
# because there is no fit window and nothing to regularise.
predict_return(
  method   = "gbdt",
  model    = "models/it30_h20.json",
  horizon  = 20,
  features = [
    lag_return(close, 1),
    lag_return(close, 20),
    rolling_zscore(close, 20),
    realized_vol(close, 20),
  ],
)
```

The model file is **untrusted input on the path that decides trades**,
so it is validated rather than trusted: tree and node counts, depth,
feature indices, non-finite thresholds and leaf values, and — the
invariant that matters most — every child index must exceed its parent,
because a backward edge is a cycle and a cycle silently drops a whole
tree out of the ensemble. A malformed file is refused with the reason
and the offending index named, never repaired.

The features it scores must be **bit-identical** to the ones it was
trained on. That is what `qe_factor --export-matrix` exists for: the
engine writes the training matrix at `%.17g`, and Python reads bytes off
disk rather than recomputing a single feature in pandas. See the
Limitations section below.

### `predict_position(model = ..., features = [...], feature_names = [...])` — VLSTM position

`predict_position` scores a position in `[-1, 1]` from a VLSTM trained
offline: the author's variable-selection LSTM, exported by
`tools/qe-vlstm-export.py` as a versioned `qe-vlstm/1` JSON artifact
and evaluated natively in double precision. It is a position, not a
return forecast, so it has its own function rather than a
`predict_return` method.

```qe
let position = predict_position(
  model         = "models/vlstm_spy_seed0.json",
  features      = [lag_return(close, 1), lag_return(close, 21)],
  feature_names = ["r1d", "r1m"],
)

signal(symbol = "SPY", entry = position > 0, exit = position < 0)
```

- **All three kwargs are required, and nothing else is accepted.**
  `method`, `lookback`, `alpha`, `lambda`, `horizon` and `target` are
  refused: the model was trained offline and has nothing to tune here.
  `predict_return(method = "vlstm")` is refused too.
- **`feature_names` binds the column order.** The model scores columns
  by position, so the names must equal the artifact's `features` list,
  in order. A different order, a missing name or a different count is
  refused at bind time with both lists in the message.
- **Ticker identity is per leg.** The model's initial state is
  conditioned on a ticker embedding. Each site scores the row the
  artifact names for the leg's `signal(symbol = ...)`. A symbol the
  model was not trained on is refused before the first bar. A signal
  with no `symbol =` is refused at load, even when the model has a
  ticker named `"X"`, the placeholder an omitted symbol gets.
  `predict_position` cannot share an expression with a cross-sectional
  primitive (`rank`, `is_top`, `xs_zscore`, ...), whose per-symbol
  copies would all inherit one leg's ticker row.
- **Fixed windows, no carried state.** Each bar appends one feature row
  and runs the whole window from the ticker's initial state. No hidden
  state rolls forward between bars. The first position arrives once
  `sequence_length` consecutive valid rows are held, so `min_history`
  is the slowest feature's warmup plus `sequence_length - 1`.
- **A NaN or infinite feature restarts the window.** That bar scores
  NaN and the next `sequence_length - 1` bars are warmup again. A window
  whose arithmetic overflows also scores NaN.
- **State is per site and per evaluator.** Two sites in one expression,
  the entry and exit expressions, each sweep cell and each clone hold
  their own window. Copies of one bound expression share the loaded,
  read-only model. A sweep evaluates its config once per cell, so each
  cell loads the model file again.
- **The model must have been trained on every session.** The artifact's
  required `input_calendar` says which sessions its training features
  were computed over. Only `"all_sessions"` binds: every session of each
  ticker's own series, which is what a `qe_factor` export of that ticker
  alone holds. `predict_position` computes features on the bars its leg
  is given. A run with more than one symbol aligns them all to the
  sessions they share. Where that drops even one bar of a ticker whose
  leg scores `predict_position` (a later listing, a missing day, another
  exchange), `qe_run` refuses the run before it starts and names the
  ticker and the bars it lost. Backtests, portfolios and walk-forward
  runs exit non-zero; a sweep records the refusal on each cell. A
  walk-forward with `optimize` checks the ticker each of its cells
  scores, not the base's, and names the refused cell. A
  co-member that loses bars is not refused when its own leg does not
  score the model, and a universe whose members share every session runs.
  Until T114.4, score a ticker whose calendar differs in a run of its own.
  `"author_nonzero_change"` is upstream `prepare_features`, which drops a
  ticker's sessions whose close did not change before computing any
  feature; it is refused, because on any series with such a session the
  windows and the EWM states differ and nothing at inference recovers
  them. An artifact without the field is refused too. See
  [Training input for the author's VLSTM](#training-input-for-the-authors-vlstm).
- **Every artifact defect is refused at bind time:** an unknown schema
  or architecture, unsupported dimensions, duplicate feature or ticker
  names, and any parameter that is missing, misshaped, nonfinite or not
  used by the architecture. Inference itself never throws and, with its
  workspace allocated when the evaluator is built, allocates nothing.

**Where it runs.** `predict_position` is supported in the
`signal(...)` legs of `.qe` backtests, sweeps, walk-forward runs and
portfolios. Each of those builds its leg through the one factory that
binds the leg's symbol to a model ticker. Until T114.4, every other path
refuses it at load, before any data is read:

- `live(...)`: the live engine binds no ticker.
- `factor(...)`: a factor is evaluated per symbol of a universe. That
  covers `research(...)` (`qe_factor`) and the factors that
  `signalize`, `signalize_universe` and `weight_expr` rank.
- `allocate(...)` weight expressions.
- The legacy JSON `"expression"` strategy. Write the backtest as `.qe`.

An evaluator built from an expression whose site was never bound still
scores NaN rather than borrowing another ticker's row. None of the paths
above can reach that state.

Readiness on the allocation status channel is unspecified for
`predict_position`, as for `predict_return`, so it fails closed there.

`alpha` and `lambda` are mutually exclusive — passing both, or
passing `lambda` with `method = "ridge"` (or `alpha` with `method =
"lasso"`), is rejected at bind time. `lambda > 0` is required for
lasso; for pure OLS use `method = "ridge", alpha = 0` (which falls
back to the Tikhonov-perturbed solve).

The new fields on `ForecastTracePoint` carry the horizon:

```cpp
struct ForecastTracePoint {
    std::int64_t ts_ns;
    double       bar_index;     // bar at which `y_realized` was observed
    double       y_hat;         // forecast emitted `horizon` bars earlier
    double       y_realized;    // observed value of `target` at this bar
    std::size_t  horizon;       // == 1 in v1 traces; H in v2 traces
};
```

### Feature primitives

| Function                   | Output                                     |
|----------------------------|--------------------------------------------|
| `lag_return(price, k)`     | `(p_t - p_{t-k}) / p_{t-k}`; NaN k bars    |
| `rolling_vol(x, n)`        | n-window sample std **of `x` itself**; NaN n-1 bars |
| `realized_vol(x, n)`       | n-window sample std of `x`'s 1-bar returns; NaN n bars |
| `rolling_zscore(x, n)`     | `(x_t - mean_n) / std_n`; 0 on constants   |
| `price_level(x)`           | identity; marks a deliberate price-level argument |
| `ewm_mean(x, span, m)`     | pandas `x.ewm(span=span, min_periods=m).mean()`; NaN `m - 1` observations |
| `ewm_std(x, span, m)`      | pandas `x.ewm(span=span, min_periods=m).std()` (bias-corrected); `m >= 2` |
| `rolling_median(x, n, m)`  | pandas `x.rolling(n, min_periods=m).median()`; `1 <= m <= n` |

All are per-call-site stateful, O(1) per push for `lag_return`, O(n)
for the rolling stats — well under the per-bar budget for any
reasonable window. `price_level` is pure and stateless.

**Watch the units.** `rolling_vol` returns the std-dev of whatever it
is fed, so `rolling_vol(close, 20)` is in **dollars** and tracks price
level (rank correlation +0.82 with `close`, +0.12 with true return
volatility). `realized_vol(close, 20)` is the dimensionless per-bar
return volatility, and is bit-identical to
`rolling_vol(lag_return(close, 1), 20)`. Neither is annualized.
Feeding a dollar-valued feature into a ridge model alongside
dimensionless ones also wrecks the regularization balance, so this is
not only a semantics question. Passing a bare price variable to
`rolling_vol` emits a config lint at load — see
[`qe-language.md`](qe-language.md#volatility-rolling_vol-vs-realized_vol).

`ewm_mean`, `ewm_std` and `rolling_median` exist so a `.qe` factor can
compute what a pandas training pipeline computed. They follow pandas'
defaults (`adjust=True`, `bias=False`) and pandas' own recurrences, and
`span`, window and `min_periods` are all required integer literals. Like
every stateful builtin they never see a NaN input: the bar is skipped.
pandas instead decays its EWM weights across an interior NaN and counts
the NaN row in a rolling window, so the two agree only when the input
has no gap after its first value. pandas' `halflife` and `com` forms are
`span = 2 * com + 1`; the author's MACD timescale `T` is `span = 2T - 1`.

### Training input for the author's VLSTM

EPIC-114 trains the author's VLSTM (deep_fin_benchmark bee6ee83) on
features QE computed, so training and `predict_position` see the same
numbers. `tests/fixtures/vlstm_author_features.qe` is the recipe: the
nine inputs of the author's `pinnacle-gross-futs-and-fx` config (`r1d`,
`r1m`, `r3m`, `r6m`, `r1y`, `macd_4_12`, `macd_8_24`, `macd_16_48`,
`macd_32_96`), each with the author's rolling MAD clip, plus
``daily_vol`. Copy its `let` bindings and factors into a `research(...)`
with ONE symbol, and run it once per ticker:

```bash
for t in SPY TLT GLD; do
  sed "s/symbols = \[[^]]*\]/symbols = [\"$t\"]/" vlstm.qe > vlstm-$t.qe
  qe_factor vlstm-$t.qe --export-matrix feats-$t
done
python tools/qe-vlstm-training-input.py feats-SPY feats-TLT feats-GLD \
  --features r1d r1m r3m r6m r1y macd_4_12 macd_8_24 macd_16_48 macd_32_96 \
  --output feats-mine.parquet
```

The author computes each ticker on its own sessions. `qe_factor` aligns
a multi-symbol universe to the sessions every member shares. Measured
on the earlier 470-session fixture, a co-member missing one session moved
another ticker's `macd_8_24` by up to 0.24, and a co-member listed 100
sessions later cut 100 of its 156 rows and moved `macd_4_12` by up to
0.73. The converter refuses an export whose universe holds more than one
symbol.

- **Parity.** On a 4-ticker, 940-session fixture, `qe_factor`'s export
  matches the author's `build_features` output on the same 2,504 rows.
  The largest difference, relative above magnitude 1, is 2.4e-12; the
  test allows 1e-10. Every feature's clip binds on rows past its 252-row
  window, so the medians' eviction is compared too. Each feature's
  warmup ends on the author's session: 63 for `r1d`, `r1m` and `r3m`,
  126 for `r6m`, 252 for `r1y` and 313 for the four MACD features
  (`tests/test_vlstm_features.cpp`).
- **Zero volatility.** The author divides the horizon returns by
  `(daily_vol * sqrt(h)).replace(0, nan)`. The recipe's `vol_nz` does the
  same, so a ticker whose returns have all been identical gets NaN there,
  not an infinity that the clip's rolling medians would hold for 252
  bars.
- **Label.** The author's target is
  `clip(r[t+1] / daily_vol[t], -20, 20)`, with `r[t+1]` the close-to-close
  return over `(close t, close t+1]` and `daily_vol[t]` the EWM (span 63)
  volatility of daily returns up to `t`. Export with `horizons = [1]` and
  the default `label`: `y` is then `r[t+1]` with `label_t0_ns` the close
  of `t` and `label_t1_ns` the next session's close. The target assumes a
  position held from the close it was decided at; a QE backtest fills at
  the next open, which is the `label = "next_open"` return, and that
  difference belongs to the execution adapter, not the label.
- **Converter.** `tools/qe-vlstm-training-input.py STEM [STEM ...]
  --features ...` writes the author's `feats-*.parquet` (date index,
  `ticker`, features, `vs_factor`, `target`) from one export per ticker.
  It refuses a multi-symbol export, a ticker exported twice, and a spec
  that does not record its universe. A row whose `daily_vol` is 0 is
  dropped, as the author's `vs_factor` is NaN there. The author's
  `MomentumDataset` builds the same windows and the same float32 inputs
  from its file as from the author's own
  (`tests/scripts/test_vlstm_training_input.py`).
- **Calendar.** The author's `prepare_features` drops each ticker's
  sessions with an unchanged close before computing features. QE keeps
  every session of the ticker's own series, so a model trained on QE's
  per-ticker exports is exported with
  `--input-calendar all_sessions`, and one trained on the author's
  filtered file cannot be scored by `predict_position` (see above).
  On series without an unchanged close the two calendars are the same.
- **Windows.** `predict_position` scores each bar from the 84 sessions
  ending at it, from the ticker's initial state. The author's training
  scores the last 63 steps of 84-row windows and its backtest the last 21,
  so only the window's final step has the same context as QE's. Every
  author window's 84 rows are the 84 sessions QE holds at that window's
  last session.
- **Tickers.** The author numbers ticker embeddings in sorted ticker
  order (`tickers_dict`). Export with `--run-settings` and the exporter
  takes that order from the run, refusing a `--tickers` or `--features`
  list that disagrees.

## Walk-forward validation

The forecasting layer composes with the `walk_forward(...)`
harness. Wrap a `backtest(...)` that uses `predict_return` in
walk-forward windows; each test slice reports OOS metrics that are
**not** in the predictor's training set:

```qe
walk_forward(
  base = backtest(
    data = yahoo("SPY", "1d", "2018-01-01", "2024-12-31"),
    strategy = signal(
      entry = predict_return(60, 1.0, lag_return(close, 1)) > 0.001,
      exit  = predict_return(60, 1.0, lag_return(close, 1)) < 0.0,
      symbol = "SPY",
    ),
    execution = execution(capital = 100_000),
  ),
  train_window = "365d",
  test_window  = "90d",
  step_window  = "90d",
)
```

Read the resulting `results.json`. The comparison is **per window**,
not aggregated — `walk_forward` carries exactly `n_windows` and
`windows[]`, and each entry has both halves:

```
walk_forward.windows[i].in_sample_metrics.sharpe
walk_forward.windows[i].out_of_sample_metrics.sharpe
```

If in-sample sharpe is high across windows but the out-of-sample
sharpe sits near zero, the predictor is fitting noise. This is the
canonical overfit smell-test the forecasting layer is designed to
support.

## Inspecting forecasts

Opt in by setting `record_forecast = true` on `execution(...)`:

```qe
execution(
  capital         = 100_000,
  commission_bps  = 1,
  record_forecast = true,
)
```

`qe_run` then drains the per-bar (`y_hat`, `y_realized`) trace from
every `predict_return(...)` call site after the run and appends a
`forecasts[]` block to `results.json`:

```json
"forecasts": [
  {
    "id":         "entry#0",
    "lookback":   60,
    "alpha":      1.0,
    "n_features": 4,
    "metrics": {
      "rmse":                 0.0142,
      "directional_accuracy": 0.51,
      "r2_vs_naive":          0.03,
      "n":                    243
    },
    "series": [
      { "ts_ns": ..., "bar_index": ..., "y_hat": ..., "y_realized": ... },
      ...
    ]
  }
]
```

The F4 ALPHA → BCKT screen's bottom-right slot detects the block and switches
into a scatter view: `y_hat` on x, `y_realized` on y, with a 45°
identity line and a y=0 reference. The header badge restates
`n / directional accuracy / RMSE / R² vs naïve`. Points above the
identity line are bars where the model under-predicted the realized
return; the top-right and bottom-left quadrants are direction-correct.

Cost note: each trace point is 24 bytes on disk and a few hundred
bytes per render. For 60-bar smoke runs this is free; for 1M-bar
minute runs you'll add ~25 MB to `results.json`. Leave the flag off
unless you actually want the overlay.

Limitations of the v1 overlay:
- Only the first call site is rendered (typical use: `entry#0` and
  `exit#0` are identical predictors, so the picture is the same). A
  selector across call sites is a follow-up.
- `walk_forward(...)` doesn't currently drain predictor traces
  through its window-stitched runner — the overlay shows up on
  single-pass backtests only.

## Limitations

- **Targets**: `target = ...` (EPIC-50a) lets you predict
  volatility, multi-bar return, or any backward-looking expression.
  Forecast-of-classification (direction probability with a softmax
  head) is not supported by any method here — `gbdt` scores a
  regression leaf sum, not a class probability.
- **Methods**: ridge (default), lasso (EPIC-50b) and `gbdt`
 ship today. Neural-net inference via ONNX was planned
  and **deliberately dropped** — see `EPICS/done/EPIC-51-tree-and-nn-predictors.md`.
  Bayesian regression is not planned.
- **`gbdt` does not train.** The engine links no training library and
  never will: `xgboost` is deliberately absent from `vcpkg.json`, and
  only the traversal ships. Training happens offline, and the features
  it trains on must come from `qe_factor --export-matrix` rather than
  being recomputed in pandas — a feature that differs by 1e-9 between
  training and inference is a model scored on a distribution it never
  saw, and nothing in the backtest would say so.
- **No cross-sectional models**. The predictor takes per-bar features
  from one symbol; cross-asset (e.g. residualize on a market factor)
  needs a future multi-symbol predict primitive.
- **No shared state across signal positions**. An `entry` and `exit`
  expression that both call `predict_return(...)` instantiate
  independent ridges. Practical impact: ~2× compute for the same fit;
  no correctness issue.
- **No live coefficient inspection from the app yet**. The F4
  ALPHA → BCKT tab renders the OOS curve when walk-forward is used; an
  overlay panel showing forecast-vs-realized is a follow-up.

## Implementation pointers

| Concern                    | File                                       |
|----------------------------|--------------------------------------------|
| Closed-form ridge solver   | `include/qe/forecast/rolling_ridge.hpp`    |
| Coordinate-descent lasso   | `include/qe/forecast/rolling_lasso.hpp`    |
| Boosted-tree loader + forward pass | `include/qe/forecast/gbdt.hpp`<br>`src/forecast/gbdt.cpp` |
| Training-matrix export     | `include/qe/io/feature_matrix.hpp`<br>`src/io/feature_matrix.cpp` |
| Feature indicators         | `include/qe/indicators/lag_return.hpp`<br>`include/qe/indicators/rolling_stats.hpp`<br>`include/qe/indicators/realized_vol.hpp`<br>`include/qe/indicators/pandas_window.hpp` |
| DSL builtin registration   | `src/dsl/env.cpp`                          |
| Per-bar dispatch           | `src/dsl/evaluator.cpp` (case `PredictReturn`) |
| Warmup math                | `src/dsl/analysis.cpp`                     |
| End-to-end smoke           | `tests/fixtures/forecast_smoke.qe`         |

## Pitfalls

- **`lookback` too small**: with 5 features + intercept = 6
  coefficients, `lookback = 6` is the minimum but the design matrix
  will be rank-deficient on any colinear inputs; bump to at least
  `4 × n_features` for sane fits. The binder rejects
  `lookback < n_features + 1` to catch the obviously broken case.
- **64 features is a hard ceiling, not a guideline**: the per-bar
  feature vector is built in a fixed-width stack array so the hot loop
  allocates nothing. The binder rejects a 65th feature outright
  (`BoundAst::kMaxPredictFeatures`). The ceiling used to be
  documented but unenforced, and a 65-feature call site bound cleanly
  and then wrote past the end of that array on the first bar.
- **Highly correlated features**: the ridge is robust against
  collinearity at the LDLT level, but the learned slopes become
  noisy. Prefer a small set of orthogonal-ish features
  (`lag_return` at different horizons, a z-score, RSI normalized).
- **Refit cost on minute bars**: at lookback 1000 and 5 features
  `RollingRidge::fit()` runs in ~250 µs. For 1M bars that's about
  4 minutes wall time of pure refit — acceptable for one-shot
  research, painful inside a sweep × walk-forward grid. Drop the
  lookback or thin the features when that bites.
- **Lasso convergence**: defaults are `max_iter = 200`, `tol = 1e-6`.
  For most signal-discovery tasks that's fine — once the ring
  slides by one sample, CD warm-starts from the previous fit and
  converges in 1–3 sweeps. If you're chasing tight numerical
  agreement with sklearn, the unit tests use `max_iter = 200_000,
  tol = 1e-12`; those knobs aren't exposed in the DSL because the
  signal layer doesn't need that precision.
- **Don't mix `alpha` and `lambda`**: the binder rejects passing
  both, or passing `lambda` with `method = "ridge"`, because they
  parameterize different objectives. The error message points to
  the offending kwarg.
