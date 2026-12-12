# Your first factor — a 10-minute tour

This walks the closed loop from a blank file to a
**walk-forward IC** verdict on a real factor. We use SPDR sector
ETFs because their cross-section actually has a non-trivial signal
— good for "did anything happen?" sanity checks. You write the file
in any text editor, run `qe_factor` from a terminal, and read the
result in QE Fleet.

If you want the *why* of each step (what IC means, how the
long-short is built, what the t-stat threshold is), the reference
is [`factor-research.md`](factor-research.md). This page is the
how — narrow on purpose.

## Prerequisites

- QE Fleet is installed and launches — see [install](install.md).
- The engine CLIs are on `PATH`; get them from the
  [download page](download.md#engine-command-line-tools).
- F10 CONN names the **Local results directory**. Fleet does not create one
  for you; point it at `~/Documents/quant-research/qe/` or make a
  folder and name it. FCTR reads the reports in its `out/`, which
  neither Fleet nor `qe_factor` creates; step 3 makes it.

## 1. Create the file

In the workspace, create `backtests/research/first_factor.qe` in any
text editor.

## 2. Paste a minimal `research(...)`

```qe
# first_factor.qe — momentum on SPDR sectors.
research(
  universe = universe(
    symbols = ["XLK", "XLF", "XLE", "XLV", "XLY",
               "XLP", "XLI", "XLB", "XLU"],
    data    = yahoo_template("1d", "2018-01-01", "2025-01-01"),
  ),
  factors = [
    factor("momentum_20", expr = (close / sma(close, 20)) - 1.0),
  ],
  horizons  = [1, 5, 20],
  quantiles = 3,
  rebalance = 5,
  output    = output(report = "out/first_factor_report.json"),
)
```

Nine symbols, one factor (20-bar price momentum), three
horizons. `quantiles = 3` splits the nine names into thirds for
the long-short.

## 3. Run `qe_factor`

A `research(...)` file is `qe_factor`'s, not `qe_run`'s. From the
workspace directory:

```bash
mkdir -p out                                           # qe_factor does not create it
qe_factor --check backtests/research/first_factor.qe   # parse + type-check only
qe_factor backtests/research/first_factor.qe
```

The report path in `output(...)` is relative to the directory you
run from, so running from the workspace puts it in `out/`.
`qe_factor` does not create that directory: in a fresh folder,
without the `mkdir`, the run ends with `cannot write output to
out/first_factor_report.json`. The Yahoo
cache fills the first time (~5–10 s); later runs take <1 s.

> **What you should see:** `qe_factor: …` progress lines,
> ending with `qe_factor: wrote out/first_factor_report.json`.

## 4. Switch to F4 ALPHA → FCTR

Press **⌘4** (or `g a`) to open ALPHA, then `}` once for its FCTR
tab. FCTR lists the reports in the workspace's `out/` and selects the
newest. If `first_factor_report.json` is not
in the list, the run did not write it — check the terminal output
rather than the selector.

> **What you should see:**
> - **Top strip**: schema v5, mtime "just now", universe = 9,
>   horizons = [1, 5, 20].
> - **IC table**: three rows. The `t-stat` and `verdict` columns
>   are colored — green = `signal±`, amber = `weak±`,
>   dim = `noise±`. The `±` suffix tells you the trade
>   direction (a `signal−` means *short* the high-momentum names).
> - **Long-short metrics strip**: total return, Sharpe, max DD,
>   turnover for the quintile spread.
> - **Equity curve**: shaded green above 1.0, red below.
> - **Per-bar XS IC plot**: a noisy line bouncing around zero.
>   Hover any point for `date · IC` at that bar.

If every row reads `noise`, your factor isn't predictive on this
universe — that's a useful negative answer, not a bug. Try
`rsi_14_inv` instead (`expr = rsi(close, 14) * -1.0`) for a
clearer signal.

## 5. Opt into walk-forward IC

Add one line inside `research(...)`:

```qe
walk_forward = walk_forward_ic(window_bars = 252, step_bars = 21),
```

Place it just before `output = ...` and run `qe_factor` again. It
runs ~108 windowed IC slices, a few more seconds; then reselect the
report in FCTR.

## 6. Read the walk-forward panel

Below the per-bar XS IC plot, a new panel appears: **walk-forward
xs IC**. Same horizon tab strip at the top.

> **What you should see:**
> - **Dim horizontal at 0** — no-signal baseline.
> - **Muted horizontal at the full-sample IC** — your headline
>   number, for comparison.
> - **Rolling line** — colored by the full-sample t-stat bucket.
> - **Per-window dots** — each colored by *that window's own*
>   t-stat bucket. Clusters of green dots = the signal was
>   actually working in that period; dim clusters = the line
>   was meaningless even when the headline says "signal".
> - **Trend-slope badge** in the header — green / red /
>   "~0 (no consistent trend)" depending on OLS slope + R².
> - Hover any point for the window's date range, IC mean,
>   t-stat, and observation count.

## 7. Read the verdict

Three patterns to look for:

| You see | The factor is… |
|---|---|
| Dots mostly green across all years, slope ~0 | **Stable** — the headline IC is real and persistent. |
| Green dots cluster early then turn dim/amber, slope red | **Decaying** — used to work; market has adapted. |
| Dots flip green ↔ dim in alternating regimes | **Regime-dependent** — useful only with a regime filter. |

A factor with **60+/108** windows above `|t-stat| > 2` (counted
from the JSON, see
[`factor-research.md` § Reading the JSON yourself](factor-research.md#reading-the-json-yourself))
is much stronger evidence than a single full-sample `t-stat = 4`.

## What's next

- Add a second factor — `factor("rsi_14_inv", expr = ...)` — and
  compare them head-to-head in FCTR's report dropdown.
- When you find one that clears the bar, promote it to a
  `signal(...)` and validate end-to-end (with costs) via
  `qe_run`. The reference is
  [`factor-research.md` § Workflow](factor-research.md#workflow).
- Full grammar for `.qe`: [`qe-language.md`](qe-language.md).
