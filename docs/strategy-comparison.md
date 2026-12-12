# Running strategy comparisons

`scripts/qe-strategy-fleet.py` prepares independent **Linux / NixOS paper**
instances. A manifest can name any daemon-runnable `.qe`; the launcher does
not know the strategy's factor, universe or rebalance interval. It asks the
native `qe_daemon validate --json` command to bind and validate each config.
It never replaces the default `qe-daemon.service` or adopts its holdings.

## Isolation requirements

Each order-capable instance needs:

- Its own **paper account and dedicated, single-account Gateway endpoint**.
  Different client IDs on one account do not separate net positions. The
  fleet rejects both shared accounts and shared endpoints. Other independent
  trading programs must not manage that dedicated account. A new book must
  start against a verified flat account with no working orders. The launcher
  does not liquidate, adopt or migrate existing holdings for you.
- A stable `strategy_id`, absolute journal under
  `/datapool/qe-data/strategy-fleet/instances/<id>/journal`, and a pinned config.
- A separate XDG runtime directory (socket and process lock), config directory
  (order log), data directory (state and baseline), and state directory (logs).
  Merely changing `journal_dir` is insufficient. macOS ignores these XDG
  paths, so this launcher deliberately refuses macOS deployment.
- Four finite, positive risk limits. Optional declared initial entry budgets
  are checked against the gross and per-name limits. A limit is a protective
  bound, not a sizing rule or a promise that retained holdings are rebalanced.

`ibkr_connection(account = "DU...")` now acts as an **identity guard** on
both daemon connections. The Gateway must announce exactly that one account.
Missing, wrong or multiple accounts refuse startup; a changed account after
reconnect withdraws connectivity and blocks submissions. This is not a
sub-account selector: the transport still cannot filter a multi-account
Gateway's position and order streams. The empty default keeps existing
single-account deployments compatible.

## Manifest and preparation

An instance example (replace paths, hashes and account with verified values):

```json
{
  "schema": 1,
  "storage_root": "/datapool/qe-data/strategy-fleet",
  "binary": "/datapool/qe-data/strategy-fleet/bin/qe_daemon",
  "binary_sha256": "<sha256>",
  "instances": [{
    "id": "it-invvol-half",
    "strategy_id": "it-invvol-half",
    "mode": "paper",
    "account_id": "<independent DU account>",
    "config": "/absolute/path/it-invvol-half.qe",
    "config_sha256": "<sha256>",
    "entry_gross_budget_usd": 12500,
    "entry_position_budget_usd": 1666.6666666666667
  }]
}
```

Register an existing daemon with `mode: "observe"`, its actual `account_id`,
`strategy_id`, config/hash, `socket`, and absolute `journal_path`. It is reserved
against conflicts and observed read-only. It can never be launched by `run`.

```sh
python3 scripts/qe-strategy-fleet.py check --manifest /datapool/path/fleet.json
python3 scripts/qe-strategy-fleet.py prepare --manifest /datapool/path/fleet.json
```

Both commands contact no broker. `prepare` creates an immutable release with
config copies, wrapper/client source, hashes and per-instance service units.
It does **not** install or start them. A changed config needs a new release;
do not overwrite an existing book's journal or reuse an ID for another test.

### An observer-only release

`prepare` validates every config with the pinned `qe_daemon`, so it cannot
cut a release while that binary refuses a config the manifest observes. For
a collector change in that case, `scripts/fleet-observer-refresh.py` copies
the running release instead:

```sh
python3 scripts/fleet-observer-refresh.py --from <running release dir> \
    --change "<what changed>" --approval "<reference>" [--drop-instance <id>]
```

It refuses unless the running release still matches its `receipt.json`, the
release's `python/` package equals this checkout's, and this checkout has no
uncommitted change to `qe-strategy-fleet.py` or `python/`. The copy gets the
checkout's committed `qe-strategy-fleet.py`, a manifest whose paths name the
new directory, an `observer-refresh.json` record and a fresh receipt.
`--drop-instance` removes that entry from the new manifest and refuses an id
the manifest does not have. The script prints the new directory and the
files whose hash changed. It writes no unit and no observation, so
repointing the collector's unit at the new release is a separate step.

After account/Gateway setup and review, copy only the desired
`qe-paper-<id>.service` to the user systemd directory, create the parent
`/run/user/$(id -u)/qe-fleet` with mode 0700, reload systemd, and explicitly
enable/start that instance. Each service calls `run`, which repeats validation
and verifies the release before executing the pinned binary. `Restart=no`
keeps an intentional stop stopped. Do not attach the incumbent's supervisor
to a new instance without separately configuring its target and state.

