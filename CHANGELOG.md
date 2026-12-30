# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Every member of the [oxml](https://github.com/sebastienrousseau/oxml)
suite ships the same version number.

## [Unreleased]

### Added

- CI checks that two builds give the same bytes, that no API break goes
  unannounced, that the README's install and Quick Start run, that links
  resolve, and that the development container builds and opens in under a
  minute. `scripts/gate.sh` runs all but the container.
- `scripts/dependency-gate.py`: the set of third-party crates, actions,
  images and tools can only shrink.

### Changed

- **The documentation moved from `doc/` to `docs/`.** A link to a file
  under `doc/` on GitHub needs the new path.
- Updated `taiki-e/install-action` 2.91.10 and
  `github/codeql-action` 4.39.7.
- The README's images are served from cloudcdn.pro.
- The README links the JSON chapter of the family manual.

## [0.0.22] - 2026-12-09

### Changed

- Ships at 0.0.22 with the rest of the oxml family. This crate has no
  oxml dependency, so nothing in it changes.

## [0.0.21] - 2026-12-08

### Added

- **Repository files for contributors and verifiers:** `AGENTS.md`,
  `SUPPORT.md`, `DEVELOPMENT.md`, `.editorconfig`, a local-only
  pre-commit config, a dev container, `KEYS.asc` with the signing keys'
  fingerprints, and `doc/VERIFYING.md`, whose tag, checksum and
  provenance steps were run against v0.0.20. `SECURITY.md` states the
  support period.
- **REUSE-style licensing:** `LICENSES/` holds both licence texts,
  every Rust, Python and shell file carries an SPDX header, and
  `scripts/check-spdx.py` enforces both in the gate and CI.

### Changed

- **Tags signed on the CachyOS workstation verify.**
  `.github/allowed_signers` lists its ED25519 key
  (`SHA256:6ikFVl77+EMgfPWWJIlHX5RFh3JMONgPABu/dT6nir8`), and every
  entry names the GitHub noreply address. Earlier tags still verify.

## [0.0.20] - 2026-12-05

### Added

- **Fuzzing on every pull request.** ClusterFuzzLite builds the fuzz
  targets from `.clusterfuzzlite/` and fuzzes the code a pull request
  changes for five minutes, starting from the tracked seeds.
- **The gate replays the fuzz seeds.** `make fuzz-replay`, also a step
  of `scripts/gate.sh`, runs every tracked seed through its target on
  the stable toolchain, without cargo-fuzz, so an input that once
  found a bug stays checked.

### Changed

- The ClusterFuzzLite base image moves to its current digest.

### Fixed

- **Provenance assets carry the version.** The release workflow named
  them from an output this workflow does not have, which is empty; it
  now takes the version from the tag, as the steps around it do. The
  test that missed it sets `GITHUB_REF_NAME` as Actions does, so an
  unresolved expression now fails it.

## [0.0.19] - 2026-12-03

### Changed

- **No personal email address.** Security and conduct reports go
  through GitHub's private vulnerability reporting, and the Cargo
  `authors` field and SPDX headers name the GitHub noreply address.
  `.github/allowed_signers` keeps the original key's principal, so the
  0.0.17 tags still verify.
- **Provenance on the release page.** Each GitHub release attaches the
  build's SLSA attestation as `oxml-json-<version>.sigstore.json` (check it
  with `gh attestation verify <file> --bundle`) and its in-toto envelope
  as `oxml-json-<version>.intoto.jsonl`. The Checksums block lists every
  attached asset; it used to leave out the `.sha256` file.
- **Scorecard can read branch protection.** The Scorecard analysis uses
  a read-only `SCORECARD_TOKEN` when the secret is set, so the
  Branch-Protection check no longer ends in an internal error.
- **CI on the latest actions and tools.** Every pinned action and
  CI-installed tool moves to its latest release (codeql-action 4.39.5,
  install-action 2.90.12, cargo-deny-action 2.1.5, cargo-audit 0.23.0,
  cargo-llvm-cov 0.9.2 and others), the same in every family repository.

## [0.0.18] - 2026-12-02

### Added

- **Markdown lint.** markdownlint-cli2 runs in CI (`markdown` job), in
  `scripts/gate.sh` and as `make markdown`, with the rule exceptions
  and their reasons in `.markdownlint-cli2.jsonc` (ADR 0001).
- **Decision records** in `doc/adr/`, starting with the Markdown lint
  dependency and Scorecard publication.

### Changed

- **Release tags may be signed with the maintainer's Secretive key.**
  `.github/allowed_signers` lists it beside the original ED25519 key,
  and the trust test proves an ECDSA signer verifies.
- **The OpenSSF Scorecard score is published.** The workflow uses
  `ossf/scorecard-action` pinned by commit SHA in a job that passes the
  publishing service's checks; the README shows the template's score
  badge (ADR 0002).

## [0.0.17] - 2026-12-02

### Changed

- **Family resynchronised at 0.0.17.** The oxml family had drifted to
  four different versions (0.0.13 to 0.0.16). Every member now ships
  0.0.17, so this crate moves from 0.0.13 to 0.0.17; versions 0.0.14
  to 0.0.16 of oxml-json were never published and will not be.
- **README follows the portfolio template.** The README now has the
  template's sections in order, including Requirements, Stability
  guarantees and When not to use, with benchmark figures measured on
  this release. `scripts/check-readme.py` checks the heading order and
  rejects unresolved placeholders, in `scripts/gate.sh` and in a new
  `readme` CI job.
