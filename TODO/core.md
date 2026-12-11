Command lateness guard, posture collector engine, fleet runtime (`A-X-02`), `podinit` integration, and releases for `podnode`.

# T-002: Clock-sync-free command lateness guard classifying imperative, state, and query commands with typed stale refusals (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Because `podnode` has no inbound port and receives commands over an
outbound-initiated or resumable session (`pod-session`), network stalls or
replay buffers can deliver old imperative commands minutes or hours late.
GitHub #1 requires classifying protocol commands into `imperative` (subject
to per-kind `max_age` guard, stamped with sender monotonic `sent_us`, refused
with a typed `stale` reply naming age when late), `state` (latest wins, never
expires), and `query` (never expires). The guard tracks minimum observed
offset with bounded drift (`DRIFT` = 1 ms/s) and path-slowdown resync
(`RESYNC` = 5 s), learns baseline from heartbeats before accepting imperative
commands, and requires no wall-clock sync.

## Premise

Read GitHub #1 on 2026-12-01. Depends on T-001. Implemented from the
specification under `0BSD`.

## Approach

Implement the `Lateness` state machine with an injected monotonic clock,
heartbeat priming guard (refusing imperative commands before a heartbeat
establishes baseline), and typed `stale` refusal responses. Add unit tests
covering normal traffic + 30 s outage replay, 50 ppm sender drift + 3 s
slower path resync (at most 51 late messages at 100 ms spacing), 1000 s
unsynced clock skew, `state` commands always applied, and a planted instant-
drift defect proving test sensitivity.

See the [dispatch contract and deterministic fixtures](../docs/command-lateness.md).

## Prove

```sh
cargo test --workspace command_lateness_guard
```

# T-003: Named posture collector engine with per-collector status, anti-staleness removal, state hash deltas, and strict script contract (GitHub #2)

**Source:** GitHub #2
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub #2 requires `podnode` to report host facts via named collectors, each
with its own minimum interval and status (`ok`, `error`, `unavailable`,
aligning with `pod-hostprobe` rule 3). Facts belong to one collector and
never outlive it: on `error` or `unavailable`, all facts of that collector
are removed (unless explicitly opted into bounded `stale_ok_for` with
`stale: true` and age). The engine hashes sorted `key=value;` pairs with
SHA-256, sends full reports on startup, reconnect, or server ack hash
mismatch, and sends deltas otherwise. User scripts are configured by explicit
path (never directory discovery), verified as regular files owned by the node
user and not group/world writable, run with empty environment plus `PATH`
under a timeout with child cleanup on drop, emit one bounded JSON object
(`custom.` prefix), and never log fact values at info level.

## Premise

Read GitHub #2 on 2026-12-01. Depends on T-001. Implemented from the
specification under `0BSD` (no MPL donor code copied).

## Approach

Implement the collector trait, per-collector fact ownership map, SHA-256
state hash and delta/resync protocol, and sandboxed script runner. Add unit
and integration tests covering collector failure clearing prior facts,
disappearing script keys, refused group-writable or foreign-owned scripts,
timed-out script process kill verification, hash-mismatch full resync, and
`unavailable` reporting.

## Prove

```sh
cargo test --workspace posture_collectors
```

# T-004: Fleet node enrolment, Ed25519 node key, signed policy unit supervision, and outbound-443 control-plane protocol for A-X-02 (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

GitHub #3 tracks `cfb` ask `A-X-02`: `podnode` must be the single static
long-lived agent of a rented server over outbound 443 only with zero inbound
listeners. It must support `podnode enrol --token-file F` with a one-time
instance-bound join token (failing on token reuse), generate and hold an
Ed25519 node key (TPM-sealed when available), refresh short-lived node
credentials, supervise role units (connector, roost, `podrunner`, app
runtime) from a signed node policy using `pod-supervise`, and document its
control-plane protocol with deterministic test vectors so `cfb` can implement
the server side in a Worker.

## Premise

Read GitHub #3 and its embedded `A-X-02` specification on 2026-12-01.
Depends on T-001, T-002, and `PodUtils/podcrates` crates (`pod-identity`,
`pod-supervise`, `pod-tls`, `pod-proxy`).

## Approach

Author the versioned control-plane wire document and test vectors in `docs/`
and tests. Implement `podnode enrol` and `podnode run` using `pod-identity`,
`pod-supervise`, and outbound-only HTTPS/443 transport, plus a fake control
plane stand-in proving fresh enrolment succeeds, reused join tokens fail,
and signed policy unit transitions execute cleanly.

