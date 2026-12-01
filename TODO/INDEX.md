# Index

Each entry of the work record, one row each, sorted by id. Each entry lives
in the area file that its row links. It closes there after its Prove commands
pass and its Done section is written.

`TODO/PROGRESS.md` holds the only work order. `TODO/RULES.md` gives the rules
of the record. `TODO/issues.md` maps each GitHub issue to its entries.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: work on the path of the next milestone, or a required gate.
- **P2**: worth doing; nothing fails without it.
- **P3**: worth recording so nobody must rediscover it.

**Effort.** `S` is less than one day. `M` is some days. `L` is one week.
There is no `XL`: split larger work into two entries.

**Status.** `open`, `partial`, `blocked`, or `done` (`TODO/RULES.md`).

**Milestone.** As in `TODO/ROADMAP.md`: M0 Bootstrap, M1 Lateness guard, posture engine, and A-X-02 core, M2 Self-update, API, and podinit reboot coordination, M3 Release and QA.

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research`, or `docs`.

## Entries

**7 entries: 7 open, 0 partial, 0 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 7 | 0 | 0 | 0 | 7 |
| P2 | 0 | 0 | 0 | 0 | 0 |
| P3 | 0 | 0 | 0 | 0 | 0 |
| **All** | 7 | 0 | 0 | 0 | 7 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | M | M0 | chore | open | Bootstrap Cargo workspace, static musl build, pod-todo member, CI gate, publish.yml, pod-manual, pod-lab, and POSIX installer |
| [T-002](core.md) | P1 | M | M1 | feature | open | Clock-sync-free command lateness guard classifying imperative, state, and query commands with typed stale refusals (GitHub #1) |
| [T-003](core.md) | P1 | M | M1 | feature | open | Named posture collector engine with per-collector status, anti-staleness removal, state hash deltas, and strict script contract (GitHub #2) |
| [T-004](core.md) | P1 | L | M1 | feature | open | Fleet node enrolment, Ed25519 node key, signed policy unit supervision, and outbound-443 control-plane protocol for A-X-02 (GitHub #3) |
| [T-005](core.md) | P1 | M | M2 | feature | open | Signed self-update with health window rollback, posture schema check, and local Unix-socket API for A-X-02 (GitHub #3) |
| [T-006](core.md) | P1 | M | M2 | feature | open | Integrate podinit posture collector and graceful podvm box drain with systemd-inhibit and grub-reboot coordination (GitHub #4) |
| [T-007](core.md) | P1 | M | M3 | release | open | Static musl release workflow with SHA256SUMS, Sigstore bundles, ghcr.io publishing, pod-lab gate, and blind QA |
