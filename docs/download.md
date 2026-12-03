# Download QE Fleet

<!-- qe:min-macos 11 -->
<!-- qe:min-macos-cli 13 -->

QE Fleet observes strategy instances and runs local research workflows.
The app requires an Apple Silicon Mac and **macOS 11 or later**. The bundle
is ad-hoc signed and a first launch requires the steps below.

<!-- BEGIN:release-block -->
[Download QE Fleet 0.6.1 for macOS](https://dl.jiucheng-zang.ca/qe-fleet/0.6.1/QE-Fleet-0.6.1-macos-arm64.dmg){ .md-button .md-button--primary }

| | |
|---|---|
| Version | **0.6.1** |
| Released | 2026-12-02 |
| File | `QE-Fleet-0.6.1-macos-arm64.dmg` |
| Signature | ad-hoc — **not notarized**, see below |

Or from the command line, download and verify in one go:

```bash
curl -LO https://dl.jiucheng-zang.ca/qe-fleet/0.6.1/QE-Fleet-0.6.1-macos-arm64.dmg
curl -LO https://dl.jiucheng-zang.ca/qe-fleet/0.6.1/QE-Fleet-0.6.1-macos-arm64.dmg.sha256
shasum -a 256 -c QE-Fleet-0.6.1-macos-arm64.dmg.sha256
```
<!-- END:release-block -->

Compare the downloaded file against its published SHA-256 before installing.

## Or build it yourself

If you have the repository, you do not need the download at all:

```bash
./scripts/install-fleet.sh
```

From the repository root, on an Apple Silicon Mac with Node/npm,
Rust/Cargo and the Xcode command-line tools. It builds the current
working tree, verifies and signs the bundle, then installs it at
`/Applications/QE Fleet.app`. Quit the app first and reopen it
afterward; the previous one is kept in a backup directory the script
prints. It publishes nothing and does not touch the remote daemon.

To install an already-built bundle without rebuilding, add
`--no-build`. To install somewhere else, add
`--app-prefix "$HOME/Applications"`.

## macOS will refuse to open this the first time. Here is the fix.

Install the app first — open the `.dmg` and drag **QE Fleet** onto the
**Applications** folder — then run this once in Terminal:

```bash
xattr -r -d com.apple.quarantine "/Applications/QE Fleet.app"
```

The recursive flag covers the nested executables. Open **QE Fleet** after
running the command. See [code signing](code-signing.md) for the signing model.

## What is inside

The download includes the macOS app and its local Agent. See
[Architecture](architecture.md#what-ships) for component roles and distribution.

## What it can change

Fleet can deploy a configuration, apply supported risk-limit changes, cancel
working daemon orders, and block new daemon submissions. The
[Trade controls](fleet-walkthrough.md#8-f4-trade-what-is-working-and-the-two-ways-to-stop-it)
and [editor and deployment guide](fleet-walkthrough.md#9-f8-edit-where-a-strategy-is-written-and-sent)
describe the permissions and effects of each action.

## What it will not do

The execution process submits venue orders. Fleet shows the source and age
of observations and explains unavailable measurements.

## First run

Follow [first-time setup](install.md) to configure Fleet and choose a workspace.

## Engine command-line tools

The separate Apple Silicon CLI package requires **macOS 13 or later**.
Install it to run backtests, factor studies and credential setup locally.
See [first-time setup](install.md#the-engines-command-line-tools) for the
commands and source-build option. The CLI package is ad-hoc signed.

<!-- BEGIN:cli-release-block -->
[Download the engine CLIs 0.6.1](https://dl.jiucheng-zang.ca/qe-cli/0.6.1/qe-cli-0.6.1-macos-arm64.tar.gz){ .md-button }

| | |
|---|---|
| Version | **0.6.1** |
| Released | 2026-12-02 |
| File | `qe-cli-0.6.1-macos-arm64.tar.gz` |
| Contains | `qe_run`, `qe_factor`, `qe_creds` |
| Signature | ad-hoc — **not notarized**, see above |

```bash
curl -LO https://dl.jiucheng-zang.ca/qe-cli/0.6.1/qe-cli-0.6.1-macos-arm64.tar.gz
curl -LO https://dl.jiucheng-zang.ca/qe-cli/0.6.1/qe-cli-0.6.1-macos-arm64.tar.gz.sha256
shasum -a 256 -c qe-cli-0.6.1-macos-arm64.tar.gz.sha256
```
<!-- END:cli-release-block -->

Extract and put them somewhere on your `PATH`:

```bash
tar xzf qe-cli-*-macos-arm64.tar.gz
mkdir -p ~/.local/bin && mv qe_run qe_factor qe_creds ~/.local/bin/
qe_run --version
```

If you have the source tree, `scripts/install-engine-cli.sh` does the
same thing from a local build and keeps each version in its own
directory with a symlink, so an upgrade never overwrites a binary that
is running.
