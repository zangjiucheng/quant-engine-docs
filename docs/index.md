# Quant Engine documentation

<a id="quant-engine-docs"></a>

Quant Engine runs C++ backtests and factor research, and a broker-paper
execution pilot on a Linux host. QE Fleet is the macOS app for reading
results and monitoring the host; it sends nothing to a venue. Strategies
are written in any editor and run with the engine CLIs.

## Start here

<a id="find-a-workflow"></a>

| I want to… | Guide |
| --- | --- |
| Install Fleet and connect it to a host | [Download](download.md) → [first-time setup](install.md) → [Fleet walkthrough](fleet-walkthrough.md) |
| Write a strategy or run a backtest | [`.qe` language](qe-language.md) · [Result fields](results-json.md) |
| Research factors or validate a strategy | [First factor tutorial](first-factor-tutorial.md) · [Factor research](factor-research.md) · [Walk-forward](walk-forward.md) |
| Run research from Python | [`pip install quant-engine-py`](python.md) |
| Set up a broker and verify Paper | [IBKR connectivity](ibkr-connectivity.md) · [Paper verification](ibkr-paper-verification.md) |
| Understand paper execution or assess funded readiness | [Architecture](architecture.md#paper-execution-the-t1033-pilot) · [Known limitations](safety-and-limitations.md) · [Deployment gate](deployment-gate.md) |
| Understand the architecture | [Architecture](architecture.md) · [Migration and incident history](release-history.md) |

## Internal testing access

Engine and application source is private. For access, contact
**jiucheng.zang@proton.me**.

## Maintaining these docs

See [Documentation maintenance](documentation-maintenance.md) for ownership,
validation and publishing.
