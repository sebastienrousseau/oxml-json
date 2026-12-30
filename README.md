<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/oxml/v1/logos/oxml.svg" alt="oxml-json logo" width="128" />
</p>

<h1 align="center">oxml-json</h1>

<p align="center">
  A small JSON value, parser and serialiser with no dependencies, for the oxml family's JSON-RPC transport.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/oxml-json/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/oxml-json/ci.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="https://crates.io/crates/oxml-json"><img src="https://img.shields.io/crates/v/oxml-json.svg?style=for-the-badge&color=fc8d62&logo=rust" alt="Registry" height="28" /></a>
  <a href="https://docs.rs/oxml-json"><img src="https://img.shields.io/badge/docs.rs-oxml--json-66c2a5?style=for-the-badge&labelColor=555555&logo=docs.rs" alt="Docs" height="28" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/oxml-json"><img src="https://img.shields.io/ossf-scorecard/github.com/sebastienrousseau/oxml-json?style=for-the-badge&label=OpenSSF%20Scorecard&logo=openssf" alt="OpenSSF Scorecard" height="28" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
  <a href="https://github.com/sebastienrousseau/oxml-json/blob/main/docs/POLICIES.md"><img src="https://img.shields.io/badge/MSRV-1.89.0-93450a.svg?style=for-the-badge&logo=rust" alt="MSRV 1.89.0" height="28" /></a>
</p>

<p align="center">
  <img src="https://cloudcdn.pro/oxml-json/v1/images/demo-0.0.22.gif" alt="cargo run --example parse_and_build: oxml-json reading a JSON-RPC request and writing its reply" width="100%" />
</p>

---

## Contents

**Getting started**

