# QE Fleet walkthrough

End-to-end tour of **QE Fleet.app**: connect → watch → research →
edit → deploy.

Two sentences about what the app is for, because they explain most of
the design decisions below:

- **Strategies are authored here and run there.** Your Mac is the
  control plane; the always-on host is the execution plane. Fleet runs
  an agent on each and routes every operation to the machine that can
  honestly answer it.
- **It places no orders.** The daemon submits what its strategy
  decides. Four operations write anything at all — cancel, kill,
  deploy, apply — and the one write Fleet can send to a venue is the
  cancel, and only for a book whose manifest on the host names a
  `control_socket`. There is no order ticket, and none is planned.

---

## 0. Install

See [Download](download.md) for the published `.dmg`, or build the
working tree:

```bash
scripts/install-fleet.sh
```

Fleet shells out to `qe_run --check` and `qe_factor --check` when you
edit a `.qe` file, so install the engine's command-line tools too.
They are no longer inside an app bundle:

```bash
scripts/install-engine-cli.sh --build
```

That puts `qe_run`, `qe_factor` and `qe_creds` in
`~/.local/libexec/qe-engine-<version>-g<sha>/` with symlinks in
`~/.local/bin/`. Fleet finds them through its `qe_bin_dir` setting,
which defaults to `~/.local/bin`.

## 1. The two locks

Both are off by default and both are set on **F11 CONN**. They answer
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
operation that writes** — the four writes (cancel, kill, deploy,
apply), saving or running a `.qe` config, and starting or stopping the
live-gateway session — in the shell, not in the page. A key the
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

Then turn the setting off on **F11 CONN** if you do not want it. It is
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
- **Live mode proves presence on every write**, with the book named in
  the prompt, and never reuses the unlock's authentication. A Mac that
  cannot offer the prompt refuses the write — the opposite of what the
  launch gate does, and deliberately so: there the alternative is an app
  that will not start.

The live window also carries a permanent `LIVE` band that no screen
scrolls away, and `kill_strategy` / `deploy_strategy` require the book's
id to be typed before they are issued. Two windows side by side is the
whole risk, and a badge that scrolls off is not enough.

**A change to a live book additionally needs a current deployment-gate
verdict.** Deploy and apply are the two ops this stands in front of.
The agent reads the verdict the collector published — through the same
parser the screens use, so the gate a write is refused on is the one
you are looking at — and refuses the change when it is absent,
failing, or older than 15 minutes — three missed collection passes. An unanswered gate is not a passed
one. Cancelling and stopping are deliberately **not** gated: a gate
between an operator and the stop button is a hazard, not a control. See
[the deployment gate](deployment-gate.md) for what the verdict means.

## 2. F11 CONN — point it at the host first

Nothing else works until this screen does, so it is the first stop
rather than the last.

CONN groups its fields **by machine and names the machine in each
heading**. That is not decoration. A workspace listing taken on the
host looks exactly like one taken on your Mac, and the difference
matters enormously — so the screen never shows you a path without
telling you whose filesystem it is on.

| Lives on the host | Lives on this Mac |
|---|---|
| `fleet_root` (collector `observations/status.json` & `comparison.json`; manifest and daemon sockets are derived from `status.json`) | the `.qe` workspace |
| `analysis` (the analysis pipeline snapshot JSON) | `qe_run` / `qe_factor` (`qe_bin_dir`) |
| `research_dir` (reports from studies that ran there) | the index universe |
| — | market-data fetches |

Set the SSH host (`nixos` — one name, which auto-selects LAN or
Tailscale) and the single **Fleet root** path under Advanced settings.
The manifest in use is read-only — named by the collector in its
`status.json` — and daemon sockets come from that manifest rather than a
separate setting, so a collector release cut never leaves the app reading
a stale manifest. Fleet starts the remote agent over SSH at
`~/.local/bin/qe-fleet-agent`; deploy it with
`scripts/deploy-fleet-agent.sh` if it is missing.

Asking the wrong agent is an **error**, not a fallback. The refusal is
server-side, by operation name, in the agent's own role table.