On NixOS, pin the new binary's dynamic `/nix/store` dependencies and the Python
interpreter as GC roots. Do not repoint the incumbent's binary symlink just
to install a comparison instance.

To inspect one instance with the existing Python API:

```python
from qe_daemon import DaemonClient
c = DaemonClient("/run/user/1002/qe-fleet/it-invvol-half/qe_daemon.sock")
print(c.status())
print(c.book())
```

For a remote client, forward that instance's `.sock.ro` socket. Each
attachment addresses one instance. QE Fleet's F2 FLEET lists every
instance the collector observes, which is a different mechanism — it
reads files, not sockets.

## Compare records without mixing account and strategy equity

`status` reads each daemon through `qe_daemon.DaemonClient`, checks strategy
and account identity, and reports **strategy-book USD equity and cash** from
`book()`. Account NAV is never the denominator. `collect` appends the complete
snapshot to `/datapool/.../observations/comparison.sqlite3`, protected against
UPDATE/DELETE, and atomically publishes `observations/status.json`. That file
names the manifest the run read, as an absolute path in its `manifest` field.
QE Fleet and the dashboard API read the manifest from there and have no
manifest setting of their own. A status file without the field comes from an
older collector. They report it by name rather than guess a path, and the
fix is a new collector release.

Optional `shadow_sources` entries have `id`, `status` and `ledger` absolute
paths pointing to a risk-weighting observer. All virtual books are imported
read-only with their phase/cost IDs intact. Their last completed daily marks
and synthetic interest are labelled separately from broker-paper snapshots.
Unavailable or stale sources are visible; no missing return is filled with 0.

A source with `"kind": "variant-intents"` is an observer that records target
weights per variant rather than books. Each variant is a row with no equity,
and all of a source's variants share one `comparison_group`, the source `id`,
so QE Fleet shows them as one experiment family.

A shadow row names the basis of **both** its cash numbers, because they
do not share one. `cash_usd` is the last completed session mark, and
`cash_basis` says which; `checkpoint_cash_usd` is the same book's cash
at the current checkpoint, which may be later, and `positions_basis`
labels the position list the same way. A mark-basis cash beside a
checkpoint-basis position list can look arithmetically impossible
without being wrong — it is two measurements of different moments.
Only one of the two used to be labelled.

### A book paused on purpose

An entry may carry `paused: {"since": "<ISO 8601 with a zone>", "reason":
"…", "approval": "<ctx key@rev or other reference>"}`. `check` refuses it
unless all three are present. While the daemon is down (its socket is absent
or refuses the connection), the row is `status: "paused"` and carries
`paused_since`, `paused_reason` and `paused_approval` with no figures. QE
Fleet shows it as PAUSED, in a bucket of its own, does not list it as
needing attention, and asks its socket nothing. A timeout, or a reply that
fails the identity checks, means some process is listening, so those still read UNAVAILABLE.

If a daemon does answer on a paused book's socket, the book is measured as
usual and its row gets `attention: [{"token": "paused_but_running", …}]` and
`healthy: false`. It was started during the pause, or rolled back without
editing the manifest. Remove `paused` from the entry when the pause ends.

### The broker-paper pilot

An entry with `mode: "pilot"` names the T103.3 pilot's state directory and a
`variant-intents` shadow source to price it with:

```json
{"id": "pilot", "mode": "pilot", "strategy_id": "…", "account_id": "DU…",
 "state_dir": "/home/…/.local/share/qe_pilot/state", "price_source": "voltiming"}
```

Nothing is opened but files: `book.json`, the tails of `journal/` and
`dryrun/events.jsonl`, `alerts/<job>.last`, `.exit` and `.retries`, and
`shadow_mismatch.json`. Equity is the book's shares at the newest close in
the source's `bars` table that every held symbol has, plus settled cash and
pending sales, with `mark_day` naming that close. A missing price leaves
`equity_usd` null with the reason in `mark_basis`. `pilot_phase` is
`trading` once the live journal has a row and `dry_run` before. The row
asks for attention, through the same `attention` list, on
`shadow_mismatch`, `last_run_failed` (a unit whose recorded exit is not 0)
and `no_recent_run` (a session open for 30 minutes with no run since the
previous one). A pilot entry may share its paper account with another
entry, because it keeps its own book inside that account. The
account-uniqueness check allows this for `mode: "pilot"` only, and the
pilot's `strategy_id` must still be unique. It is compared only within its
own `broker-paper-pilot` group.

