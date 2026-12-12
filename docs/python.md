# Python

| Task | Interface |
|---|---|
| Observe or operate a running daemon | The standard-library [daemon client](#1-the-daemon-client) connects to its control socket. No daemon book has run since 2026-11-30. |
| Run backtests and analytics in Python | Install [`quant-engine-py`](#2-quant-engine-py-the-bindings) for native bindings. `qe.research` also calls matching CLI binaries for research exports. |

## The boundary, for both

Python starts runs and reads artifacts. Strategy evaluation runs in the
C++ per-bar loop using a `.qe` strategy.

## 1. The daemon client

Ships **in the private engine repo** at `python/qe_daemon/`, not in the
wheel. Standard library
only — it links nothing and builds nothing, so it runs from a machine
with no engine on it. That is the same property that lets the
client attach to a daemon on another host.

```python
import sys; sys.path.insert(0, "python")
from qe_daemon import DaemonClient, DaemonRefused

c = DaemonClient("/run/user/1002/qe_daemon.sock")
print(c.status()["slices_pending"])
print(c.reload_check(config="live_config.qe")["changes"])
```

Read verbs hang off the client; mutating verbs hang off `c.control`
— `c.control.pause()`, `c.control.reload_apply(...)`. That mirrors the
daemon's own `book` / `book_rebuild` split, so a mutation is visible
at the call site rather than hidden in a keyword argument.

**The split is naming, not enforcement.** The daemon allow-lists the
read verbs by name and refuses everything else, per connection.
`c.control.kill()` against a read-only socket raises because the
daemon said no — not because the client declined to send it. That is
the property worth having, and it holds only because the policy is not
duplicated in the client.

Errors are typed and **nothing returns a default**: `DaemonRefused`
(the daemon answered no, carrying its own message), `DaemonUnreachable`
(socket), `DaemonProtocolError` (the reply did not match the
envelope). A verb your daemon predates raises `DaemonRefused` naming
it, which is how you feature-detect.

That last point is not fussiness. A previous probe read a key at the
wrong nesting level, got a default, and reported an empty account for
six hours against a daemon holding ten positions. The client
subscripts everywhere so a shape change raises instead of reporting a
plausible nothing.

No daemon book has run since 2026-11-30 (see the
[retired daemon runbook](live-trading-runbook.md)), so this client has
nothing to attach to today. It stays in the repository with the daemon.

---

## 2. quant-engine-py — the bindings

A **separate repository**, deliberately: the engine stays pure C++,
its dependency manifest is untouched, and the headless deployment host
never grows a Python build chain.

The repository is **public**; the engine it embeds is not. That shaped
what gets published.

```bash
pip install quant-engine-py
```

**macOS on Apple Silicon.** Building from a checkout requires Python 3.10+.
Installing a published wheel also requires a matching Python and macOS
wheel tag. Three wheels are published, all CPython 3.12 on Apple
Silicon: 0.6.1 and 0.6.0 for macOS 14+ (`cp312-cp312-macosx_14_0_arm64`,
both published 2026-12-02) and 0.5.3 for macOS 13+
(`cp312-cp312-macosx_13_0_arm64`). 0.6.1 is the first to carry
`qe.research`. The floor moved to macOS 14 because engine 0.6.0 calls a libc++ function
that Apple ships from 13.3, and a wheel tag cannot say 13.3.
There is no Linux wheel, no Intel wheel and **no source
distribution** — an sdist would publish
the engine's source permanently, which is the one thing the private
repository exists to prevent. So the package ships compiled or not at
all, and `pip install` anywhere else reports that no matching
distribution exists. That is a better answer than a build that fails
halfway through compiling OpenSSL.

The wheels are built on the maintainer's Mac rather than by CI, for
the same reason: a GitHub runner would need a key to the private
engine, and the engine's source would be checked out onto a third
party's machine on every build. The workflow in the bindings repo
publishes to PyPI with Trusted Publishing (OIDC, no API token) from
assets that were built locally and attached to a release.

**The package version mirrors the engine tag it was built from**, so
`quant-engine-py==0.5.3` is the binding for engine 0.5.3 and nothing
has to be looked up. A fix to the bindings alone, between engine
releases, goes out as `0.5.3.post1`.

For development, or to build against an engine commit that has not
been tagged, it is still a local editable install — see
[Version alignment](#version-alignment-which-is-the-real-cost) below.

For a release, the maintainer aligns the engine pin and package version
after the engine tag is available on the remote. The pin update builds
`qe_run` from that same checkout for parity. Wheel validation
(`tools/verify-wheel.sh` in the bindings repo) then installs the built
wheel into an empty venv and checks the embedded engine version and
commit. It then runs the bindings' tests against that install, including
exact equity-curve and trade-count parity with that `qe_run` on the
engine's local-data backtest fixtures.

### What is bound

```python
import qe

# bars — struct-of-arrays in, read-only numpy views out
s  = qe.BarSeries.from_arrays(timestamps=..., open=..., high=...,
                              low=..., close=..., volume=...)
mb = qe.MultiBarSeries.from_series(symbols=["AAA", "BBB"], series=[s, s2])
mb.align_intersection()
mb.bars[mb.symbol_index("AAA")].close     # float64 view, no copy

# a .qe, evaluated and run
cfg  = qe.load_qe("strategy.qe")
res  = qe.run_backtest(cfg, qe.load_bars(cfg))

# analytics
qe.ic_analysis(...)       qe.rolling_ic_analysis(...)
qe.long_short_backtest(...)
qe.sharpe(...)  qe.sortino(...)  qe.max_drawdown(...)
qe.cagr(...)    qe.total_return(...)  qe.kahan_sum(...)
```

Not bound yet: sweeps, walk-forward, research configs, and individual
trades as objects.

### Research runs: `qe.research`

From 0.6.1, `qe.research` covers two of those by driving the engine's
CLIs rather than binding them:

```python
from qe import research

m  = research.export_feature_matrix("factors.qe", "out/train")  # qe_factor --export-matrix
m.feature_order, m.X, m.y          # the engine's columns, read back bit-exact
wf = research.run_walk_forward("wf.qe", "out/wf.json")           # qe_run, walk_forward(...)
wf.split, wf.windows
wf.provenance.engine, wf.provenance.config, wf.provenance.series, wf.provenance.artifacts
```

Python computes no feature and no split. Each result carries the
provenance the CLI wrote: the engine version and commit, the config's
sha256, each data file and a digest of the bars it read. The CLIs must
be the engine the bindings were built from. A different version is
refused before the run and a different commit after it, unless you pass
`allow_engine_mismatch=True`. Install the CLIs of the same version from the
[download page](download.md#engine-command-line-tools); the bound functions
above need nothing but the wheel.

### Three things that will surprise you if nobody says them

**Bar columns are views over the engine's own buffers**, not copies,
and they are **read-only**. `BarSeries` is parallel `std::vector<double>`
by architectural rule, which is already numpy's layout — that is the
one place this design is pleasant to bind. Read-only because the
engine's buffers are not Python's to write through, and a per-bar
mutation surface is the boundary above in a different costume.

**`run_backtest` returns numbers and no provenance.** A run handed
caller-supplied bars must not publish an artifact naming a data file
it never read; nothing downstream could detect that forgery. No
library entry point produces provenance at all — the only thing that
does is the `qe_run` CLI, whose path loads from the config it records.
So if you need a reproducible artifact, run the `.qe` through
`qe_run`. A test asserts both halves of this.

**Drawdown has two sign conventions**, and this is the engine's, not
the binding's: `qe.max_drawdown` returns a **positive** fraction
(`0.25` = gave back a quarter), while `LongShortResult.max_dd` is the
most **negative** excursion (`-0.202`). Compare like with like.

### Version alignment, which is the real cost

Two repos, no CI, and a C++ API with no stability guarantee. The
failure mode is a binding compiled against one engine and read as
though it spoke for another: it imports, it runs, and it returns
subtly different numbers.

Three things hold the line:

1. The engine is a submodule **pinned at a tag**, never a branch. The
   consequence is deliberate: the bindings lag the engine by one
   release. A commit landing on the engine's `main` today is not
   reachable from Python until the next tag.
2. The extension carries the version and commit it was compiled from
   — the version read from the engine's own generated constant, not a
   literal the bindings maintain. At import, if the submodule source
   is present, its current commit is compared and a mismatch
   **raises**. Not warns: the whole point is that the mismatch is
   invisible in the results.
3. A parity test runs one `.qe` through both `qe_run` and the
   bindings and requires the equity curve to match point for point,
   with `qe_run` built from the same pinned tag so a version
   difference cannot be mistaken for a binding bug.