## Prove

```sh
cargo test --workspace enrol_and_supervise_ax02
```

# T-005: Signed self-update with health window rollback, posture schema check, and local Unix-socket API for A-X-02 (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub #3 (`A-X-02`) requires `podnode` to support signed self-updates
(`podnode update --check` and apply) verified via `pod-release` with a
post-update health window and automatic rollback on failed health checks,
`podnode posture --json` validating against its JSON Schema and flagging any
planted public listener as critical, and a local Unix-socket API answering
`status`, `drain`, `reload`, and `version` (supporting `podnode status
--json` and `podnode drain`).

## Premise

Read GitHub #3 on 2026-12-01. Depends on T-003 and T-004.

## Approach

Implement the `pod-release`-verified updater with staged binary swap and
health-window rollback, schema-validated `posture --json` with pure-Rust
`/proc/net/*` public-listener critical alerts, and the local Unix-socket
control server. Test rollback on a planted failing health check, planted
public listener detection, and all four Unix-socket API verbs.

## Prove

```sh
cargo test --workspace update_rollback_and_api
```

# T-006: Integrate podinit posture collector and graceful podvm box drain with systemd-inhibit and grub-reboot coordination (GitHub #4)

**Source:** GitHub #4
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

When `podinit` installs `podnode` as the fleet supervisor, fleet-initiated
reboots must not hard-kill running `podvm` agent boxes or report posture
disconnected from `podinit verify --json`. GitHub #4 requires:
1. A named `podinit` posture collector conforming to T-003's anti-staleness
   contract, consuming `pod-sysinfo` (`PodUtils/podcrates#275`) and
   `podinit verify --json` (`host_tier`, `isolation_grade`, `pending_reboot`,
   `zero_listener_verdict`, `active_box_count`).
2. Before any fleet `drain` or `reboot` command (validated by T-002's
   `Lateness` guard), checking `systemd-inhibit` locks (`/run/podinit.lock`,
   active `box export`), invoking `podinit box stop --all --sync --timeout
   <S>`, and coordinating with `podinit-reboot-guard` (`PodUtils/podinit#5`),
   one-shot `grub-reboot`, and `podinit-boot-healthy.service` so failed
   kernel upgrades roll back cleanly and report status to the control plane.

## Premise

Read GitHub #4, `PodUtils/podinit#5`, and `PodUtils/podinit#6` on 2026-12-01.
Depends on T-002, T-003, T-005, and `PodUtils/podcrates#275`.

## Approach

Implement the `podinit` collector plugin under the T-003 engine and wire
drain/reboot orchestration to inspect inhibit locks, call `podinit box stop
--all --sync`, defer cleanly when inhibited, and record boot-health rollback
state. Add unit and integration tests covering collector error/timeout
fact-clearing, normal drain-and-reboot with active boxes, and deferred
reboot under an active `systemd-inhibit` lock.

## Prove

```sh
cargo test --workspace podinit_posture_and_reboot_drain
```

# T-007: Static musl release workflow with SHA256SUMS, Sigstore bundles, ghcr.io publishing, pod-lab gate, and blind QA

**Source:** owner rulings (Releases 2026-11-09, Discipline 2026-11-15, ghcr.io 2026-11-19)
**Category:** release
**Milestone:** M3
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Before cutting the first `podnode` beta release, the repository needs a
tagged release workflow producing static musl `x86_64` and `aarch64`
binaries, stamped POSIX installer and offline bundle, `SHA256SUMS`,
`SHA256SUMS.sigstore.json`, GitHub Releases and `ghcr.io/podutils/podnode`
assets, a `pod-lab` user-path gate, and a blind QA pass.

## Premise

Read `docs/decisions.md` and `docs/maintenance.md` on 2026-12-01. Depends on
T-001 through T-006.

## Approach

Add `release.yml`, `user-gate.yml`, and `qa-bundle.sh` matching
`PodUtils/podcrates` conventions. Verify static builds, `pod-release verify`,
`ghcr.io` push probe, `pod-lab` lanes, and a fresh Housekeeper blind QA pass
before tagging.

## Prove

```sh
sh scripts/check-static.sh target/x86_64-unknown-linux-musl/release/podnode
cargo todo check
```
