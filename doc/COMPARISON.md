<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Comparison

oxml-json is not a general-purpose JSON library. It exists so the oxml
family's JSON-RPC transport can parse and write messages without a
dependency. For anything else, use `serde_json`.

| | oxml-json | serde_json |
| :--- | :--- | :--- |
| Runtime dependencies | none | `serde` and others |
| Typed (de)serialisation into your structs | no | yes, with `serde` derive |
| Number representation | `f64` only | integers and floats kept apart; arbitrary precision as a feature |
| Object key order on output | sorted | insertion or sorted, by feature |
| Input size and nesting limits | 16 MiB and 256 levels, always on | recursion limit, on by default |
| Streaming | no | yes |
| `unsafe` in its own source | forbidden | used |

The oxml-json column comes from `src/lib.rs` in this repository. The
serde_json column describes that crate's documented features, not a
measurement made here; no speed comparison is claimed.
