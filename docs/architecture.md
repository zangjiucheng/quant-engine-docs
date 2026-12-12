# Architecture

QE has two working environments: the operator's research machine and the
Linux host that runs paper execution, collectors and analysis. QE Fleet
connects them through an Agent on each machine. Fleet observes; it sends
nothing to a venue, and the window can close without stopping anything on
the host.

Since 2026-11-30 no strategy runs on `qe_daemon`. The incumbent book it ran
was retired that day, and the paper account is now traded by the T103.3
broker-paper pilot: `qe_pilot_exec`, started by systemd user timers on the
host, with `qe_account_snapshot` as the account's read-only reader.

## System overview

```mermaid
flowchart TB
    subgraph DESK["Operator machine — macOS"]
        UI["QE Fleet desktop"]
        LOCAL["Local Agent<br/>workspace reports, plan file,<br/>construction outputs, market data"]
        CLI["Engine CLIs<br/>qe_run, qe_factor, run from a terminal"]
        UI <-->|"stdio"| LOCAL
        CLI -->|"reports in workspace out/"| LOCAL
    end
    subgraph HOST["Deployment host — Linux x86_64"]
        REMOTE["Linux Agent<br/>observations, account snapshot,<br/>live gateway switch"]
        COLLECT["Collectors<br/>observation files under the fleet root"]
        PILOT["qe_pilot_exec<br/>T103.3 paper pilot, systemd user timers"]
        SNAP["qe_account_snapshot<br/>read-only account reader"]
        ANLZ["ANLZ workers<br/>news and reference analysis"]
        PILOT -->|"state directory"| COLLECT
        SNAP -->|"latest.json"| COLLECT
        COLLECT -->|"status.json, comparison.json"| REMOTE
        SNAP -->|"latest.json"| REMOTE
        ANLZ -->|"published snapshot"| REMOTE
    end
    UI <-->|"SSH stdio"| REMOTE
    PILOT <-->|"orders and executions"| PAPER["IB Gateway — paper"]
    SNAP -->|"read-only requests"| PAPER
    REMOTE -->|"start / stop only"| LIVEGW["IB Gateway — live"]
```

Fleet does not link the C++ engine. Its Rust app backend starts Agent processes
and routes requests to them. The Agent uses the shared Rust `qe-fleet-core`
for projections, transport and operation policy. The C++ CLIs, the pilot and
the account reader share the C++ engine library; each is a separate
executable.

## What ships