#### What the pilot's execution cost

Every weekday at 18:30 the evening unit (`scripts/qe-pilot-evening.sh`)
measures the live journal, once one exists, with
`tools/qe-realized-cost.py --sessions-json <state>/realized_cost.json`. The
receipt has one block per session that sent an order and a total. Each
block holds fills, orders, filled notional, partial fills (orders filled in
more than one execution), rejects (rejected orders plus failed
submissions), slippage and commission. The reference price is that
session's open from the shadow ledger's `bars` table, the same ledger the
decision reads, so nothing new is fetched. The shadow stores each bar once,
when it first sees it. The model is the pilot's own `pilot_model()`: 3 bps
slippage, and 10 bps commission plus $1 per order. A test holds the
evening's flags to it. The receipt is rebuilt whole from the journal and
the ledger each evening, so a re-run writes the same bytes. A session
whose open the shadow had not stored yet is measured again the next
evening.

No figure that could not be measured is written as 0. Slippage reads
`no_reference` when the ledger has no open for that session. Commission
reads `no_fee_rows` until the venue reports a fee. Both read `no_fills`
for a session whose orders all failed. Either reads `partial` when only
some fills or orders could be priced.

The collector carries the receipt on the row as `pilot_cost`, with a
`state` that also covers the receipt itself. `no_fills` means no live
journal yet, or a journal with no fill in it. `no_receipt` means the
evening has not measured the journal yet. `stale` means the journal has
grown since the receipt measured it: the receipt records `journal_bytes`,
and its numbers are still shown, marked stale. `unreadable` and `measured`
complete the set. Once the evening job has run since the journal last
changed, `no_receipt`, `stale` and `unreadable` raise
`realized_cost_unmeasured` attention. So between the 09:30 fills and the
18:30 measurement, a missing receipt is expected and raises no alarm. The
daily report's Pilot line, the monitor page's Pilot panel (`fills`,
`slippage`, `commission`), and QE Fleet's F6 EXEC desk and pilot instance
screen all read `pilot_cost` from the row.

The pilot's orders come from `qe_pilot_exec`, an executor for this one
SPY/SHY strategy rather than a general one. Like `qe_daemon`, it is built on
the Linux host it runs on and is not published. Its commands:

- `init` records the account's existing SPY/SHY as a baseline and writes a
  fresh book.
- `plan` runs before the open. It refuses a Gateway account that is not a
  `DU…` paper account or differs from `--account`, a running `qe_daemon`,
  another Gateway client, an account whose positions differ from the
  baseline plus the pilot's book, foreign working orders and an unresolved
  shadow mismatch. It then plans the session from a decision file that
  `tools/qe-pilot-targets.py` writes. With `--submit` it sends MKT DAY
  orders and collects their fills.
- `collect` replays the day's executions and closes the session.
- `executions` asks the Gateway for today's executions of the pilot's client
  id and prints them. It sends no order and writes nothing.
- `status` prints the book, the baseline and the shadow gate as JSON.
  `session` prints whether a date is a session in the calendar. Both run
  offline.

Without `--submit`, nothing reaches the venue, and rows go to
`dryrun/events.jsonl` instead of the journal. `--submit` accepts only the
paper Gateway port, 4002. Exit code 3 means retry later, 4 means an operator
must act, and 5 means an incident was recorded in the journal. Run
`qe_pilot_exec --help` for every option.

The initial snapshot is not an investment return since original capital.
Comparisons must use a common forward start/end and matched phase/cost.
Do not compare the incumbent's accumulated wealth with a new flat $25k book,
combine 20 phases into one selected winner, or treat reference fills as broker
execution. The collector deliberately does not manufacture a daily Sharpe or
CAGR from five-minute/incomplete observations. Paper interest stays excluded.

`compare --manifest ...` publishes `observations/comparison.json`: period return
and sampled drawdown using only common valid observations. Broker-paper
instances form one group; shadow arms are compared only within matching
phase/cost groups and completed mark dates. With fewer than two common points
the group is pending. No CAGR, Sharpe or promotion decision is inferred.
A `variant-intents` family has no equity, so it is left out of
`comparison.json`. The observation history is append-only and keeps rows of
books the manifest has since dropped. Broker-paper and pilot groups are
formed from the manifest's current entries, and a snapshot counts toward
such a group only when its rows are exactly those entries. A book the
manifest dropped therefore no longer appears in `comparison.json`.

`compare` does not replay every five-minute snapshot. It keeps three derived
tables in the same store:

