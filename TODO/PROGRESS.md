# Progress

`TODO/INDEX.md` holds 7 entries: 7 open, 0 partial, 0 blocked, 0 done.

This page holds the counts, the current state, the work order, and the
questions for the owner. `docs/HANDOFF.md` holds onboarding details. Write
the current state only; git keeps the history.

## State

* Skeleton initialized on 2026-12-01. No Cargo workspace or release exists on
  2026-12-01 (T-001).
* All 4 open GitHub issues (`#1` through `#4`) are mapped to T-002 through
  T-006.
* `PodUtils/podcrates` watcher and `issue-sync.yml` pins are at `v0.86.0`.

## Work order

Finish each entry, close it in place, update this page in the same commit,
then take the next entry.

1. T-001 (P1, M0): Bootstrap Cargo workspace, static musl build, `pod-todo`
   member, CI gate, `publish.yml`, `pod-manual`, `pod-lab`, and POSIX
   installer.
2. T-002 (P1, M1): Clock-sync-free command lateness guard (GitHub #1).
3. T-003 (P1, M1): Named posture collector engine and script contract
   (GitHub #2).
4. T-004 (P1, M1): Fleet node enrolment, Ed25519 node key, signed policy
   unit supervision, and outbound-443 control-plane protocol for `A-X-02`
   (GitHub #3).
5. T-005 (P1, M2): Signed self-update rollback, posture schema check, and
   local Unix-socket API for `A-X-02` (GitHub #3).
6. T-006 (P1, M2): Integrate `podinit` posture collector and graceful
   `podvm` box drain/rollback coordination (GitHub #4).
7. T-007 (P1, M3): Static musl release workflow, `ghcr.io` publishing,
   `pod-lab` gate, and blind QA.

## Questions for the owner

None is open.
