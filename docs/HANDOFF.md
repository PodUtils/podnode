# Handoff

This page gives a fresh session everything it needs to start work on
`podnode` immediately.

## Current state (2026-12-01)

* Repository state: skeleton only (documentation, agent hooks, watchers,
  `issue-sync.yml`, and `TODO/` record). No Cargo workspace or binary exists
  on 2026-12-01 (T-001).
* Pinned `PodUtils/podcrates` release for watchers and `issue-sync.yml`:
  `v0.86.0` (commit `22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).
* Open GitHub issues: 4 (`#1` through `#4`).

## Open GitHub issues

| Issue | Kind | Subject | Entries |
| --- | --- | --- | --- |
| #1 | report | airhand 7: clock-sync-free command lateness guard and typed stale refusals | T-002 |
| #2 | report | tunnet 7: named posture collectors, anti-staleness removal, state hash, script contract | T-003 |
| #3 | tracker | cfb asks: tracker for `A-X-02` owned by `podnode` | T-004, T-005 |
| #4 | report | Integrate `podinit` posture collectors and graceful `podvm` box drain/rollback into fleet reboots | T-006 |

## First steps for the next session

1. Run `sh scripts/session-start.sh` (or `--no-watchers` plus the two
   `--run-watcher` daemon tasks on Gemini / Antigravity Cloud) and source
   `. ./scripts/cloud-env.sh`.
2. Read `TODO/PROGRESS.md` and start with `T-001` (Cargo workspace, static
   musl build, `podnode-todo` member, CI gate, `publish.yml`, `pod-manual`,
   `pod-lab`, POSIX installer).
3. Implement `T-002` (command lateness guard) and `T-003` (posture collector
   engine) as standalone pure-Rust modules with injected clocks so `T-004`
   through `T-006` build directly on them.

## Relevant upstream crates and sibling references

* `PodUtils/podcrates` (`v0.86.0`+): `pod-core`, `pod-identity`,
  `pod-hostprobe`, `pod-supervise`, `pod-session`, `pod-release`,
  `pod-manual`, `pod-lab`, `pod-todo`, and planned `pod-sysinfo`
  (`PodUtils/podcrates#275`).
* `PodUtils/podinit#4`, `#5`, `#6`: `podinit verify --json`,
  `podinit-reboot-guard`, and `podinit box stop --all --sync`.

## Open blockers and questions

No owner questions are open. Coordinate with `PodUtils/podcrates` (for
`pod-sysinfo`) and `PodUtils/podinit` (for `verify --json` and reboot-guard
contracts) via COORD issues as needed.
