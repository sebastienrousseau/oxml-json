<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Architecture

oxml-json is one source file, `src/lib.rs`, with no dependencies. It
has two halves that share one data type.

## The data

```rust
pub enum Json {
    Null,
    Bool(bool),
    Number(f64),
    String(String),
    Array(Vec<Json>),
    Object(BTreeMap<String, Json>),
}
```

A parsed value owns everything it holds: every string is copied out of
the input, and the input can be dropped as soon as `parse` returns.
Objects are `BTreeMap`s, so keys come back out sorted and serialised
output is deterministic. That is also why a duplicate key keeps its
last value: the map has room for one.

Numbers are `f64`. An integer beyond 2^53 may lose precision, and a
literal outside `f64`'s range is refused rather than rounded to
infinity, because infinity has no JSON spelling.

## Reading: `parse`

`parse(&str) -> Result<Json, String>` is a recursive-descent parser.

1. Inputs over 16 MiB are refused before any work is done.
2. The input is decoded once into a `Vec<char>`, and a private
   `Parser` holds that slice, a position and a nesting depth. The
   vector costs four bytes per character for the duration of the call;
   it buys indexing by character without re-decoding UTF-8.
3. `Parser::value` dispatches on the next character to `object`,
   `array`, `string`, `number` or a literal. Before entering an array
   or object it checks the depth; a 257th level is refused, so a
   hostile document cannot exhaust the stack.
4. `string` decodes escapes, pairs UTF-16 surrogates into one `char`,
   and refuses unescaped control characters and unknown escapes.
5. `number` checks the spelling against the JSON grammar first
   (`valid_number`), then converts, then refuses a non-finite result.
6. Anything after the value except whitespace is an error.

Errors are a `String` describing the first problem. The two protocols
this serves report a parse error as one JSON-RPC error code, so a typed
error enum would carry detail nobody reads.

## Writing: `Json::to_json`

`to_json` walks the value into one `String`. Integral numbers below
10^15 print without a fraction (`2`, not `2.0`); strings escape `"`,
`\`, and control characters. The writer is infallible and trusts its
input: a `Json` built by hand with a non-finite number or very deep
nesting is the caller's responsibility (see `SECURITY.md`).

## What checks it

- Unit tests in `src/tests/` and boundary tests in `tests/boundaries.rs`.
- One fuzz target, `fuzz/fuzz_targets/parse.rs`, which asserts that
  anything that parses survives a round trip through `to_json`.
- `benches/parse.rs`, a dependency-free timing harness
  ([BENCHMARKS.md](BENCHMARKS.md)).

See [TESTING.md](TESTING.md) for what each covers.
