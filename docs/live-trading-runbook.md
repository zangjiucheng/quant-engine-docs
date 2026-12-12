# Daemon runbook (retired)

This page used to hold the procedures for deploying, supervising and
stopping `qe_daemon` against a brokerage account. The incumbent book that
daemon ran was retired on 2026-11-30, and no strategy runs on it now, so the
procedures have been removed from the public documentation.

What replaced it:

- **Paper execution** is the T103.3 broker-paper pilot, `qe_pilot_exec`,
  run by systemd user timers on the Linux host. It checks its preconditions
  before it connects and sends orders only when installed with `--submit`.
- **The paper account** is read by `qe_account_snapshot`, a separate
  program with no order path.
- **QE Fleet** shows both, read-only. It sends no order, cancel or kill.

[Architecture](architecture.md#paper-execution-the-t1033-pilot) describes
how these fit together. The daemon's `live(...)` configuration and
accounting stay documented in
[configuration and accounting](daemon-configuration.md), and its design
rationale in the [safety model](live-trading-safety.md).