## 3. F1 FLEET — what is running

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

## 4. F2 INSTANCE — one book in detail

Positions, working orders, evaluation rounds, the equity series and
the session's move.

No quotes on this screen, so the day column has no previous close to
compare against and renders a dash. That is the truth; **F5 MARKET**
is where quotes live. A dash is not a zero, and the two are drawn
differently everywhere in this app on purpose.

The strip above the panels carries the session's move and the serving
record: how many distinct sessions the book has reported, the first
and last, and any gap in between. Gaps are counted in weekdays, so a
weekend is not a gap and a three-week hole is not hidden by one.

## 5. F5 MARKET and F6 MAP — quotes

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

## 6. F9 BCKT and F10 FCTR — reading what the engine wrote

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

## 7. F3 RISK — what is capped and what can be lost

Three tabs (`[` / `]` or `1`–`3`), split by the question rather than by
how many panels fit on a row:

| Tab | Question |
|---|---|
| **Book** | the paper broker account, what is held, what is rejecting orders (limits/caps), paused & pilot books, and sector concentration |
| **Loss** | VaR, risk contribution, stress grid, and volatility forecast |
| **Drivers** | principal components and correlation matrix |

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

## 8. F4 TRADE — what is working, and the two ways to stop it

Working orders, scheduled slices, fills, and activity for running daemon
books — plus read-only **Paused** and **Pilot** panels for books with no
daemon socket. A pilot panel shows its phase (`dry run` or `trading`),
one line of realized execution cost against the pilot's model (the
pilot's own page has the per-session table), each scheduled unit's last
run/exit/retries, and its counters, and states
plainly that Fleet cannot cancel the pilot's orders because it has no
control socket. When no running book in the fleet has a daemon socket,
TRADE reports that explicitly rather than showing a connection error.

For daemon books, two of the four writes live here — **cancel** and
**kill** — and both need the same two gates to be reachable: the book's
manifest on the host must name a `control_socket`, and the agent's own
vocabulary must serve the operation. Until both are true neither control
renders, and the panel says which of the two gates is shut rather than
failing when pressed. The cancel is the one write Fleet can send to a
venue.

A kill switch trips the daemon's own switch over that socket. It is
one-way by contract: once tripped it stays tripped for the daemon's
process lifetime, `unkill` refuses, and clearing it is an SSH session
and a restart. The restart forces a cold warmup that can itself
refuse to start, so this is not a toggle and the screen does not
offer it as one. A trip blocks **new submissions and cancels
nothing** — working orders stay at the venue, and the panel will
never claim the book was flattened.

## 9. F8 EDIT — where a strategy is written, and sent

The workspace editor: a file tree, a `.qe` editor with syntax
highlighting, and `--check` on save.

`qe_run --check` is a parse and type-check only. It will not tell you
whether a `live(...)` config is deployable — it accepted configs that
the daemon then rejected for an unknown keyword argument. Check is a
fast no, not a yes.

Saving is confined to the configured workspace root, on this Mac. A
path that escapes it, resolves through a symlink out of it, or exceeds
the size cap is refused by the agent, by path, before anything is
written.

The other two writes are here. **Deploy** sends the checked config to
the host, and there is no "deploy from here and hope": the destination
is the directory the running daemon reads, asked of that daemon, and
the operation is served only by the host's agent. It is offered for
any `live(...)` config you have open, so the refusals that matter for
it are the host's — the daemon's own check, run there with the binary
that daemon is running, and in the live window a deployment-gate
verdict that is a `PASS` published within the last fifteen minutes.

**Apply** then pushes that config's *hot* changes into the running
gate: position cap, gross cap, daily-loss cap, orders per minute, and
nothing else. The daemon refuses every other field by name, and
refuses altogether while a scheduled slice is still working. It needs
the same `control_socket` authorisation the two stops on F4 need. A
deployed strategy does not become the running strategy this way —
that is a restart, which Fleet does not do.