| Table | Holds |
|---|---|
| `comparison_keys_1` | For each (group, point, books) a snapshot measured, the newest snapshot that measured it. For each book's newest row with an arm, the snapshot that carried it. Its highest snapshot id is how far the tables have read. |
| `comparison_members_1` | Each (group, book) a shadow row made a group member, in the order the history first saw it. |
| `comparison_rule_1` | One row: a fingerprint of the code that fills the other two. |

Each run adds the snapshots written since the last run and then reads only
the snapshots the keys select whose books are the group's current members.
The output is what a replay of every snapshot would give. The tables never
touch `observations`.

A snapshot is read into the tables once, so tables filled by one version of
the collector are wrong for a version that keys snapshots differently. The
fingerprint guards that. It is a SHA-256 of the source text of the functions
that decide what the tables hold. When the stored fingerprint differs from
the running one, or any of the three tables is missing, the run empties all
three and reads every snapshot again, in the same transaction as the update.
A rollback to an earlier release and the roll-forward after it each cost one
such refill. So does an edit to a comment in those functions, which is the
price of never missing a real change. A refill took 10 s of CPU and 38 MB on
a copy of the host's store of 12,845 snapshots.

Dropping any of the three tables is safe: the next run refills them. Do not
edit or delete their rows, because a run cannot tell a deleted row from one
it never needed.

The speed-up holds because shadow and pilot groups are marked once per
session: their point is the mark day, so one snapshot per group and day
survives. A broker-paper group's point is the snapshot's own time, so every
snapshot is its own key. The copy of the host's store holds 6,209 such keys
for `broker-paper`, which `compare` skips today only because the manifest
names no broker-paper book. Re-add one and `compare` reads every snapshot
in which that group's books were all observed, as a full replay did. That
is slower but still correct.

`comparison.json` also carries `families`: one summary per experiment
family whose groups pair arms against a control. The collector reads the
family, cost scenario and arm from the `experiment_family`,
`cost_scenario` and `arm` fields it writes on each books-shadow row. The
control is the arm named `control`. Nothing upstream declares one, so the
name is fixed in the collector. For each cost scenario and each other arm,
the summary gives four things. `pairs` counts the phases where both books
have a period return over the group's common window. `ahead` counts the
phases where the arm's return minus the control's is above zero.
`median_difference`, `min_difference` and `max_difference` give the spread
of those differences. `groups` counts the phases in the scenario, so a
pending phase is counted there but contributes no pair. An arm with no pair
yet has null statistics, not zero. A group with no control pairs nothing.
The family also carries the observer's `observed_sessions` and
`min_sessions`:

```json
"families": {
  "risk-weighting": {
    "control": "control",
    "observed_sessions": 12,
    "min_sessions": 60,
    "scenarios": {
      "base": {"groups": 20, "arms": {
        "overlay": {"pairs": 20, "ahead": 11, "median_difference": 0.0010,
                    "min_difference": -0.0056, "max_difference": 0.0095}}}
    },
    "basis": "period return of each arm minus its control's, ..."
  }
}
```

The numbers above are illustrative. The phases of one family share one
market path, so `ahead` across 20 phases is not 20 independent samples.
The summary reports progress. It is not a promotion verdict. The
risk-weighting protocol allows no review before `min_sessions` and no
retuning on interim results. A collector older than this field writes no
`families`, and both API implementations pass that absence through as
`null`.

## Frozen inverse-vol candidate

`research/deploy/it-invvol-half-paper.qe` preserves Stage 3/4's score, IT30
universe order, top10/exit10, rebalance20, return-vol60 weighting, gross0.5,
max_weight2/30, noncompounding $25k, whole shares and next-open schedules.
Its research cost fields retain 10bp commission, 3bp slippage and $1/order;
the live ledger records actual broker fees rather than substituting those
assumptions for commission reports.
The account is deliberately `UNCONFIGURED` and port4004 is only a placeholder;
native validation passing does not mean that account/Gateway exists.

Its $20k gross / $3334 per-name caps allow room above initial $12.5k / $1666.67
entry budgets. The $2500 daily-loss cap is strategy-scoped. These additional
live protections were not simulated in the historical results and can alter
execution if they trip; journal every rejection/trip during the paper trial.
They do not change the frozen research allocator. At least61 warmup bars are
required, and completed-close decisions must execute at the next session open.
Current paper runtime requests delayed data; paper fills do not establish
real-time executable spreads or real-money slippage. Review that separately
before any funded promotion.

The existing shadow and its minimum60-session research review remain in force.
An IBKR paper pilot tests execution plumbing; it does not itself waive that
protocol or establish the return target.
