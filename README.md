# podnode

`podnode` is the static musl node runtime for a fleet server. It is the
single long-lived agent on a server: it enrols with a one-time join token,
holds an Ed25519 node key, supervises role units from a signed policy,
reports anti-staleness host posture, refuses stale imperative commands
without requiring clock sync, self-updates with health rollback, coordinates
box-safe fleet reboots, and exposes a local Unix-socket API — over outbound
443 only, with zero inbound listeners.

## Status

Skeleton: design and work record only; no binary or release exists on
2026-12-01 (T-001 to T-007 are open).

## Planned capabilities

* **Clock-sync-free command lateness guard (`#1`):** classifies commands into
  `imperative`, `state`, and `query`; measures lateness against heartbeat and
  command baseline with bounded clock-drift tracking (`DRIFT`) and path
  resync (`RESYNC`); refuses stale imperative commands with a typed `stale`
  error instead of executing replayed commands after a stall.
* **Anti-staleness posture collector engine (`#2`):** named collectors with
  per-collector `min_interval` and explicit status (`ok`, `error`,
  `unavailable`); removes a collector's facts on error or unavailability so
  no fact outlives its collector; emits deterministic state hashes and deltas
  with hash-mismatch full resync; enforces a strict user-script contract.
* **Fleet runtime and `cfb` ask `A-X-02` (`#3`):** `podnode enrol|run|status
  --json|drain|update --check|posture --json`, one-time instance-bound join
  tokens, Ed25519 node keys (TPM-sealed when present), short-lived credential
  refresh, signed role-unit supervision, signed self-update with health
  window and automatic rollback, local Unix-socket API (`status`, `drain`,
  `reload`, `version`), and a documented outbound-443 control-plane protocol
  with test vectors.
* **`podinit` posture and box-safe fleet reboot coordination (`#4`):**
  named `podinit` posture collector reading `pod-sysinfo` and
  `podinit verify --json`, `systemd-inhibit` lock checks, graceful
  `podinit box stop --all --sync` before drain/reboot, and coordination with
  `podinit-reboot-guard` and one-shot `grub-reboot` rollback.

## Relationship to PodUtils

* `PodUtils/podcrates`: shared `pod-*` crates (`pod-core`, `pod-identity`,
  `pod-hostprobe`, `pod-sysinfo`, `pod-supervise`, `pod-session`,
  `pod-release`, `pod-manual`, `pod-lab`, `pod-todo`), watchers, and POSIX
  installer core (`v0.86.0`).
* `PodUtils/podinit`: installs and enrols `podnode` on fleet roles, provides
  `podinit verify --json`, `podinit box stop --all --sync`, and
  `podinit-reboot-guard` (`PodUtils/podinit#4`, `#5`, `#6`).
* `PodUtils/podos`: distribution images kept current by `podnode`.
* `PodUtils/podstat`, `PodUtils/podlog`, `PodUtils/podrunner`,
  `PodUtils/podssh`: posture readers, log transport, supervised units, and
  outbound-443 session primitives.

## Documents

* [AGENTS.md](AGENTS.md)
* [docs/HANDOFF.md](docs/HANDOFF.md)
* [docs/decisions.md](docs/decisions.md)
* [docs/hosted-sessions.md](docs/hosted-sessions.md)
* [docs/maintenance.md](docs/maintenance.md)
* [TODO/PROGRESS.md](TODO/PROGRESS.md)
* [TODO/ROADMAP.md](TODO/ROADMAP.md)
* [SECURITY.md](SECURITY.md)

## License

`0BSD` ([LICENSE](LICENSE)).