## 10. F7 ANLZ — the news and LLM analysis pipeline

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
| **Signals** | what came out — symbol signals and the paper observation ledger |
| **Sources** | what goes in — feeds (failing first) and the latest quotes |
| **Reference** | reference metrics and coverage |
| **Event cohort** | cohort summary across collected events |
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

## 11. Keyboard

Every action in the window is reachable from the keyboard, and the
shortcuts follow one uniform grammar across all eleven workspaces.

### Workspaces

| Key | Chord | Workspace |
|---|---|---|
| `F1` / `⌘1` | `g f` | FLEET |
| `F2` / `⌘2` | `g i` | INSTANCE |
| `F3` / `⌘3` | `g r` | RISK |
| `F4` / `⌘4` | `g t` | TRADE |
| `F5` / `⌘5` | `g m` | MARKET |
| `F6` / `⌘6` | `g p` | MAP |
| `F7` / `⌘7` | `g a` | ANLZ |
| `F8` / `⌘8` | `g e` | EDIT |
| `F9` / `⌘9` | `g b` | BCKT |
| `F10` | `g c` | FCTR |
| `F11` | `g n` | CONN |

The order runs from money at risk outward: what is running (`F1`–`F4`),
the market it runs in (`F5`–`F7`), the research that becomes the next
thing running (`F8`–`F10`), and the connection settings you set once
(`F11`). Within research it follows the file: write it in EDIT, save,
and the result lands in BCKT or FCTR.

`Tab` / `⇧Tab` cycle workspaces in that order. On default macOS settings
bare function keys send media keys and `⌘`-digits stop at 9, so the
`g <letter>` chords always work — even with vim motions turned off — and
are the direct way into `F10 FCTR` and `F11 CONN`.

### Unified screen controls

| Key | Action |
|---|---|
| `[` / `]` | previous / next sub-tab (or factor / deployed book) |
| `1`–`9` | jump directly to sub-tab 1–9 on the active screen |
| `j` / `↓`, `k` / `↑` | next / previous row (walks the rendered order and scrolls into view) |
| `g g` / `G` | first / last row (when vim motions are on) |
| `Enter` | open or activate the selected row |
| `/` | open the inline find bar for the active list; `↑↓` / `^N` `^P` step matches, `Enter` keeps the query, `Esc` cancels |
| `n` / `N` | next / previous match of the last `/` search (vim motions) |
| `⌘F` | focus the screen's filter box (`INSTANCE`, `BCKT`, `FCTR`, `EDIT`), or open the inline find bar elsewhere |
| `.` or `⇧F10` | open the action menu for the selected row (`↑`/`↓`/`j`/`k`/`Home`/`End`/`Enter`/`Esc`/`Tab` inside every menu) |
| `⌘K` or `:` | command palette (searches commands, books, symbols and reports; supports `↑`/`↓`, `^N`/`^P`, `^J`/`^K`, `Home`/`End`) |
| `⌘S` | save settings (`CONN`) or the open `.qe` config (`EDIT`), including while typing in a field |
| `⌘O` | open a workspace directory |
| `⌘L` | lock the window immediately |
| `?` | toggle the generated key reference (scrollable with `j`/`k`/`↑`/`↓`/`PageUp`/`PageDown`; also holds the **vim motions** toggle) |
| `Esc` | close overlays/menus/find bar, clear or leave a filter/input field, or reset chart zoom/measurement |

Global `⌘` shortcuts (`⌘K`, `⌘S`, `⌘L`, `⌘O`, `⌘F`, `⌘1`–`⌘9`) remain
active while focused inside text fields. Inside filter boxes, `Enter` or
`↓` drops focus back to the filtered list, and `Esc` clears a non-empty
filter before blurring.

## 12. When something looks wrong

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
- [Install & setup](install.md) — the engine CLIs and broker credentials
- [Daemon runbook](live-trading-runbook.md) — what runs on the host
- [Safety model](live-trading-safety.md) — what stands between a config and an order
- [Deployment gate](deployment-gate.md) — what has to be true before a live book exists
- [Dashboard API (read-only)](dashboard-api.md) — the same contract, over HTTP