- **New documents.** `doc/ARCHITECTURE.md`, `doc/BENCHMARKS.md`,
  `doc/COMPARISON.md` and `doc/POLICIES.md`, and issue forms and a pull
  request template under `.github/`.
- **Complexity ratchet.** `scripts/check-complexity.py`, ported from
  oxml, measures every function with `rust-code-analysis-cli` 0.0.25
  against cyclomatic 10, cognitive 15, Halstead difficulty 30 and 60
  lines. `complexity-baseline.tsv` records the two existing offenders,
  `Json::write` and `Parser::object`; a new or worse one fails the
  `complexity` CI job, `scripts/gate.sh` and `make complexity`.
- **CI action updates.** `github/codeql-action` to v4.39.3,
  `EmbarkStudios/cargo-deny-action` to v2.1.4 and
  `taiki-e/install-action` to v2.90.8 (Dependabot #40, #45, #46).

### Fixed

- **Action pin tests no longer break on every Dependabot bump.**
  `test-fuzz-license-policy.py` and `test-scorecard-policy.py` compared
  pins to one hardcoded SHA; they now require a full 40-character SHA
  pin instead.
- **Crate docs.** The Numbers section read "An integer beyond 2^53 does
  may lose precision".

## [0.0.13] - 2026-10-31

### Security

- **Dual-lockfile security auditing.** Enforce `cargo audit --deny warnings`
  across both `Cargo.lock` and `fuzz/Cargo.lock` in
  `.github/workflows/security.yml`.

### Changed

- **Ecosystem release cycle v0.0.13.** Align package and fuzz harness
  metadata at `0.0.13` across the `oxml` suite.

## [0.0.12] - 2026-10-31

### Changed

- **Ecosystem release cycle v0.0.12.** Synchronize package and fuzz
  harness metadata to `0.0.12` across the `oxml` suite.
- **Automated GitHub release pipeline.** Add the `release-page` workflow
  job to verify the published crates.io archive, generate CycloneDX SBOMs
  and SHA-256 checksums, and attach SLSA build provenance attestations.
- **Scorecard pull-request SARIF parity.** Normalize `pull_request`
  Scorecard SARIF output so `supply-chain/branch-protection` and
  `supply-chain/online-scm` configurations are always reported.
- **CI and release action updates.** Advance `Swatinem/rust-cache` to
  v2.9.3, `taiki-e/install-action` to v2.88.0, `github/codeql-action` to
  v4.39.1, and `rust-lang/crates-io-auth-action` to v1.0.6.

## [0.0.11] - 2026-10-17

### Changed

- Pin Scorecard execution by verified container digest and disable public
  results publication. Retain SARIF artifacts, categorize posture findings
  in GitHub code scanning, and display workflow status instead of a score.

- Permit NCSA only for libfuzzer-sys 0.4.13 in the fuzz workspace;
  retain the root license policy and check both graphs in CI.
- Require an annotated tag signed by the approved public key, with the
  exact project/version subject, and use crates.io Trusted Publishing
  instead of a stored publishing token. Registry configuration still
  requires independent confirmation before tagging.

- Align unpublished harnesses at 0.0.11 and match example coverage to
  exact source paths, with negative regression contracts in local/CI gates.
- Wait for all actual release prerequisites before compiling, propagate
  publication failures and keep the laptop helper dry-run-only.

- Bound JSON sources at 16 MiB and arrays/objects at 256 nested levels.
- Reject malformed numeric spellings, unknown string escapes and raw
  control characters. Retain valid JSON and finite-number round trips.
- Make the laptop release helper dry-run-only and test that contract in CI.
- Align the publishable package and family dependencies at 0.0.11,
  refresh root/fuzz lockfiles, and retain Rust 1.89.0 as the minimum.
- Validate closed issue/dependency changes against current sources and
  use pinned compiler, coverage, fuzz and audit tools in CI.

- **Breaking: the MSRV is now Rust 1.89.0** (was 1.86.0), one floor
  shared with the maintainer's other Rust crates.
- **The MSRV job checks its toolchain first.** It already set
  `RUSTUP_TOOLCHAIN`; it now also asserts `rustc --version` before
  building.

## [0.0.10] - 2026-10-05

### Changed

- **Ecosystem release cycle v0.0.10.** Begin next iteration cycle across the
  entire lockstep suite.
- **Documentation migration.** Migrated website and rendered manual to
  `oxmllib.com` (`oxmllib.github.io`) using the Lucid SSG theme.

## [0.0.9] - 2026-10-04

### Changed

- **Version synchronization.** Synchronize suite release to 0.0.9 across
  all repositories.

## [0.0.8] - 2026-08-29

### Added

- Extracted from `oxml-mcp`, where this implementation lived, and from
  `oxml-lsp`, which had a copy of it. Neither could reach the other's
  private module, so a defect fixed in one would not have reached the
  other and nothing would have noticed.

### Fixed

- **A number outside `f64`'s range is refused rather than parsed to
  infinity.** `1e999` is grammatically valid JSON; parsing it yielded
  infinity, and infinity has no JSON representation, so serialising it
  again produced output that would not parse.

  The defect was in both copies. It surfaced here because the fuzz
  target moved with a stronger assertion — anything that parses must
  survive a round trip — and found it in ninety seconds on `-3e805`.

  Refusing is the honest answer for a parser that carries numbers as
  `f64`. Writing `null` instead, which some libraries do, silently
  changes the value.
