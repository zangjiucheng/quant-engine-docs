# IBKR paper-trading verification

End-to-end smoke test against a real IB Gateway paper account: can
this machine reach the venue, read account truth, and get an order
filled. Not CI-able — it assumes IB Gateway is installed and you have
paper credentials.

Use **`qe_order_probe`** for a one-shot broker round trip with text output
that can be retained as verification evidence. This command submits an order;
run it only against the intended paper account.

`qe_order_probe` and `qe_account_snapshot` are built from the private source
tree and are not distributed, so this page records how the paper path is
verified rather than a procedure for readers to run.

## Prerequisites

- IB Gateway (recommended) **or** TWS Desktop installed.
  Gateway download: <https://www.interactivebrokers.com/en/index.php?f=16457>
- Paper account credentials (free; sign up at
  <https://www.interactivebrokers.com/en/index.php?f=46385>).
- `qe_order_probe` (and, for the recurring read in Phase 2,
  `qe_account_snapshot`) built for the machine that runs them.

## Phase 1 — Gateway configured and listening

1. Launch IB Gateway. Pick **Paper Trading**. Log in.
2. In Gateway: `Configure → Settings → API → Settings`.
   - Enable `ActiveX and Socket Clients`.
   - Set `Socket port` to **4002** (the default for paper Gateway).
   - Add **127.0.0.1** to `Trusted IP Addresses`.
   - Untick `Read-Only API`.

**Pass:** Gateway is listening —
`nc -z 127.0.0.1 4002 && echo OK`.

**Fail modes:**

- `Connection refused` — Gateway not running, or listening on
  another port. 4001 is *live* Gateway; getting this wrong is how a
  probe aimed at paper reaches real money, which is why
  `qe_order_probe` refuses any port but 4002 without `--submit`.
- Saturday ~01:00–05:00 ET: "Unrecognized Username or Password" is
  IBKR's maintenance window, not your credentials. The gateway never
  retries by itself.

## Phase 2 — Read account truth (submits nothing)

```bash
qe_order_probe --query
```

**Pass:**

- An account id, and it starts with `DU` — the paper prefix. A `U…`
  account here means the Gateway is logged into real money.
- Net liquidation, positions and open orders print without error.

**Fail modes:**

- Exit 4: socket connect or TWS handshake failed. Phase 1 is not
  actually done.
- Account id missing: the Gateway accepted the socket but has not
  finished its own login. Wait for it to show connected; a cold-start
  login that never completes needs a container/app restart.

`qe_order_probe` places an order whenever `--query` is left off. For a
recurring read of the account, use **`qe_account_snapshot`**, which has
no order path at all:

```bash
qe_account_snapshot --out-dir DIR --guard guard.json
```

It writes `DIR/latest.json` (schema `qe-account-snapshot/1`: summary in
the base currency, every position, every client's open orders) and adds
one line per run to `DIR/attempts.jsonl`.

Before it replaces `latest.json`, a successful run appends the same
document, on one line, to `DIR/history.jsonl`. That file is the account's
history: lines are only ever appended, a refused run adds nothing, and
a run that cannot append fails without touching `latest.json`. A run
that appends and then fails to write `latest.json` logs `error` with its
line already in the history, so the history can be ahead of
`latest.json` but never behind it. At the timer's 18 slots a weekday it
grows by about 1 KB a line, roughly 5 MB a year. To read it as a daily equity series:

```bash
tools/qe-account-history.py --dir DIR          # or --json
```

It prints the last snapshot of each New York day, its equity and the
change against the previous day with a recorded equity, with that day's
date and the New York clock time of both snapshots. A weekday with no
snapshot is printed as a gap, and a change it cannot measure (no equity,
another account, another base currency) is n/a with the reason. An equity
of exactly 0 counts as no equity: the adapter writes 0 when IBKR sent no
`NetLiquidation`. The daily report's Account line shows the same change
for the report day; it runs at 17:00 and the reader until 17:30, so it
usually compares the report day's 16:30 or 17:00 snapshot with the
previous day's 17:30, and says so.

The document also carries `account_type`, `settled_cash` and
`settled_cash_currency`. They come from a second read-only request,
`reqAccountSummary` for the tags `AccountType` and `SettledCash`, because
`SettledCash` is an account-summary tag and not one of the keys
`reqAccountUpdates` documents. Each is recorded exactly as the venue sent
it, and nothing maps the account type to cash or margin. A tag the venue
did not send, or sent as something other than a number, is `null`, never
`0` or `""`. A snapshot written before these fields existed has no such
keys, and the readers show that as "not recorded" rather than as the
venue's silence. If the summary request fails, the whole run fails and
`latest.json` is left as it was. The guard file lists the times
other Gateway clients connect. The run is refused (exit 3) within the
guard's margin of any of them, and for a few minutes after its own last
connection, because the Gateway refuses new connections for about five
minutes after any client disconnects. `--check` prints the guard's
answer without connecting. `--no-guard` skips the guard, for manual use.
On the deployment host, the reader's installer writes the guard from the
other clients' installed timers and schedules the reader on a weekday
timer.

## Phase 3 — The order that would be sent

```bash
qe_order_probe --dry-run --symbol INTC --side buy --qty 1
```

**Pass:** it prints the contract, side and quantity and exits 0
without opening a socket. Read the line before the next phase —
this is the last point at which nothing has been sent.

## Phase 4 — A real paper fill

```bash
qe_order_probe --symbol INTC --side buy --qty 1 --wait 30
```

This **submits a market order** on the paper account. One share of a
liquid name, during market hours.

**Pass:**

- Exit 0, and the probe prints the fill price and quantity.
- The same order appears in Gateway's `API → Orders` pane.
- `~/Library/Application Support/qe_dashboard/orders.jsonl` appends
  `submit_attempt` and `submit_accepted` rows. (That directory keeps
  the old name on purpose — see
  [Credentials security](credentials-security.md).)

**Fail modes:**

| Exit | Meaning | What to check |
|---|---|---|
| 5 | `submit_order` rejected | the broker's reason in the probe output; a `Read-Only API` tick in Gateway produces this |
| 6 | submitted, no fill within `--wait` | outside market hours, or the symbol's exchange is closed. The order may still be working — check Gateway |

Then flatten it by hand in Gateway. The probe does not sell back what
it bought, and nothing in this repo cancels or closes a position you
opened this way.

## Phase 5 — The account gate refuses a mismatch

The daemon can assert which account it expects and refuse to start
against another. That gate is what turns "logged into the wrong
account" from a silent wrong-book into a startup failure, so it is
worth seeing it fire once.

The expected account is a kwarg of the connection value, not of
`live(...)`: `live(expected_account = ...)` is not a keyword the
language has, and `qe_run --check` exits 1 on it with
`live: unknown keyword argument 'expected_account'`. (The daemon's
internal field is named `expected_account`, which is where the wrong
spelling came from.)

1. In your smoke `.qe`, set `account = "DU0000000"` inside
   `ibkr_connection(...)` — deliberately not your account.
2. Start the daemon.

**Pass:** it refuses to start and names both accounts — the one it
expected and the one the Gateway offered — and says that the account is
why. The socket does open (the identity only arrives over it); the
session is then refused and the connection dropped, so no order, no
subscription and no market-data request is ever made.

Until 2026-11-02 that was not what you would have seen. All three
startup failures shared one line — `NEXT_VALID_ID or expected
single-account identity not verified` — which named neither account and
did not say which of the three had happened, so a slow Gateway and a
login to the wrong account were indistinguishable. The one check in
this document worth watching fire looked exactly like a timeout. The
message now states the cause and, for a mismatch, both accounts
(`src/net/ibkr_connection.cpp`, the connect deadline).

Note the guard also refuses a login that offers **more than one**
sub-account, even when the expected one is among them. That is
deliberate — it is an identity guard for a dedicated login, not a
picker — and it is why the refusal prints the whole accounts CSV rather
than the first entry.

3. Put your real paper account back.

**Pass:** it starts.

**The gate is opt-in, and inert when unset — not weaker, absent.**
`account` defaults to `""`, which means "use the first account the
Gateway offers". On an empty expected account the connect-time wait
short-circuits (`src/net/ibkr_connection.cpp:147`, and the refusal at
`:151` is likewise conditioned on a non-empty value), and
`is_connected()` at `:203-206` returns true without consulting any
account. A config that omits `account` therefore performs no identity
check at all. Arming the gate means writing an account in: either your
real one, or a literal that cannot match — which is what
`research/deploy/*.qe` is doing with `account = "UNCONFIGURED"`.

## Recording results

```bash
# Event variety in the order log
tail ~/Library/Application\ Support/qe_dashboard/orders.jsonl

# Counts by kind
grep -o '"kind":"[^"]*"' \
    ~/Library/Application\ Support/qe_dashboard/orders.jsonl \
    | sort | uniq -c
```

Capture that, the probe's own output, and any failures alongside your
changes before shipping live-broker work.

## What this page no longer verifies

Stated rather than quietly dropped, because each one used to be a
pass criterion here:

- **A resting limit order submitted and cancelled from a GUI.** There
  is no GUI that submits. Place and pull resting orders in TWS / IB
  Gateway if you want to exercise that path at the venue.
- **The kill switch blocking a new submission while leaving a working
  order alone.** This is the daemon's switch now, and it is covered
  by a test (`kill: a client's encoded frame trips the daemon's real
  switch`).
- **A broker-drift modal.** Reconciliation is the daemon's, is
  market-hours-only, and reports through `qe_daemon --status` and
  QE Fleet's F3 INSTANCE.

## See also

- [`ibkr-connectivity.md`](ibkr-connectivity.md) — Gateway setup in
  detail, ports, client ids, common errors.
- [`live-trading-safety.md`](live-trading-safety.md) — what stands
  between a config and an order.