| Component | Responsibility | Distribution and lifecycle |
|---|---|---|
| **QE Fleet** | Ten workspaces, F1 PLAN through F10 CONN; sends no venue writes | Published macOS Apple Silicon application; Tauri shell with React UI |
| **Local Fleet Agent** | Local workspace reports, the plan file, construction outputs, public market data and cached projections | Bundled with Fleet; started and managed by the app |
| **Linux Fleet Agent** | Host observations, the paper account snapshot and the live gateway switch | Built and installed privately on the host; started through the Fleet SSH session; no public Linux Agent package |
| **Engine CLIs** | `qe_run` checks/backtests, `qe_factor` research, `qe_creds` credential administration | macOS (Apple Silicon, 13.3+) archive on the [download page](download.md#engine-command-line-tools), same version as the app |
| **`qe_pilot_exec`** | The T103.3 broker-paper pilot: checks its preconditions, plans the session and, only when installed with `--submit`, sends the orders | Linux x86_64; built on the host from a pinned checkout; run by systemd user timers; not distributed |
| **`qe_account_snapshot`** | Reads the paper account's summary, positions and open orders | Linux x86_64; built on the host; links no order path; weekday timer; not distributed |
| **Collectors** | Read the pilot, the shadow observers and the account snapshot, and write the observation files Fleet reads | Python services under systemd user units on the host |
| **ANLZ workers** | Collect and verify news, enrich context, run LLM analysis and maintain simulated observations | Independently supervised Python services on the host; Fleet reads their published snapshot |
| **`qe_daemon`** | Continuous strategy execution, until the incumbent book was retired on 2026-11-30 | Linux x86_64 only; still in the source tree; no book runs on it |
| **`qe_construct`** | Offline portfolio construction (EPIC-118) | Built only with the test suite; not installed, not distributed; places no orders |

Host binaries are built on the host they run on, with CPU-specific
optimization (`-march=native`). Maximum performance takes priority over a
portable server binary, so nothing on the host has a public binary or
container release. The macOS Agent stays inside the Fleet application
distribution. See [installation](install.md) and [downloads](download.md)
for what is published.

## Two Agents, two sets of paths

Both Agents run the same program, `qe-fleet-agent`, with different roles.
The operation vocabulary assigns each request to the local machine, the fleet
host, or either machine about its own files. Routing is checked again by the
Agent: sending a local market-data request to the fleet-only Agent is an error.

| Work | Local Agent | Linux / fleet Agent |
|---|---|---|
| Backtests and factors | Read reports in the workspace's `out/` | Read research artifacts available on the host |
| F1 PLAN and F7 PORT | Read the org plan file and the construction output directory on this Mac | Refuses `plan` and `portfolios` by name |
| Market screens | Fetch quotes, charts, news and universe classifications; provide market-based risk inputs | None |
| Fleet monitoring | Supply local inputs to screens that combine both environments | Read the manifest, the collectors' observation files, instance state and logs |
| Paper account | None | Read the account reader's last snapshot; ask the host for a fresh one |
| Trading controls | None | No venue or daemon writes; start and stop the live gateway session |
| F4 ALPHA → ANLZ | Rendered by the desktop UI | Read the analysis publisher's JSON snapshot and its worker states |

**A path belongs to the machine that reads it.** The workspace path, the plan
file and the construction output directory name local files; the fleet root
and analysis paths name host files. Research artifacts can exist on either
machine, so the selected source matters. A path that exists on the Mac does
not become a Linux path because it is entered in Fleet's settings.

The app keeps a session connection to each Agent rather than opening SSH for
every poll. Requests and replies use length-prefixed JSON frames with IDs.
The handshake checks the protocol and the operations required for that role;
optional operations can remain unavailable without disabling unrelated screens.
Cached snapshots carry freshness and failure information. A remembered value
is not proof that the host is currently reachable.

## Backtest data flow (`qe_run` and F4 ALPHA → BCKT)

<span id="backtest-data-flow-qe_run-and-the-f3-cmds-path"></span>
<span id="backtest-data-flow-qe_run-and-the-f8-edit-path"></span>

```mermaid
sequenceDiagram
    participant O as Operator terminal
    participant CLI as qe_run
    participant E as C++ engine and DSL
    participant F as Workspace out/
    participant A as Local Agent
    participant UI as Fleet ALPHA (BCKT tab)
    O->>CLI: qe_run config.qe --output out/stem.json
    CLI->>E: Parse strategy, load data, evaluate backtest
    E-->>CLI: Results and diagnostics
    CLI->>F: Write results.json and configured reports
    CLI-->>O: Diagnostics and summary
    UI->>A: List and read reports
    A->>F: Read report
    A-->>UI: Summary, trades and chart series
```

Fleet does not write or run strategies. They are edited as text and run from a
terminal; `--output` places the result in the workspace's `out/`, which the
Local Agent lists for BCKT. `qe_factor` uses the same strategy language and
engine components to produce factor reports. Research readers project the saved
artifacts for Fleet rather than shipping every raw per-bar array to the UI.
Running a backtest deploys nothing.

Sharing the evaluator reduces implementation drift, but does not prove that a
backtest matches a live book. Data vintages, warmup, sizing, costs, broker fills
and account constraints must still be validated. See [factor research](factor-research.md),
[results schema](results-json.md) and [safety and limitations](safety-and-limitations.md).

## Paper execution: the T103.3 pilot

<span id="live-trading-data-flow-qe_daemon-a-client-attach"></span>
<span id="live-trading-data-flow-qe_daemon-dashboard-attach"></span>

```mermaid
flowchart TB
    TIMERS["systemd user timers<br/>morning, collect, evening"] --> TARGETS["Month-end target decision<br/>from the shadow's own ledger"]
    TARGETS --> PLAN["qe_pilot_exec plan<br/>precondition checks"]
    PLAN -->|"only with --submit"| ORDERS["Paper orders"]
    ORDERS --> GW["IB Gateway — paper"]
    GW --> COLLECTRUN["qe_pilot_exec collect<br/>replays the day's executions"]
    COLLECTRUN --> STATE["Pilot state directory<br/>book, journal, decisions, alerts"]
    PLAN --> STATE
    SNAP["qe_account_snapshot"] --> ACCT["latest.json, history.jsonl"]
    STATE --> COLLECTOR["Collector"]
    ACCT --> COLLECTOR
    COLLECTOR --> OBS["Observation files"]
    OBS --> AGENT["Linux Agent"]
    ACCT --> AGENT
    AGENT --> UI["Fleet INSTANCE, RISK, EXEC, PLAN"]
```

The pilot trades SPY and SHY in a paper account. Before the open, a
target decision is computed from the shadow observer's own ledger, and
`qe_pilot_exec plan` checks its preconditions before it opens a connection:
a paper (`DU…`) account matching the one it was given, no `qe_daemon` and no
other Gateway client, the account less its recorded baseline equal to the
pilot's own book, no foreign working orders, no unresolved shadow mismatch,
and the month-end preflight. A failed check is a refusal with a named token,
and the run records it beside its exit status. Without `--submit` nothing
reaches the venue and rows go to a separate dry-run journal. `collect`
replays the day's executions and closes the session.

`qe_account_snapshot` is a separate, read-only program: it contains no order
encoder, and a test checks that none is linked into it. A guard file keeps it
away from the times other Gateway clients connect. It writes `latest.json`
and appends each snapshot to `history.jsonl`.

The collector reads the pilot's state directory and the account snapshot. It
checks that the account, less the pilot's baseline, equals the pilot's own
book, and publishes the pilot row with its runs, refusals, costs and guard
state. Fleet reads that row and the snapshot. It has no control path to the
pilot: there is no control socket, and stopping the pilot is done on the host.

Fleet's only guarded actions are starting and stopping the live IB Gateway
session, in the live window, and asking the host's account reader for a fresh
snapshot, in the paper window. The Agent role, window mode, lock and Touch ID
constrain them. Changing an IBKR client ID does not create a separate account
or isolate overlapping holdings. See the [safety model](live-trading-safety.md),
the [deployment gate](deployment-gate.md) and
[strategy comparisons](strategy-comparison.md).

## Portfolio construction (EPIC-118, offline)

`qe_construct` reads an alpha forecast, a risk forecast, cost terms, current
holdings and a problem definition, each a versioned JSON contract, plus the
pinned exchange calendar. It solves one long-only mean-variance problem for
one holding window, certifies the answer, and writes a
`qe-target-portfolio/1` document. Inputs that are misaligned, stale or dated
in the future, or a solution without a certificate, are refused by name: the
run writes a `qe-construct-refusal/1` record instead and no portfolio.

It is research tooling. It places no orders and opens no sockets, and nothing
in the pilot, the daemon or Fleet links it. F7 PORT reads its outputs from a
directory on the operator's Mac.

## News and reference analysis (F4 ALPHA → ANLZ)

```mermaid
flowchart TB
    FEEDS["News sources"] --> COLLECT["Collect and verify publication evidence"]
    COLLECT --> ADMIT["Admission, deduplication and quota gates"]
    OFFICIAL["Official structured sources"] --> REF["Reference collector"]
    REF --> STORE["SQLite facts and raw archives"]
    STORE --> CONTEXT["As-known reference context"]
    CONTEXT --> MODEL["Configured LLM service"]
    ADMIT --> MODEL
    ADMIT --> COHORT["Independent eligible-event observations"]
    MODEL --> READINGS["Validated readings and eligible signals"]
    READINGS --> PAPER["Simulated paper observations"]
    COHORT --> PUB["JSON snapshot publisher"]
    PAPER --> PUB
    STORE --> PUB
    PUB --> AGENT["Linux Agent"]
    AGENT --> UI["Fleet F4 ALPHA → ANLZ"]
```

ANLZ is a separate Python pipeline, with collect, verify, analyze, quotes, paper
and reference workers. Its publisher exposes a bounded snapshot for Fleet;
there is no Python runtime embedded in the desktop application. The UI reads
worker states, readings, signals, reference values, source coverage and evaluation
records from that snapshot.

Reference observations preserve their observation period and the time the
pipeline first received that version. New analyses freeze their input context;
a later revision must not be treated as if it was known earlier. Reference
values and derived factors are background inputs, not validated trading signals.

Independent event-cohort observations are enrolled separately from LLM selection.
They and the LLM-selected paper ledger answer different evaluation questions;
their outcomes are not interchangeable. These are simulated observations in the
analysis pipeline, not orders in an IBKR paper account. ANLZ has no link to
any order path.

Every paper and cohort row is also measured against SPY over its own entry and
exit quotes (EPIC-115). The SPY leg is derived when the snapshot is published,
from the append-only quote table, so rows closed before it existed get the same
answer and no stored row changes. A SPY quote that never came, or came later than
the row's frozen quote age, is reported as such; it is never a zero. High-confidence
negative readings open simulated shorts under the `session-v3` paper policy.
LLM skill is the LLM rows' mean SPY-relative outcome minus a baseline: the same
experiment's cohort, traded with the LLM's own long/short mix. The paired
passive-long figure is kept in the data and is not a skill measure, because it
equals the LLM row on every long entry. Each group publishes the SDs of both sides
and a two-sample (unequal-variance) SE and t for the edge; rows cluster within days,
so that SE is optimistic, and below 30 rows a side ALPHA's ANLZ tab marks the edge as not an
estimate. SPY itself is excluded from both samples, since its excess is only its
cost. Excess is a raw difference from SPY, not beta-adjusted, and short P&L ignores
borrow cost. The experiment id changes on every deploy, so each group shows when it
started and its sample restarts at zero; experiments are never pooled.

## The retired daemon (`qe_daemon`)

`qe_daemon` ran the incumbent book until 2026-11-30. It stays in the source
tree, with its `live(...)` configuration, its full and read-only control
sockets and its risk gates, and the pages that describe them are kept as
reference. Fleet no longer talks to it, and no manifest entry names a
control socket. The two runtime mechanisms below are the daemon's.

### Cross-sectional fork-join barrier (EPIC-69)

Cross-sectional evaluation batches symbols at a common bar timestamp before
ranking them. The live engine records whether the batch completed with quorum
or was forced to flush after a timestamp change or timeout. A forced flush
can use incomplete coverage; the presence of a barrier is not a promise that
all symbols were fresh. See [safety and limitations](safety-and-limitations.md)
for the research and runtime consequences.

### Disconnect watchdog state machine (EPIC-70)

The watchdog observes broker connectivity, including the separate IBKR data
and order links. A soft pause can recover when connectivity returns; a kill
trip is sticky and requires the documented recovery procedure. The daemon
can keep processing data and fills while submissions are blocked. Working
venue orders are not automatically cancelled by a trip. Thresholds and operator
actions belong in the [live-trading safety model](live-trading-safety.md), rather
than a second set of constants on this overview page.

## On-disk layout

| Location | Owned data | Reader / writer |
|---|---|---|
| Operator workspace | `.qe` strategies, local run outputs and factor reports | Written by the operator's editor and the CLIs; the Local Agent reads `out/` |
| Plan file and construction outputs | The org deployment plan; `qe_construct` documents | On the operator's Mac; the Local Agent reads them and never writes |
| Fleet application data | Connection settings and cached observations, separated by window mode | Desktop application |
| Deployment-host fleet root | Manifest, per-instance definitions and collector observations | Host-side collectors; Linux Agent reads them |
| Pilot state directory | Book, baseline, journals, decisions and per-run alerts | `qe_pilot_exec` and its scripts; the collector reads it |
| Account snapshot directory | `latest.json`, `history.jsonl` and refused attempts | `qe_account_snapshot`; the collector and the Linux Agent read it |
| Host data pool | Market datasets, analysis SQLite state, raw archives and analysis observations | Host collectors and ANLZ workers |
| Host/local credential stores | Credentials needed by the component on that machine | Native credential backend or configured protected environment |

Large persistent datasets and analysis archives belong on the host's data
volume, not the desktop system disk.

A pilot, a shadow observer and a future instance each need their own state
paths as well as broker and account policy. Distinct Agents, client IDs or
journal folders alone do not isolate an account's positions.

## Where to go next

- [Download](download.md) and [first-time setup](install.md).
- [QE Fleet walkthrough](fleet-walkthrough.md) — screens, roles and controls.
- [First factor](first-factor-tutorial.md) — author and run a local strategy.
- [.qe language](qe-language.md) — strategy and execution configuration.
- [Factor research](factor-research.md) and [forecasting](forecasting.md).
- [Strategy comparisons](strategy-comparison.md) — the pilot, observers and account boundaries.
