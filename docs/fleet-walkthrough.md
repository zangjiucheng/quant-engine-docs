# QE Fleet walkthrough

End-to-end tour of **QE Fleet.app**: connect → watch → read results →
stop.

Two sentences about what the app is for, because they explain most of
the design decisions below:

- **It watches; it does not author.** Your Mac is the control plane;
  the always-on host is the execution plane. Fleet runs an agent on
  each and routes every operation to the machine that can honestly
  answer it. Strategies are written, run and deployed outside it: a
  `.qe` file in any editor, the `qe_run` and `qe_factor` CLIs, and an
  SSH session to the host.
- **It sends nothing to a venue.** No order, no cancel, no kill.
  The strategy submits what it decides, and stopping it is done on
  the host. Fleet's only guarded actions are starting and stopping
  the live IB Gateway's session, in the live window, and asking the
  host's paper account reader for a fresh snapshot, in the paper
  window. The lock refuses all three, and the gateway switches also
  need Touch ID. There is no order ticket, and
  none is planned.

---

## 0. Install

See [Download](download.md) for the published `.dmg`.

Fleet does not need the engine's command-line tools to run, but
everything BCKT and FCTR show on this Mac was written by them. They are
not inside the app bundle; they are a separate archive on the
[download page](download.md#engine-command-line-tools).

## 1. The two locks

Both are off by default and both are set on **F10 CONN**. They answer
different questions, and the first one alone leaves the larger gap.

**Touch ID at launch** (`require_launch_auth`). Fleet asks before the
window appears. A refusal is logged and the app exits; it does not
open read-only.

**The window lock.** `⌘L` covers the window immediately, and an idle
interval — 5 minutes, 15, an hour — covers it after that long with no
pointer, key, scroll or touch. This is the one that matters once the
app is open: launch auth guards a single moment, and a window left
open all afternoon is the case it misses.

The cover is opaque and sits over everything, including the context
strip that carries the day's P&L. But a cover is not a lock, and the
distinction is deliberate: while locked, the app **refuses every
guarded operation** — starting or stopping the live-gateway
session, and refreshing the paper account snapshot — in the shell,
not in the page. A key the
palette still has bound, a retry scheduled before the lock or a
callback that outlives the overlay all hit the same refusal. The
screens keep reading, so they are current the moment the cover comes
off.

Unlocking asks for Touch ID and never reuses an earlier one. If this
Mac cannot offer the prompt at all, the window **stays locked** — the
opposite of what the launch gate does, and on purpose: at launch the
alternative is an app that will not start, here it is an app that
stays covered, and the data is already behind the cover. Quit it.

If you are locked out of the **launch** gate — a broken sensor, a
borrowed machine — start once with the bypass:

```bash
QE_NO_LAUNCH_LOCK=1 "/Applications/QE Fleet.app/Contents/MacOS/qe-fleet-app"
```

Then turn the setting off on **F10 CONN** if you do not want it. It is
deliberately the *launch* bypass only: it will not unlock a covered
window, because one environment variable disabling the lock for a
whole session is a second way to fail open.

## Paper and live are two processes

Not two tabs and not a filter. The mode is chosen before anything is
read, it selects a different config file, and the agent is told which
half it serves so that a refusal happens on the host.

```bash
# the paper fleet — also what a plain launch gives you
open -a "QE Fleet"

# the live fleet, as a second process
QE_FLEET_MODE=live "/Applications/QE Fleet.app/Contents/MacOS/qe-fleet-app"
```

| | paper | live |
|---|---|---|
| `QE_FLEET_MODE` | unset or `paper` | `live` |
| config file | `~/Library/Application Support/qe-fleet/config.json` | the same directory's `config-live.json` |
| books it serves | broker-paper, shadow, news-paper | live only |

Four things follow:

- **Paper is untouched.** `config.json` keeps its name and its contents,
  so an operator who never asks for live mode is unaffected by any of
  this. Absent means paper, because saying nothing should land on the
  safe side.
- **An unrecognised value refuses to start.** `QE_FLEET_MODE=LIVE`, or a
  typo, is an error rather than a fall-back to paper: somebody who asked
  for live and silently got paper would be operating a fleet they are
  not looking at.
- **The isolation is server-side.** The agent filters the instance list
  by book kind before any screen sees it, and refuses an op on the other
  half's book *by name* — "this agent is the 'paper' half and 'x' is a
  'live' book". A filter in a window is crossed by a stale callback or a
  bound key; this is not. A book the manifest does not declare belongs to
  neither half and is operable from neither.
- **Live mode proves presence on every gateway start and stop**, and
  never reuses the unlock's authentication. A Mac that cannot offer the
  prompt refuses the switch — the opposite of what the launch gate
  does, and deliberately so: there the alternative is an app that will
  not start.

The live window also carries a permanent `LIVE` band that no screen
scrolls away. Two windows side by side is the whole risk, and a badge
that scrolls off is not enough.

## 2. F10 CONN — point it at the host first

Nothing else works until this screen does, so it is the first stop
rather than the last.

CONN groups its fields **by machine and names the machine in each
heading**. That is not decoration. A report listing taken on the
host looks exactly like one taken on your Mac, and the difference
matters enormously — so the screen never shows you a path without
telling you whose filesystem it is on.

| Lives on the host | Lives on this Mac |
|---|---|
| `fleet_root` (collector `observations/status.json` & `comparison.json`; manifest and daemon sockets are derived from `status.json`) | the local results directory (config key `workspace_dir`), whose `out/` BCKT and FCTR read |
| `analysis` (the analysis pipeline snapshot JSON) | the index universe (bundled with the app; not a setting) |
| `research_dir` (reports from studies that ran there) | market-data fetches |
| | `plan_file`, the org file PLAN reads (default `~/org/quant-engine-inbox.org`) |
| | Construction outputs (config key `portfolio_dir`), where `qe_construct --out` writes; PORT reads it |

Set the SSH host (`nixos` — one name, which auto-selects LAN or
Tailscale) and the single **Fleet root** path under Advanced settings.
The manifest in use is read-only — named by the collector in its
`status.json` — and daemon sockets come from that manifest rather than a
separate setting, so a collector release cut never leaves the app reading
a stale manifest. Fleet starts the remote agent over SSH at
`~/.local/bin/qe-fleet-agent` (override it with `remote_agent` in
`config.json`; CONN no longer shows it). The host's Agent is built and
installed on the host; it is not published.

Asking the wrong agent is an **error**, not a fallback. The refusal is
server-side, by operation name, in the agent's own role table.

## 3. F1 PLAN — the deployment plan, read from org

PLAN shows the deployment track of your org file: one fixed heading,
the Deployment Track heading, matched by its exact text once tags and
cookies are stripped, and everything under it. The file is named on
**CONN → Local research → Plan file (org)** (`plan_file`, default
`~/org/quant-engine-inbox.org`) and lives on this Mac, so the local agent
reads it and the host agent refuses `plan` by name. Fleet reads the file
on every request and never writes it or keeps a copy: the org file is the
only plan.

Each sub-heading of the track (a month, a quarter) is its own panel. A row
shows the item's TODO keyword, title, `SCHEDULED`, `DEADLINE`, `CLOSED`,
`OWNER`, and progress counted the way org's `[n/m]` cookie counts it:
checked over total top-level boxes when the item has boxes, and otherwise
finished over total sub-headings that carry a TODO keyword (`COOKIE_DATA`
can pick either, and `recursive`). When the heading's cookie disagrees
with that count, the row says what the heading claims. Sub-headings sit
indented under their parent. Expand **checklist** on a row to read its
boxes. A `[#A]` priority is not part of the title.

The keywords come from the file's own `#+TODO:` line, so a custom keyword
such as `NEXT` or `DEFERRED` works without a setting. Dates are compared
with the current time in New York: a deadline that has passed is red, a
deadline due today or a scheduled time that has gone by is amber. A
finished item (any keyword after the `|`, `CANCELLED` included) is never
flagged, and neither is a `COMMENT` heading or one tagged `ARCHIVE`, or
anything under them: org does not count those as live, and the row says
"commented out" or "archived".

A line the parser does not understand, such as an impossible date, a
property line without colons, a checkbox other than `[ ]`, `[X]` or `[-]`,
or a `SCHEDULED` line that is not directly under its heading, is listed
under **Lines not understood** with its line number. The item it belongs
to stays in the plan, and its row says which of its lines was not
understood. A missing file, an empty setting or a file without
the track heading shows **PLAN — unavailable** with the reason, never an
empty plan. Inline tasks (15 or more stars) are not read, and a planning
line on the track heading itself is listed rather than shown.

When a refresh fails while a plan is on screen, a red line above it says
when the refresh failed and when the plan still shown was read.

### The measurement column

The **measurement** column compares an item with what the host reports
(slice S4 of `EPICS/EPIC-118-fleet.md`). The app reads the plan from the
local agent and the host's `overview` from the host agent, and judges the
two together. No new op is involved and nothing is written.

Each predicate binds to a heading by its exact text, or to one checkbox
under that heading by the box's exact text, backticks included. The
heading and box texts are fixed in the app; the table describes what each
one is:

| Predicate | Binds to | Reads | Plan done | Plan not done |
|---|---|---|---|---|
| `pilot_submit_armed` | the paper `--submit` enablement item | the pilot row's `pilot_guard.submit_armed` | armed | not armed; armed is **ahead, in red** |
| `pilot_submit_not_armed` | the pilot rebuild item's "do not enable `--submit`" box | the same, negated | not armed | anything |
| `pilot_present` | the pilot rebuild item | a broker-paper row with `mode = pilot` and a `pilot_phase` | present | anything |
| `pilot_morning_ok` | the post-rebuild first-run item's first-morning-run box | the pilot's most recent morning run, not its first | retired: not compared | not yet; a good run (exit 0, after the pilot rebuild item's `CLOSED`) is ahead |
| `equity_history_growing` | the post-rebuild first-run item's box for `history.jsonl` growing after 10:00 | nothing: Fleet does not read EPIC-116 history | always unmeasured | always unmeasured |
| `pilot_first_fill` | the first paper order execution item | the pilot's cost receipt: a session with fills | a fill | none; a fill is ahead |
| `deployment_gate_pass` | the live-mode engineering item's box for moving the deployment gate's data source to the pilot | `deployment_gate` on live rows (and on the pilot once it carries the label) | `PASS`, at most 900 s old | anything |

A stale cost receipt, one the journal has grown past, still counts a fill
it shows, because rows written since cannot remove one. A stale receipt
with no fill is unmeasured: the fill may be in the rows it has not read.

`pilot_submit_not_armed` stops being compared once the paper `--submit`
enablement item is DONE, because arming is then the plan. `pilot_morning_ok` stops being
compared once its own box is ticked. The host keeps only the most recent
morning run (`pilot_jobs.morning.at` is the time `morning.last` was last
rewritten), so once a later run replaces the first, the first cannot be
read back. While the box is open, the verdict's reason says it read the
most recent run. Both show as `retired`. A heading counts as done only
with the keyword `DONE`. `CANCELLED` and other closing keywords count as
not done, and the verdict says which keyword it saw. A checkbox counts as
done only as `[X]`.

The cell shows the item's worst verdict, then each predicate with its
verdict and its reason. The reason names every reading used and how old it
was. A retired predicate is listed but decides the item only when it is
the item's only predicate. A predicate whose checkbox is missing makes its
item red.

| Verdict | Meaning | Colour |
|---|---|---|
| `agrees` | the host shows what the plan says | green when the item is done, neutral when it is not |
| `contradicts` | the plan says done, the host does not show it | red |
| `ahead` | the plan says not done, the host already shows it | amber, red for `pilot_submit_armed` |
| `unmeasured` | not compared, with the reason | grey, never green |
| `unbound` | the heading or checkbox is not in the plan | red |
| `retired` | the plan has moved past it, so it is not compared | neutral |

A predicate is unmeasured when its item is `COMMENT`ed or archived, when the
host agent refuses or cannot be reached, when the overview is a stored copy,
or when the collector's observation file is not `ok`. A refusal is said as a
refusal. A stored copy stands in only when nothing came back, and is not
compared either. A predicate is also unmeasured when the collector could not
read the pilot's row: such a row carries the collector's error, which the
reason quotes, and it is not read as an absent pilot. It is unmeasured too
when a reading is missing, has no time, is stamped in the future, or is more
than 900 s old (the collector's own window). A morning run stamped in the
future is unmeasured. The deployment gate's verdict is held to its own
clock, the time `deployment_gate_at` holds, with the same 900 s bound. The
reason lists it as "gate verdict", apart from the `deployment_gate_at`
reading's own age.
`BLOCK` (the collector's word) or `FAIL` contradicts a done item and quotes
the detail. Under an unfinished item it is neutral. `unavailable` is
unmeasured with the detail. Across several rows, any failure wins, and
otherwise any unmeasured row makes the predicate unmeasured.
With no live row the predicate is unmeasured: "no live row publishes a
gate verdict".
The paper window lists no live rows and the live window lists no pilot, so
each window leaves the other's predicates unmeasured rather than calling
them absent.

`CLOSED` is read as New York time, at any hour of a daylight-saving
changeover day. The hour that happens twice in November is read as its
first, daylight, occurrence. A `CLOSED` with no time of day counts as the
end of that day, so a run on the same day does not count as after it.
When the host cannot be compared at all, a grey line under the title says
why. Predicates whose heading or checkbox has been renamed are listed in red
under **Predicates not bound**, above the plan, so a rename is visible
rather than silently dropping the check. An archived or commented-out copy
of a heading does not count as a second heading. A row no predicate binds
to says "no predicate".

The panel's header says when the verdicts were judged. After a refresh
fails, the verdicts on screen are from before it. None is drawn green, and
each item's cell says "as of" the judgment's time, until a refresh works.

## 4. F2 FLEET — what is running

Two tabs over one object (`[` / `]` or `1` / `2`).

**OVERVIEW** keeps 120+ books legible by separating what needs action
from the experiment directory:

- **Summary buckets** count books, operational health, valuation alerts,
  runtime issues, unmeasured rows, and books paused on purpose.
- **Attention** lists only books asking to be looked at, with the
  collector's reason beside every badge.
- **Broker books** separates books backed by an account — including daemon
  books and broker-paper pilot books — from shadows.
- **Experiment families** collapses shadow books into one row per shadow
  source (for example `voltiming` and `risk-weighting`). Each row shows its
  book count, its session clock (observed sessions out of the minimum the
  experiment states, when it states one), and whether any book needs
  attention.

Books stopped on purpose in the manifest (`paused: {since, reason,
approval}`) render with a neutral `PAUSED` chip, stay off the attention
list, and are not polled on their socket. Use `j` / `k` and `Enter` to
walk Attention, Broker books, and Experiment families from the keyboard, and
press `.` for book actions.

**COMPARISON** answers which results may honestly be put side by side,
and mostly which may not. It adds no metric — no CAGR, no Sharpe, no
ranking. Those would have to be derived from a five-minute snapshot
series, which cannot carry them, and a league table is exactly what
makes an experiment arm look like a funded strategy.

It opens with the collector's family summary. Each arm is measured
against its control for each cost scenario. The table gives the median
difference in period return, the phases where the arm is ahead (for
example `11/20`), and the range across phases. Beside it is the session
clock, for example `12 / 60 sessions — review not before 60`. The note
under the table says that the phases share one market path and that the
summary is not a verdict. The per-phase groups are folded below it. Open
them to see each phase's own table.

An instance's kind is read from the collector's `source` field, so a
book is labelled `BROKER PAPER`, `LIVE`, `SHADOW`, `NEWS PAPER` or
`UNKNOWN` — never guessed. `UNKNOWN` means the collector did not say,
which is a thing to go and fix, not a thing to render as paper.

## 5. F3 INSTANCE — one book in detail

Positions, working orders, evaluation rounds, the equity series and
the session's move.

No quotes on this screen, so the day column has no previous close to
compare against and renders a dash. That is the truth; **F8 MARKET**
is where quotes live. A dash is not a zero, and the two are drawn
differently everywhere in this app on purpose.

The strip above the panels carries the session's move and the serving
record: how many distinct sessions the book has reported, the first
and last, and any gap in between. Gaps are counted in weekdays, so a
weekend is not a gap and a three-week hole is not hidden by one.

## 6. F8 MARKET and F9 MAP — quotes

MARKET pairs a two-tab sidebar (`Watchlist` and `Positions`, switched
with `[` / `]` or `1` / `2`) with a candlestick chart and headlines.
Watchlist quotes come from Yahoo and group automatically by GICS sector
from the index universe, with symbols the universe does not carry
collected under "not in the index" rather than dropped into a default
bucket. Drag to reorder, drag across a sector band to pin a symbol
there, or press `.` on the selected row to move and file it from the
keyboard.

**Quote at** is the time reported by the market data source. **Fetched**
is how recently the Agent retrieved that quote. A new retrieval can
return an older market print. The top strip's **Quote fetch** age is a
feed retrieval indicator; use the row timestamps to check an instrument.

MAP is an equal-weight treemap of the same universe: sector rectangles
are sized by **constituent count** (the universe file carries no market
capitalisation, so tile area inside a sector is uniform and never implies
size), coloured by daily move, with stale prints hatched and excluded
from the breadth and mean. Its height is measured from the window rather
than assumed, so it never grows a scrollbar. Use `j` / `k` or `/` to
inspect any constituent in the detail row, `Enter` to open its chart, and
`r` to start a sweep immediately.

Both read public HTTP directly from this Mac. They do not detour
through the host, because there is no reason for them to.

## 7. F4 ALPHA: BCKT and FCTR — reading what the engine wrote

Both read reports from two places: the host's research directory, and
the `out/` directory of the local results directory named on CONN. Fleet does not run
the engine. To put a backtest or sweep in front of BCKT, run it from a
terminal on this Mac with the output pinned into `out/`:

```bash
qe_run <workspace>/<path>.qe --output <workspace>/out/<stem>.json
```

`--output` wins over whatever `output.results` the file names.
Research studies are `qe_factor`'s; see
[factor research](factor-research.md).

**BCKT** renders a `results.json` from `qe_run`: metrics, the equity
curve, the trade list, and the per-strategy attribution for a
portfolio run. Historical results carry their own context and never
borrow a live account's values.

The **CAPM attribution** panel shows the engine's alpha (annualized),
beta against the benchmark the config named, R², each with its 95%
Newey–West interval, and the final 63-session trailing beta with its
range. A run without a risk-free series is labelled "excess over zero,
no risk-free series" and is never called Jensen alpha. A run without a
benchmark, or one the engine could not fit, says *not measured* and why;
an older result with no `capm` block says so too. None of these is shown
as a zero. Field meanings are in
[`results.json`](results-json.md#capm-epic-111).

**FCTR** (RESEARCH) renders a `factor_report.json` from `qe_factor` —
why a candidate was chosen or refused. What arrives is a
*projection*: a real report is up to 15 MB of per-bar series, and the
reader drops those and downsamples the equity curve so the screen
reads tens of kilobytes. It is not the file and does not pretend to
be; the path is on screen for anyone who wants the file itself.

A `research(...)` study — a parameter grid — is drawn as a grid, with
axis names taken from the study's own declarations and verified
against the cells before use. Sort by any axis; each column carries
its own precision.

## 8. F5 RISK — what is capped and what can be lost

Three tabs (`[` / `]` or `1`–`3`), split by the question rather than by
how many panels fit on a row:

| Tab | Question |
|---|---|
| **Book** | the paper broker account, what is held, what is rejecting orders (limits/caps), paused & pilot books, and sector concentration |
| **Loss** | VaR, risk contribution, stress grid, and volatility forecast |
| **Drivers** | covariance baselines, principal components and correlation matrix |

The limits panel is worth one warning. A strategy-sized cap must never
be measured against account totals: the account holds positions you
manage by hand, the strategy holds its own book, and "raise the cap"
is not a fix for a scope error. The screen names which of the two
each number measures. Books paused on purpose are shown from the
collector row rather than polled on a dead socket; broker-paper pilot
books show their own equity, settled cash and holdings with each figure's
basis.

**Gate unavailable** means Fleet could not read a daemon risk gate for
the displayed books. A Paper pilot may still show its own book and
broker account snapshots. The **Close session** field is the date, or
range of dates, of the daily marks used for strategy risk. Risk skips
the current regular-session bar until the provider confirms that its
market time reached the close and the response was fetched after that
close. A cached intraday bar stays provisional after the bell.

The **Account** panel at the top of the Book tab is the paper broker
account itself. Its header carries the verdict and the snapshot's time
once, in New York time with its age (`17:30 ET · 2 h ago`; hover for
the exact stamp). Under it is one line naming the masked account, its
**account type** exactly as the venue sent it, and the base currency,
then one row of four figures: cash, equity, buying power and **settled
cash**, the last in the currency the venue tagged it with. The row
becomes two by two, then one column, as the panel narrows, so no figure
is ever left alone on a row. A figure the venue did not send reads
"— not reported", never 0; "older reader" means the snapshot came from
a reader older than the field. Neither the type nor the settled cash is
interpreted.

**Positions** and **Open orders** follow, each a table when there is
something to list and one line when there is not. The venue goes on
reporting a position it closed during the day, with quantity 0, until
its next session. Those rows are not holdings: the panel leaves them out
of the table and names them, as "None held · 13 closed (qty 0): KLAC
ORCL …". The panel comes from a read-only account reader on the host,
which a timer runs every 30 minutes on weekdays from 09:00 to 17:30 New
York time. These are the broker's own figures, not the valuation on this
screen, which counts only strategy books.

The verdict, in the header, says whether to believe them:

| Verdict | When |
|---|---|
| `fresh` | none of the cases below |
| `stale` | the timer has not run since its last slot fell due, or five scheduled runs in a row produced no snapshot |
| `failing` | the last run ended in an error, a file the reader wrote is unreadable, or the snapshot is stamped in the future |
| `absent` | the reader is not installed, or has written nothing yet |

Nights and weekends hold no slots, so Friday's last snapshot stays fresh
until Monday's first run falls due. Every verdict but a plain `fresh`
shows its reason under the header, and the last attempt is shown when
it failed, was refused, or came after the snapshot. A failing reader's
last snapshot is still shown, with its age. **Refresh** asks the reader for a snapshot
now. The reader's own guard can refuse, near the pilot's scheduled runs:
the gateway does not accept new connections for a few minutes after any
disconnect, so a refresh there could cost a pilot run its connection. A
refusal shows its reason and when the next snapshot is allowed. The panel
is paper-only; the live window refuses it by name.

### Covariance baselines (development increment)

The Drivers tab compares sample covariance, EWMA (63 complete-observation
half-life), and 50% shrinkage toward the sample diagonal on the same dated,
complete-case history and signed covered exposures. It reports observation
counts, weight-based effective sample size, daily value sigma and annualized
volatility relative to covered gross exposure. At least 60 complete observations
are required; missing estimates retain their reason rather than becoming zero.

Effective sample size measures weight concentration, not independent market
samples. Shrinkage preserves each asset's sample variance. Valuation units and
partial-book coverage follow the existing screen; no FX conversion is introduced.
These descriptive estimates have no out-of-sample calibration and do not select
an estimator, replace VaR/ES, or affect trading limits. Older Agents show an
explicit unavailable state. This is a development-branch feature until Fleet and
its Agent are separately built and deployed.

### Economic / style attribution (development increment)

Drivers can also show a historical economic/style factor fit, retaining PCA and
the existing risk measures. Each asset's excess return is split into a fitted
intercept, named factor exposures and a residual. The intercept is not evidence
of true alpha, and no significance test or trading decision is inferred.

The market-data Agent reads an optional `risk-factors.json` in its configured
research directory. The daemon does not read this file. Prepare a pinned daily
French five-factor archive with the offline converter:

```sh
python3 tools/qe-french-factors.py /datapool/path/french-5-daily.zip \
  --retrieved-at 2026-12-06T14:48:36.948730+00:00 \
  --output /datapool/path/risk-factors.json
```

For a remote fleet, set **CONN → Local research → Risk factors JSON**
(`risk_factors_path`) to the local copy of this artifact. This avoids changing
the remote `research_dir` used to list backtest reports. A nonempty explicit
path is authoritative: a missing/bad file reports its error and never silently
falls back to another source. Empty preserves the older research-directory
lookup. Updating this local path reconnects the local market-data Agent only.

The retrieval time must be the actual captured time for those source bytes.
The converter refuses overwrite and converts percent to decimal exactly once.
The source is optional: no file or a malformed source shows its reason and does
not prevent the existing risk screen from loading. Preparing a research file
does not activate it in the current Agent or install a new build.

The panel requires 252 common daily sessions and full-rank factors, reports the
actual source window, excluded book dates, portfolio exposures and factor versus
residual variance shares. Full residual covariance is retained; a diagonal-only
specific-risk approximation is shown for comparison. Current exposures applied
to old return histories are a historical risk lens, not the book's realized PnL.
Factor betas are available in the payload; asset intercepts and fit R² appear
under the source/limits disclosure.

French histories are current revised ex-post data, not a point-in-time feature
source. The first archived source ends on 2026-09-30; when it ends before the
book's history, the panel explicitly labels an older attribution window. Equity
style factors cannot represent every rates, credit, commodity or crypto risk.
Comparable return currencies/bases must be established before operational use;
this increment adds no FX conversion. The schema-2 factor file explicitly
identifies USD. Each asset history must independently report USD in the same
chart response; unknown or different currencies refuse the factor fit. Cached
histories retain their original currency metadata. Legacy factor inputs without
this currency contract must be regenerated from their pinned archive; they are
not silently treated as USD. No forecast, VaR/ES replacement, automated
model selection or change to pilot limits/orders is implied.

#### Appraisal ratios

The attribution panel shows full-period and calendar trailing **12M / 24M /
36M Appraisal Ratios**, with monthly checkpoints and the latest endpoint. Every
window refits its own intercept and exposures using only dates up to that
endpoint. Full period means the available common source history, not the
strategy's lifetime. RISK's history selector defaults to **2Y**; select **5Y**
to supply a 36M window. This changes the historical sample across RISK, not
daemon limits.

For daily regressions, `AR_annual = sqrt(252) * alpha_daily / sigma_epsilon`.
The residual estimate uses `SSE / (n-k-1)` with `k` factor slopes plus an
intercept. It is not the alpha standard error, total portfolio volatility,
CAGR, or benchmark tracking error. Square-root annualization is a convention,
not a correction for residual serial dependence. No significance or confidence
interval is inferred from AR alone. See [NBIM's methodology, section 2.1.4](https://www.nbim.no/contentassets/fd871d2a4e2d4c1ab9d3d66c98fa6ba1/factor-and-risk-adjusted-return.pdf).

FF5 uses the explicitly named `Mkt-RF`, `SMB`, `HML`, `RMW`, `CMA` return
columns; FF5+UMD additionally requires a supplied `UMD` series. Other supplied
sets are labelled **Configured factors**. Missing models, rank deficiency,
nonfinite results or numerically zero residual risk have explicit unavailable
reasons. A rolling window must reach its calendar boundary and contain at
least 200 complete sessions per year; shorter history is never relabelled as
24M or 36M.

These are **fixed current-book, price-return diagnostics**, including
cross-asset residual correlations. They are not the actual strategy's historical
selection or execution record. **Active AR** remains unavailable without a
dated cohort benchmark and fixed factor specification. **Net AR** remains
unavailable without actual strategy NAV, changing historical holdings, cash
and execution costs. The current holdings are not substituted for either input.
Existing Agents without appraisal output remain compatible and show an
unavailable notice.

## 9. F6 EXEC — what is working at the venue, and what it cost

EXEC is the screen that was F4 TRADE, unchanged, with the pilot's
execution cost added. `/trade` still opens it.

Working orders, scheduled slices, fills, and activity for running daemon
books — plus read-only **Paused** and **Pilot** panels for books with no
daemon socket. A pilot panel shows its phase (`dry run` or `trading`),
its realized execution cost per session (the same table as the pilot's
own page), each scheduled unit's last run/exit/retries, and its
counters, and states plainly that Fleet cannot cancel the pilot's
orders. The cost table has one more column here: each session's
slippage against the deployment gate's **22 bps minimum stress
floor**, the least slippage `python/qe_deploy/gate.py` lets a policy's
stress scenario assume. A policy may set a higher floor, and the gate
holds one figure to it, the forward trial's notional-weighted realized
slippage, not each session; a session over 22 bps is a warning about
that figure, not a gate result. A session reads `over the floor by …`
in red, `under the floor by …`, or `unmeasured` when the receipt has
no figure for it; an unmeasured session is never counted as under. A
partial figure, or any figure on a stale receipt, says so beside its
side. When
no running book in the fleet has a daemon socket, EXEC reports that
explicitly rather than showing a connection error.

EXEC is read-only. It had cancel and kill controls until 2026-12-07;
they were removed because they reached nothing — on the host that day
`qe_daemon` was inactive, no instance in either collector manifest
named a `control_socket`, and the pilot has no control socket. A
daemon's kill switch, if one was tripped on the host, still shows in
the schedule state. To stop a strategy or cancel what is working, use
the host: `qe_daemon kill --yes` and `qe_daemon cancel-all --yes`, or
the venue by hand.

## 10. F4 ALPHA: ANLZ — the news and LLM analysis pipeline

A separate service on the host reads news feeds, filings and quotes,
asks a model to read what it collects, and records what the model said
next to what the policy did with it. ANLZ is the window onto that
service. It replaced a web page the service published on the LAN.

Everything on the screen comes from one snapshot the service writes on
a one-minute timer, and the screen adds no judgement of its own: no
sentiment score, no aggregate confidence, no "the pipeline is
healthy". What it adds is the thing the old page structurally could
not show — **the difference between a quiet pipeline and a stopped
one.** That page was rendered *by* the publisher, so it was fresh by
construction; a reader could not tell a slow news day from a dead
collector.

So the first two things ANLZ says are about the snapshot and not about
the news:

- **the pipeline's own age**, from the publisher's `generated` stamp.
  Past fifteen minutes it says so, and names the publisher rather than
  the news. A snapshot carrying no stamp reports that its age is
  *unmeasured*, which is neither fresh nor stale.
- **the five worker states** — `collect`, `verify`, `analyze`,
  `quotes`, `paper` — as `systemctl --user is-active` reported them. A
  role the snapshot never mentioned reads `absent`, not `active`: a
  worker dropped from the publisher's list would otherwise just stop
  having a badge, and four green badges read as fine.

That strip sits above the tabs and does not scroll, because it
qualifies all of them: every number below is only as good as the
snapshot's age and those five states.

The rest is seven tabs (`[` / `]` or `1`–`7`), not one column, grouped by
the question being asked:

| Tab | What it answers |
|---|---|
| **Readings** | events with completed model readings, list on the left and full detail on the right |
| **Archive** | every collected news/filing event, including pending, filtered and expired items |
| **Signals** | what came out — symbol signals, the paper observation ledger with each row's SPY-relative outcome, and the LLM-versus-cohort edge with its SE and t, marked as no estimate below 30 rows a side; each experiment restarts at zero on deploy |
| **Sources** | what goes in — feeds (failing first) and the latest quotes |
| **Reference** | reference metrics and coverage |
| **Event cohort** | cohort summary across collected events, with each row's SPY return and long-minus-SPY outcome |
| **Pipeline** | the machine — counters, model-call budget, admission reasons, verification, and raw snapshot |

In **Readings** and **Archive**, `j` / `k` walks events and `Enter` (or
**Open in browser**) hands the article to your default browser — the
window itself refuses anything that is not an `http(s)` link, by scheme,
before the browser is reached.

Two things the screen is careful to say plainly. A verified
publication time means the publisher *states* it, not that the story
is true. And `paper` is an observation ledger — simulated at a fixed
notional with commission and slippage, read by nothing, an input to
nothing that trades.

It is read-only in the strongest sense available: nothing here places
an order, and the browser or the window being closed changes nothing
about what the service does.

## 11. F7 PORT — what portfolio construction produced

PORT shows the output of `qe_construct`, EPIC-118's offline portfolio
construction kernel (`tools/construction/README.md`). It reads
**Construction outputs**, a directory on this Mac set in CONN (config
key `portfolio_dir`). The local agent answers. The host agent refuses
the `portfolios` op by name, because `qe_construct` runs here and not
there. An unset, missing or unreadable directory is shown as
**unavailable** with the reason. That is not the same as a directory
with no outputs in it.

Every `.json` under the directory, down to six levels as BCKT walks, is
either an `<out>` or `<out>.refused.json`. Input contracts kept beside
them (`qe-alpha-forecast/1`, `qe-holdings/1` and the rest) are listed as
inputs, not outputs. `qe_construct` deletes both files when a run starts
and publishes one when it ends, so each `<out>` is in one of four
states:

| State | On disk | PORT shows |
|---|---|---|
| portfolio | `<out>` | the portfolio |
| refused | `<out>.refused.json`, exit 2 | the code, the message, the exit code, the five input hashes (first 8 characters, or "not read"), the engine version and the build |
| usage error | `<out>.refused.json`, exit 64 | the same record, under its own heading: the command line was wrong, and nothing was judged |
| never ran, or crashed | neither file | that. The two cannot be told apart on disk |

A listing cannot see an `<out>` with neither file, so the last state
appears when you ask for one by name: `/portfolio?out=<path relative to
the directory>`.

**A portfolio** shows, in `asset_order`:

- the run id, decision, holding window, phase, engine version and build.
  A build whose `tree_state` is not `clean` is flagged;
- each asset's current weight beside the continuous and filtered
  targets and their trades. The output has no current weights of its
  own; current is the target minus the leg's Δ. A trade too small to
  show at two places is shown to two significant figures, so a real
  trade never reads 0.00 %, and one no larger than the weight error
  bound is greyed;
- the cash layers (before cost, after cost, settled cash shortfall) and
  `execution_solvency`, which is `not_assessed` in Phase 1;
- the objective terms, turnover and the suppressed trades;
- the certificate. Its `weight_error_bound` limits how many digits of a
  weight mean anything. When the bound was not finite the file has
  `null`, and PORT says **no bound (non-finite)**, never 0;
- the five input hashes.

If any governance flag is false, in `combined` or in any one input, a
banner reads **research output, not deployable** and names each false
flag. Every Phase 1 output has one.

**A refusal** shows its code as written. The codes in the README's
table get a one-line meaning. `WindowNotTradable` means an Alpha or Risk
window is `close_to_close`: it counts the move from today's close to
tomorrow's open, which a portfolio filled at tomorrow's open cannot
earn. A code this build does not know is shown as written, with no
meaning attached.

**What PORT will not draw.** The agent parses both files strictly. A
`schema` other than `qe-target-portfolio/1` or
`qe-construct-refusal/1` is refused by name, and a refusal record it
cannot read is shown as unreadable, not as "never ran". The same goes
for a missing, unknown or repeated key, or weights that do not line up
with `asset_order`. Finding both files for one `<out>` is a contract
violation: PORT names both paths and shows neither. An `out` asked for
by name that leaves the directory, through `..` or a symlink, is refused.

The list says when the directory was listed and when each output was
written. When a refresh fails while a listing is on screen, a red line
above it says when the refresh failed and when the listing still shown
was read. Amounts carry no currency symbol, because the output names
no currency.

## 12. Keyboard

Every action in the window is reachable from the keyboard, and the
shortcuts follow one uniform grammar across all ten workspaces.

### Workspaces

| Key | Chord | Workspace | Route |
|---|---|---|---|
| `F1` / `⌘1` | `g l` | PLAN | `/plan` |
| `F2` / `⌘2` | `g f` | FLEET | `/fleet` |
| `F3` / `⌘3` | `g i` | INSTANCE | `/instance` |
| `F4` / `⌘4` | `g a` | ALPHA: tabs BCKT, FCTR, ANLZ | `/alpha/backtests`, `/alpha/factors`, `/alpha/news` |
| `F5` / `⌘5` | `g r` | RISK | `/risk` |
| `F6` / `⌘6` | `g e` | EXEC | `/execution` |
| `F7` / `⌘7` | `g o` | PORT | `/portfolio` |
| `F8` / `⌘8` | `g m` | MARKET | `/market` |
| `F9` / `⌘9` | `g p` | MAP | `/map` |
| `F10` | `g n` | CONN | `/settings` |

The deployment plan comes first, then what is running (`F2`–`F3`), then
the four engines of portfolio construction (`F4`–`F7`: alpha, risk,
execution, the portfolio), then the market screens (`F8`–`F9`), and the
connection settings you set once (`F10`).

PLAN and PORT are described in their own sections. ALPHA's three tabs are the screens BCKT, FCTR and ANLZ had as
their own workspaces; `{` / `}` step between them, because those
screens already use `[` / `]` and `1`–`9` for their own tabs and lists.

The bar was regrouped on 2026-12-07. The old routes move rather than
404: `/backtests` → `/alpha/backtests`, `/factors` → `/alpha/factors`,
`/analysis` → `/alpha/news`, `/trade` → `/execution`, keeping any
`?path=` a report link carries. `g t`, `g b` and `g c` reach nothing
now; `g e`, which was EDIT's, opens EXEC.

`Tab` / `⇧Tab` cycle workspaces in that order. On default macOS settings
bare function keys send media keys and `⌘`-digits stop at 9, so the
`g <letter>` chords always work — even with vim motions turned off — and
are the direct way into `F10 CONN`.

### Unified screen controls

| Key | Action |
|---|---|
| `[` / `]` | previous / next sub-tab (or factor / deployed book) |
| `{` / `}` | previous / next ALPHA tab (BCKT, FCTR, ANLZ) |
| `1`–`9` | jump directly to sub-tab 1–9 on the active screen |
| `j` / `↓`, `k` / `↑` | next / previous row (walks the rendered order and scrolls into view) |
| `g g` / `G` | first / last row (when vim motions are on) |
| `Enter` | open or activate the selected row |
| `/` | open the inline find bar for the active list; `↑↓` / `^N` `^P` step matches, `Enter` keeps the query, `Esc` cancels |
| `n` / `N` | next / previous match of the last `/` search (vim motions) |
| `⌘F` | focus the screen's filter box (`INSTANCE`, ALPHA's `BCKT` and `FCTR`), or open the inline find bar elsewhere |
| `.` or `⇧F10` | open the action menu for the selected row (`↑`/`↓`/`j`/`k`/`Home`/`End`/`Enter`/`Esc`/`Tab` inside every menu) |
| `⌘K` or `:` | command palette (searches commands, books, symbols and reports; supports `↑`/`↓`, `^N`/`^P`, `^J`/`^K`, `Home`/`End`) |
| `⌘S` | save settings (`CONN`), including while typing in a field |
| `⌘O` | choose the local results directory, whose `out/` BCKT and FCTR read |
| `⌘L` | lock the window immediately |
| `?` | toggle the generated key reference (scrollable with `j`/`k`/`↑`/`↓`/`PageUp`/`PageDown`; also holds the **vim motions** toggle) |
| `Esc` | close overlays/menus/find bar, clear or leave a filter/input field, or reset chart zoom/measurement |

Global `⌘` shortcuts (`⌘K`, `⌘S`, `⌘L`, `⌘O`, `⌘F`, `⌘1`–`⌘9`) remain
active while focused inside text fields. Inside filter boxes, `Enter` or
`↓` drops focus back to the filtered list, and `Esc` clears a non-empty
filter before blurring.

## 13. When something looks wrong

A few readings that are not bugs, in rough order of how often they
come up:

- **"Not yet compared" after an off-hours restart.** Reconciliation
  is market-hours-only; that is the designed UNKNOWN. Check
  `reconcile_passes ≈ uptime/60`.
- **A paper book's prices look ~15 minutes stale.** They are.
  `ibkr-paper` is IBKR market-data type 3, so the 16:00 evaluation
  ranks on roughly 15:44 prices.
- **A refused daemon restart.** The historical-data farm gates it.
  One historical request — the probe — is the fix, not restarting IB
  Gateway. A TWS 2107 notice does not mean the farm is dead.
- **The daemon shows as gone while it keeps trading.** The
  observation channel and the trading channel are deliberately
  independent. A dead SSH forward takes out the first and not the
  second.
- **A book reads neither healthy nor unhealthy.** `healthy` is
  three-valued. A book whose operational state is fine but whose
  valuation is not being refreshed *because the exchange is closed*
  reads unknown, not bad, and carries a note saying so. A genuine
  fault is still red, and the note names which input failed — see the
  [dashboard API](dashboard-api.md#where-the-three-buckets-come-from).
- **Every number reads zero.** Check whether it is an *absent* zero
  or a *measured* one. Fleet draws the three cases differently — no
  source, source present but silent, and a real zero — precisely
  because a default that returns `0` is indistinguishable from a
  measurement that found nothing.

---

## See also

- [Download](download.md) — the published build and the quarantine command
- [Install & setup](install.md) — what is published, and broker credentials
- [Architecture](architecture.md) — what runs on the host
- [Safety model](live-trading-safety.md) — what stands between a config and an order
- [Deployment gate](deployment-gate.md) — what has to be true before a live book exists
- [Dashboard API (read-only)](dashboard-api.md) — the same contract, over HTTP
