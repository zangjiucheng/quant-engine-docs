# Install & first-time setup

## Quick start — first-time user

1. [Download and install QE Fleet](download.md).
2. Launch Fleet and set the SSH host and fleet root under
   [F11 CONN](fleet-walkthrough.md#2-f11-conn-point-it-at-the-host-first).
3. For local strategy checks, backtests or factor studies, install the CLIs
   below. Choose a workspace in CONN and open it in EDIT.

Fleet can observe the host and display existing artifacts with just the app.
The local editor uses the engine CLIs to check and run strategies.

## The engine's command-line tools

Use the [published CLI archive](download.md#engine-command-line-tools) or build
`qe_run`, `qe_factor`, and `qe_creds` from the source checkout:

```bash
scripts/install-engine-cli.sh --build   # configure + build the release preset first
scripts/install-engine-cli.sh           # reuse an existing build/release/bin
```

Layout — a versioned directory nothing overwrites, and a symlink that
moves only after the new binaries have run and answered:

```
~/.local/libexec/qe-engine-<version>-g<sha>/qe_run
~/.local/bin/qe_run -> ../libexec/qe-engine-<version>-g<sha>/qe_run
```

The versioned CLI installation is independent of the application bundle.

If `~/.local/bin` is not on your `PATH` yet:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

Check it worked:

```bash
qe_run --version
```

### What it does not install, deliberately

The Linux daemon and host Agent are built on the deployment host. See
[Architecture](architecture.md#what-ships) and the
[daemon runbook](live-trading-runbook.md#putting-qe_daemon-on-path).

## Broker setup

```bash
scripts/setup-broker.sh                        # interactive
scripts/setup-broker.sh --list                 # what is configured
scripts/setup-broker.sh --check ibkr-paper     # tcp probe + creds check
```

### IBKR Gateway (`ibkr-paper` / `ibkr-live`)

Use [IBKR connectivity](ibkr-connectivity.md) for Gateway/TWS login, ports,
and market-data modes.

### Alpaca (`alpaca-paper` / `alpaca-live`)

Use [Broker credentials](broker-credentials.md) to store and check keys with
`qe_creds`. [Credentials security](credentials-security.md) describes the
credential stores.

## Verifying the install

```bash
qe_run --version                            # the CLI tools
scripts/setup-broker.sh --list              # configured credentials
scripts/setup-broker.sh --check ibkr-paper  # the broker is reachable
```

To launch:

```bash
open "/Applications/QE Fleet.app"
```

First in-app actions:

- **F11 CONN** — the SSH host and the fleet root. Nothing else reads
  the host until this is set.
- **F1 FLEET** — what is running, collapsed by comparison group.
- **F8 EDIT** — open a `.qe` from the workspace; save runs
  `--check`.
- **F7 ANLZ** — the news and LLM analysis pipeline, if that
  service is deployed on the host. Blank without it, and it says so.

## Reference

- [QE Fleet walkthrough](fleet-walkthrough.md) — every screen, in order.
- [`.qe` language](qe-language.md) — configuration and builtin reference.
- [Daemon smoke checklist](qe-daemon-smoke.md) — deployment verification.
- [Forecasting](forecasting.md) — ridge, lasso and GBDT signals.
- [Broker credentials](broker-credentials.md) — `qe_creds` usage.
