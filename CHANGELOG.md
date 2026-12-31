# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) +
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.2] - 2026-12-31

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.26). The
  published binaries were built with Go 1.27.3, whose standard library has
  GO-2026-6859, GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.4.1] - 2026-11-04

### Changed

- **config.toml and tasks.d/*.toml are read by nlink-jp/toml** (v0.1.1)
  instead of the third-party `BurntSushi/toml`, so the daemon carries no TOML
  code from outside the organization. The files read as before: unknown keys
  are still refused, each named in the error.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).

### Added

- `examples/tasks.d/lookup-db-update.toml`: recipe for the daily refresh
  of the offline stores behind the nlink-jp lookup tools (asn-, mac-,
  icloud-relay-, tor-exit-lookup) — one task per tool so a failure is
  attributed to its own row, staggered starts, absolute Homebrew paths.
  Validated by the example test like every shipped sample

## [0.4.0] - 2026-09-02

### Added

- `start` / `stop` subcommands: the run state, separate from
  `install`/`uninstall` (setup). `stop` disables the service so the stop
  survives logins, and — like any daemon stop — never kills running
  tasks; `start` (and `install`) clears the disable record. Added so the
  GUI's power switch can flip the run state without uninstalling
  (user feedback: one switch for both meant "pausing the fridge by
  unplugging it")

### Changed

- **A stopping daemon no longer kills running tasks** (field incident:
  an in-flight task was killed on daemon stop and work was lost). Every
  spawn is recorded in a live-run registry (pid + process start time),
  so the next daemon re-adopts still-running processes after ANY end —
  graceful stop or crash — and overlap policies hold across restarts:
  no double-runs, no lost work. Identity is the kernel-recorded process
  start time (survives an in-run `exec`; a reused pid can never be
  adopted or signalled), re-checked before every signal. Adopted runs
  show as `running (unmanaged)`; their exit status is unknowable and
  stays NULL (unknown is not a failure). `timeout` / `log_max_mb` /
  `kill-and-restart` still apply to adopted runs, with the same
  SIGTERM-then-SIGKILL escalation owned runs get. A queued fire that
  cannot survive the stop is recorded as `missed(daemon_stop)`
- `install` now copies the binary to `data_dir/bin/task-clock` and points
  the launch agent there — never at an .app bundle interior (which dies
  with the app: the same incident's root cause when installed from the
  GUI), a Homebrew Cellar path, or a dev build

## [0.3.0] - 2026-09-01

### Changed

- `reload` now also applies `[hooks]` and `retention_days` — nothing about
  them is structural, so requiring a restart was an arbitrary asymmetry
  (user feedback). Only `listen` / `api_key` / `data_dir` /
  `tick_interval` still need a restart, and the README now states the
  live-reload vs. restart boundary explicitly

### Docs

- README: full command reference (all twelve subcommands with flags and
  the flags-before-positional convention), the three overlap policies
  defined in place, the reload-vs-restart boundary as a lookup table, and
  the self-referential sample-validation note removed

## [0.2.1] - 2026-08-31

### Fixed

- `task-clock validate` panicked (nil pointer in `Spec.Next`) when any
  watermark task was defined: the next-fire preview assumed every task had
  a cron expression. Watermark tasks now preview their trigger semantics
  ("fires N after the last success"), and the zero `schedule.Spec` answers
  `Next` with the zero time instead of crashing. (Reported by a user —
  thanks for the precise root-cause analysis.)

## [0.2.0] - 2026-08-31

### Added

- The daemon's own operational log now survives launchd: serve tees its
  log lines into a size-rotated `data_dir/daemon.log` (10 MB × 3
  generations), and the launch agent captures crash traces to
  `daemon.err`
- Per-task `log_max_mb`: a run whose captured output exceeds the cap is
  killed with the reason recorded (tick-checked like `timeout`; default
  0 = no cap)

### Changed

- Task samples split into one file per pattern under `examples/tasks.d/`
  (cron-basic / cron-all-options / watermark / shell-pipeline /
  slack-status-report), each validated by the test suite; the monolithic
  `task.example.toml` is gone
- pause now persists across daemon restarts (stored alongside the run
  history): it is the operational per-task off switch, layered under the
  config's declarative `enabled` — added so GUI clients can offer a durable
  enable/disable control without editing the user's tasks.d files

## [0.1.0] - 2026-08-31

### Added

- Phase 2 (RFP §4): watermark trigger (`watermark = "30m"` — fire N after
  the last success; state survives restarts; failures retry at the same
  cadence), notification hooks (`[hooks]` `on_missed` / `on_failure` /
  `on_overrun_streak` with `TASK_CLOCK_*` env vars and a re-arming streak
  threshold), runtime `pause` / `resume` (API + CLI), and deterministic
  per-task cron `jitter`
- Shutdown now drains briefly so runs killed at daemon stop are recorded
  instead of staying "running" in the history forever

- Phase 1 core (RFP §4): resident scheduler daemon (`serve`) with
  tick-driven cron evaluation, overlap policies (`queue-one` / `skip` /
  `kill-and-restart`), catch-up for delayed fires, and per-task timeout kill
- Scheduled-vs-actual run history in SQLite: every fire recorded as
  `on_time` / `queued` / `missed(reason)`, with retention pruning
- Per-run task output capture (combined stdout+stderr) referenced from the
  history
- Localhost HTTP API with static-key Bearer authentication (fail-closed,
  constant-time comparison, config permission gate): tasks / status /
  trigger / history / reload
- CLI subcommands `status` / `list` / `history` / `trigger` / `reload`
  (all through the API, `--json` passthrough), `validate` with next-fire
  preview, `serve`, `install` / `uninstall` (KeepAlive-only
  `ProcessType: Interactive` LaunchAgent)
- Config loading with multi-path search, strict TOML decoding, `tasks.d/`
  task files, and `${VAR}` expansion (undefined variables are errors)
- RFP / design document (docs/ja, docs/en) and example config files
- Project scaffold: CLI dispatch skeleton with `version` / `--version`,
  Makefile (macOS-only build + signing pipeline), signing scripts, docs
