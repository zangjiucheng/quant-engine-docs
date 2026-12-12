# Install & first-time setup

## Quick start — first-time user

1. [Download and install QE Fleet](download.md).
2. Launch Fleet and set the SSH host and fleet root under
   [F10 CONN](fleet-walkthrough.md#2-f10-conn-point-it-at-the-host-first).
3. Choose the **Local results directory** in CONN; BCKT and FCTR read its
   `out/`.

Fleet can observe the host and display existing artifacts with just the app.
Strategies are written in any editor and checked and run with the engine
CLIs; Fleet does neither.

## What is published

| Artifact | How to get it |
|---|---|
| QE Fleet for macOS (Apple Silicon) | The [download page](download.md) |
| The engine CLIs, `qe_run`, `qe_factor` and `qe_creds` (Apple Silicon, macOS 13.3+) | The [download page](download.md#engine-command-line-tools) |
| `quant-engine-py`, the Python bindings | `pip install quant-engine-py`; see [Python](python.md) for the supported platforms |

The engine's command-line tools, `qe_run`, `qe_factor` and `qe_creds`, ship
as a separate archive with the same version as the app. Extract it onto your
`PATH` as the [download page](download.md#engine-command-line-tools) shows;
the [first factor tutorial](first-factor-tutorial.md) assumes they are there.

Nothing that runs on the deployment host is published either: the Linux
Agent, the paper pilot, the account reader and the retired daemon are built
on the host they run on. See [Architecture](architecture.md#what-ships).

## Broker setup

Use [IBKR connectivity](ibkr-connectivity.md) for Gateway/TWS login, ports,
and market-data modes. [Broker credentials](broker-credentials.md) describes
how `qe_creds` stores and checks keys, and
[credentials security](credentials-security.md) describes the credential
stores.

## Launching

```bash
open "/Applications/QE Fleet.app"
```

First in-app actions:

- **F10 CONN** — the SSH host and the fleet root. Nothing else reads
  the host until this is set.
- **F2 FLEET** — what is running, collapsed by comparison group.
- **F4 ALPHA → BCKT** — the backtests in the workspace's `out/` and the
  host's research directory.
- **F4 ALPHA → ANLZ** — the news and LLM analysis pipeline, if that
  service is deployed on the host. Blank without it, and it says so.

## Reference

- [QE Fleet walkthrough](fleet-walkthrough.md) — every screen, in order.
- [`.qe` language](qe-language.md) — configuration and builtin reference.
- [Forecasting](forecasting.md) — ridge, lasso and GBDT signals.
- [Broker credentials](broker-credentials.md) — `qe_creds` usage.
