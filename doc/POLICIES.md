<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Policies

## Versioning

oxml-json is pre-1.0 and versions move by `0.0.1` per release. Every
member of the oxml family ships the same version number, so a release
of one is a release of all.

## Minimum supported Rust version

The MSRV is **1.89.0**, declared as `rust-version` in `Cargo.toml` and
built in CI (`msrv` job) and by `scripts/gate.sh`. Development and CI
use the exact toolchain pinned in `rust-toolchain.toml` (1.98.0). The
MSRV moves only in a release that says so in its CHANGELOG entry, and
only when the family's shared floor moves.

## Dependencies

None at runtime, and that is the reason this crate exists. Adding one
would defeat it. The fuzz harness has its own lockfile and is not
published. A new development or CI dependency of any kind needs the
maintainer's explicit approval, recorded in [`adr/`](adr/index.md)
(markdownlint-cli2, a CI-only tool, is the first).

## Security fixes

Only the most recent `0.0.x` release receives them; see
[SECURITY.md](../SECURITY.md).
