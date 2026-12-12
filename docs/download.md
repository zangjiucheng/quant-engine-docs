# Download QE Fleet

<!-- qe:min-macos 11 -->
<!-- qe:min-macos-cli 13.3 -->

QE Fleet observes the paper pilot, the shadow observers and the analysis
pipeline on the host, and reads local research results.
The app requires an Apple Silicon Mac and **macOS 11 or later**. The bundle
is ad-hoc signed and a first launch requires the steps below.

<!-- BEGIN:release-block -->
[Download QE Fleet 0.6.3 for macOS](https://dl.jiucheng-zang.ca/qe-fleet/0.6.3/QE-Fleet-0.6.3-macos-arm64.dmg){ .md-button .md-button--primary }

| | |
|---|---|
| Version | **0.6.3** |
| Released | 2026-12-12 |
| File | `QE-Fleet-0.6.3-macos-arm64.dmg` |
| Signature | ad-hoc — **not notarized**, see below |

Or from the command line, download and verify in one go:

```bash
curl -LO https://dl.jiucheng-zang.ca/qe-fleet/0.6.3/QE-Fleet-0.6.3-macos-arm64.dmg
curl -LO https://dl.jiucheng-zang.ca/qe-fleet/0.6.3/QE-Fleet-0.6.3-macos-arm64.dmg.sha256
shasum -a 256 -c QE-Fleet-0.6.3-macos-arm64.dmg.sha256
```
<!-- END:release-block -->

Compare the downloaded file against its published SHA-256 before installing.

## macOS will refuse to open this the first time. Here is the fix.

Install the app first — open the `.dmg` and drag **QE Fleet** onto the
**Applications** folder — then run this once in Terminal:

```bash
xattr -r -d com.apple.quarantine "/Applications/QE Fleet.app"
```

The recursive flag covers the nested executables. Open **QE Fleet** after
running the command. The bundle and its nested Agent carry an ad-hoc
signature: it verifies, but it buys no Gatekeeper acceptance.

## What is inside

The download includes the macOS app and its local Agent. See
[Architecture](architecture.md#what-ships) for component roles and distribution.

## What it can change

Fleet sends nothing to a venue: no order, no cancel, no kill. In the live
window it can start and stop the IB Gateway session on the host, behind the
lock and Touch ID. In the paper window it can ask the host's read-only account
reader for a fresh snapshot. It does not author, run, deploy or stop
strategies; that is done with the engine CLIs and on the host. See
[F6 EXEC](fleet-walkthrough.md#9-f6-exec-what-is-working-at-the-venue-and-what-it-cost).

## What it will not do

On the host, the paper pilot submits its own orders. Fleet shows the source and age
of observations and explains unavailable measurements.

## First run

Follow [first-time setup](install.md) to configure Fleet and choose a workspace.

## Engine command-line tools

The separate Apple Silicon CLI package requires **macOS 13.3 or later**.
Install it to run backtests, factor studies and credential setup locally.
The CLI package is ad-hoc signed and not notarized, like the app.

<!-- BEGIN:cli-release-block -->
[Download the engine CLIs 0.6.3](https://dl.jiucheng-zang.ca/qe-cli/0.6.3/qe-cli-0.6.3-macos-arm64.tar.gz){ .md-button }

| | |
|---|---|
| Version | **0.6.3** |
| Released | 2026-12-12 |
| File | `qe-cli-0.6.3-macos-arm64.tar.gz` |
| Contains | `qe_run`, `qe_factor`, `qe_creds` |
| Signature | ad-hoc — **not notarized**, see above |

```bash
curl -LO https://dl.jiucheng-zang.ca/qe-cli/0.6.3/qe-cli-0.6.3-macos-arm64.tar.gz
curl -LO https://dl.jiucheng-zang.ca/qe-cli/0.6.3/qe-cli-0.6.3-macos-arm64.tar.gz.sha256
shasum -a 256 -c qe-cli-0.6.3-macos-arm64.tar.gz.sha256
```
<!-- END:cli-release-block -->

Extract and put them somewhere on your `PATH`:

```bash
tar xzf qe-cli-*-macos-arm64.tar.gz
mkdir -p ~/.local/bin && mv qe_run qe_factor qe_creds ~/.local/bin/
qe_run --version
```
