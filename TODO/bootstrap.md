Bootstrap of the Cargo workspace, static musl build, and CI gates for `podnode`.

# T-001: Bootstrap Cargo workspace, static musl build, pod-todo member, CI gate, publish.yml, pod-manual, pod-lab, and POSIX installer

**Source:** skeleton bootstrap (owner rulings 2026-11-05 to 2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`PodUtils/podnode` holds only the skeleton documentation, agent hooks, and
work record. Before implementing the fleet agent, it needs a Rust edition
2024 Cargo workspace (`podnode` binary, `podnode-core` library, and
`podnode-todo` wrapping `pod-todo` from `PodUtils/podcrates` at a pinned git
tag), static musl compilation for `x86_64` and `aarch64` (no `PT_INTERP`, no
`DT_NEEDED`), `rust-toolchain.toml`, `rustfmt.toml`, `deny.toml`, a CI gate
workflow (fmt, clippy, test, record check, 500-line size check, commit-msg
check, static probe, cargo-deny), `publish.yml` with `crates-io = false`,
`pod-manual` CLI wiring, `pod-lab` host profiles, and a POSIX `sh` installer
using the `PodUtils/podcrates` installer core.

## Premise

Read `AGENTS.md` and `docs/decisions.md` on 2026-12-01. No Cargo manifest or
CI gate workflow exists on 2026-12-01.

## Approach

Create the virtual workspace pinned to `PodUtils/podcrates` tag `v0.86.0` (or
newest tag). Add `.cargo/config.toml` with `+crt-static` and `cargo todo`
alias. Add CI workflows with commit-SHA-pinned actions and `timeout-minutes`.
Wire `pod-manual` and create `publish.yml` with `crates-io = false`.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
sh scripts/check-static.sh target/x86_64-unknown-linux-musl/release/podnode
```