- [Install](#install): Cargo
- [Requirements](#requirements): toolchain floor, platforms
- [Quick Start](#quick-start): parse a JSON-RPC request and build a reply

**The oxml-json ecosystem**

- [The oxml-json ecosystem](#the-oxml-json-ecosystem): oxml, oxml-cli, oxml-lsp, oxml-mcp, oxml-wasm, xmlschema and this crate

**Library reference**

- [Capabilities at a glance](#capabilities-at-a-glance): the current surface by theme
- [Ecosystem comparison](#ecosystem-comparison): short matrix; full table at [`docs/COMPARISON.md`](docs/COMPARISON.md)
- [Benchmarks](#benchmarks): headline numbers; full table at [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md)
- [Features](#features): module-level capability list
- [Configuration](#configuration): core options
- [Examples](#examples): runnable example index

**Operational**

- [When not to use oxml-json](#when-not-to-use-oxml-json): limitations
- [Development](#development): make targets, fuzzing, CI
- [Security](#security): guarantees and compliance
- [Documentation](#documentation): all reference docs
- [Stability guarantees](#stability-guarantees): SemVer axis, output stability, minimum toolchain discipline
- [License](#license)

---

## Install

### As a Rust library

```toml
[dependencies]
oxml-json = "0.0.22"
```

The crate has no dependencies, so this adds one package to your
lockfile.

[Repology](https://repology.org/project/rust:oxml-json/versions) tracks which
distributions ship oxml-json.

---

## Requirements

- Rust 1.89.0 or newer (the MSRV, built in CI). Development uses the
  exact toolchain in `rust-toolchain.toml`, 1.98.0.
- Any platform the Rust standard library supports. CI tests Linux,
  macOS and Windows.

Which Rust version does what:

| Toolchain | Version | Used for |
| :--- | :--- | :--- |
| Minimum | 1.89.0 (`rust-version` in `Cargo.toml`) | The oldest that builds this crate; the MSRV job in CI builds on exactly it |
| Development | 1.98.0 (`rust-toolchain.toml`) | Every other check, in CI and in `scripts/gate.sh` |
| Nightly | 2026-10-13 | Fuzzing and branch coverage only; never needed to build |

Raising the minimum is a breaking change and is listed in the CHANGELOG.

---

## Quick Start

```rust
use oxml_json::{parse, Json};

let value = parse(r#"{"jsonrpc":"2.0","id":1}"#).expect("valid JSON");
assert_eq!(value.get("jsonrpc").and_then(Json::as_str), Some("2.0"));

let reply = Json::object(vec![
    ("jsonrpc", Json::str("2.0")),
    ("id", Json::Number(1.0)),
]);
assert_eq!(reply.to_json(), r#"{"id":1,"jsonrpc":"2.0"}"#);
```

`parse` reads a string into a `Json` value or returns a description of
the first problem. `to_json` writes it back. Object keys come out in
sorted order, so serialised output can be compared in a test without
parsing it again.

---

## The oxml-json ecosystem

oxml-json is one member of the [oxml](https://github.com/sebastienrousseau/oxml)
family, and every member ships the same version number. Two members
speak JSON-RPC; for a while each carried its own copy of this parser,
and a fix in one would not have reached the other. It lives here
instead. The LSP transport uses it; the MCP server now uses its SDK's
JSON stack.

| Component | Purpose | Use case |
| :--- | :--- | :--- |
| [oxml](https://github.com/sebastienrousseau/oxml) | XML parser, tree and XPath 1.0 | Parse and query XML |
| [oxml-cli](https://github.com/sebastienrousseau/oxml-cli) | Command-line querying and formatting | XML from a shell |
| [oxml-lsp](https://github.com/sebastienrousseau/oxml-lsp) | XML analysis and linting | Editor diagnostics; uses this crate |
| [oxml-mcp](https://github.com/sebastienrousseau/oxml-mcp) | Model Context Protocol server | XML tools for agents |
| [oxml-wasm](https://github.com/sebastienrousseau/oxml-wasm) | WebAssembly bindings | XML in the browser |
| [xmlschema](https://github.com/sebastienrousseau/xmlschema) | XSD validation | Validate documents against a schema |
| **oxml-json** | JSON value, parser, serialiser | JSON-RPC messages without a dependency |

---

## Capabilities at a glance

| Area | Capability | Status |
| :--- | :--- | :--- |
| Parsing | JSON text into a `Json` value | Available |
| Parsing | Every standard escape, surrogate pairs | Available |
| Limits | 16 MiB source, 256 nested containers | Always on |
| Numbers | `f64`; out-of-range literals refused | Available |
| Writing | Deterministic output, sorted object keys | Available |
| Access | `get` and `as_str` chains without type checks | Available |
| Streaming | Incremental reading | Not implemented |
| Borrowed parsing | Strings borrowed from the input | Not implemented |

---

## Ecosystem comparison

The comparison that matters is with `serde_json`, and for most uses
`serde_json` is the better choice. oxml-json gives up features in
exchange for having nothing to audit.

| Project | Runtime dependencies | Typed (de)serialisation | Number model |
| :--- | :---: | :---: | :---: |
| **oxml-json** | none | no | `f64` |
| serde_json | `serde` and others | yes | integer and float |

See [`docs/COMPARISON.md`](docs/COMPARISON.md) for the evidence and complete matrix.

---

## Benchmarks

`benches/parse.rs` times `parse` and `to_json` on the message shapes
this crate handles. Fastest of 200 runs, Rust 1.98.0, release profile.

| Scenario | Result | Environment |
| :--- | ---: | :--- |
| `parse` an MCP request (189 bytes) | 1.625 µs | Apple A18 Pro, macOS |
| `parse` a `tools/list` reply (1,557 bytes) | 10.125 µs | Apple A18 Pro, macOS |
| `to_json` a `tools/list` reply | 3.375 µs | Apple A18 Pro, macOS |

See [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) for methodology and full results.

---

## Features

The crate has no Cargo features. Its whole surface is in `src/lib.rs`:

- `parse(&str) -> Result<Json, String>`: parse JSON text, refusing
  malformed input rather than guessing at it.
- `Json`: `Null`, `Bool`, `Number(f64)`, `String`, `Array`, `Object`
  (a `BTreeMap`, so output is deterministic).
- `Json::object`, `Json::str`: build values.
- `Json::get`, `Json::as_str`: read values; both return `None` rather
  than panic on the wrong type.
- `Json::to_json`: serialise.

---

## Configuration

There is nothing to configure. The source limit (16 MiB) and nesting
limit (256 arrays and objects) are fixed: both protocols this serves
carry untrusted input, and a limit a caller can switch off is one
somebody will.

---

## Examples

| Example | What it shows | Run |
| :--- | :--- | :--- |
| `parse_and_build` | Read a JSON-RPC request and build its reply | `cargo run --example parse_and_build` |

CI runs every example, and `scripts/check-example-coverage.py` fails if
a public function is not executed by one.

---

## When not to use oxml-json

- **You want `serde`.** Use `serde_json`. This crate has no derive
  support and is not going to grow one.
- **You need exact integers beyond 2^53.** Numbers are `f64`, and
  identifiers or amounts that large lose precision.
- **Your documents are large.** `parse` refuses sources over 16 MiB and
  builds the whole value in memory; there is no streaming reader.
- **You need JSON extensions.** Comments, trailing commas and `NaN` are
  refused, not accepted.
- **Duplicate keys carry meaning.** The last value wins. Do not pair
  this with a verifier that reads duplicates differently.

---

## Development

```bash
./scripts/gate.sh                  # everything CI runs, fastest failure first
make all                           # fmt, check, clippy, test
cargo bench --bench parse          # the timings in docs/BENCHMARKS.md
cargo +nightly fuzz run parse      # the round-trip fuzz target
python3 scripts/check-readme.py    # this README against the template
```

`scripts/gate.sh` runs format, clippy, tests, rustdoc, the
`#![forbid(unsafe_code)]` check, the example, a 95% line-coverage
floor, the documented-figures check, this README check and an MSRV
build. CI runs the tests on Linux, macOS and Windows, plus branch
coverage, a DCO check and five minutes of fuzzing on every pull
request.

---

## Security

This crate parses untrusted input by design, so it is fuzzed on every
pull request and refuses malformed input rather than guessing at it.
Its own source forbids `unsafe`. The limits above bound what one call
accepts; callers still need to bound transport buffering and
concurrency.

OpenSSF Scorecard runs on every push to `main` and weekly, and publishes
its score to the public service: the badge links to the full report.
The same results are kept as CI artifacts and as repository posture
findings in GitHub code scanning.

Report vulnerabilities according to [`SECURITY.md`](SECURITY.md).

---

## Documentation

- [API reference on docs.rs](https://docs.rs/oxml-json)
- [User guide](https://oxmllib.com/json/): the JSON chapter of the oxml
  family manual at oxmllib.com
- [Architecture](docs/ARCHITECTURE.md)
- [Testing](docs/TESTING.md)
- [Assurance case](docs/ASSURANCE-CASE.md)
- [Benchmarks](docs/BENCHMARKS.md)
- [Comparison](docs/COMPARISON.md)
- [Policies: versioning, MSRV, dependencies](docs/POLICIES.md)
- [Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Release notes](docs/release-notes/)
- [Dependencies](https://github.com/sebastienrousseau/oxml-json/blob/main/docs/DEPENDENCIES.md): what each one is for
- [Migration](https://github.com/sebastienrousseau/oxml-json/blob/main/docs/MIGRATION-FROM-SERDE-JSON.md)
- [Implementation plan](https://github.com/sebastienrousseau/oxml/blob/main/docs/IMPLEMENTATION-PLAN.md): one plan for the oxml family

---

## Stability guarantees

- **SemVer axis.** The crate is pre-1.0 and versions move by `0.0.1`.
  Any release may change the public API; the CHANGELOG says when one
  does.
- **Output stability.** For a given `Json` value, `to_json` output is
  deterministic: keys sorted, integral numbers below 10^15 written
  without a fraction. A change to either is a CHANGELOG entry.
- **Minimum toolchain.** Rust 1.89.0, built in CI. Raising it is
  announced in the CHANGELOG of the release that does it. See
  [`docs/POLICIES.md`](docs/POLICIES.md).

---

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option.
