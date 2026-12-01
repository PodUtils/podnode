# Roadmap

The milestones of `podnode`, in order. Open work is recorded in `TODO/`.
Every entry listed under a milestone matches that milestone in
`TODO/INDEX.md`.

## M0: Bootstrap, workspace, CI gate, and protocol contracts

T-001 creates the Cargo workspace, static musl build, `podnode-todo` member,
CI gate, `publish.yml`, `pod-manual`, `pod-lab`, and POSIX installer
scaffold. Exit: CI gate is green on each push.

## M1: Lateness guard, posture engine, enrolment, and supervision

T-002 implements the clock-sync-free command lateness guard (GitHub #1).
T-003 implements the named posture collector engine with anti-staleness
removal, state hash deltas, and strict user-script contract (GitHub #2).
T-004 implements node enrolment, Ed25519 node keys, signed policy unit
supervision, and the documented outbound-443 control-plane protocol with test
vectors for `A-X-02` (GitHub #3). Exit: fake control-plane enrolment, unit
supervision, lateness guard, and posture tests pass.

## M2: Self-update rollback, Unix-socket API, and podinit reboot coordination

T-005 implements signed self-update with health window rollback, posture
JSON schema checks (flagging public listeners as critical), and the local
Unix-socket API (`status`, `drain`, `reload`, `version`) for `A-X-02`
(GitHub #3). T-006 integrates the `podinit` posture collector,
`systemd-inhibit` lock checks, `podinit box stop --all --sync`, and
`grub-reboot` rollback coordination (GitHub #4). Exit: rollback, API, and
drain-and-reboot integration suites pass.

## M3: Multi-tier verification, release publishing, and QA

T-007 implements the static musl release workflow (`SHA256SUMS`, Sigstore
bundles, `ghcr.io/podutils/podnode`, POSIX installer), `pod-lab` host lanes,
and blind QA. Exit: first beta release passes all gates and blind QA.
