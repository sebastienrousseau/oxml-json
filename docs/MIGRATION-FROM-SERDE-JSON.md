<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Migrating from `serde_json`

Read [COMPARISON.md](COMPARISON.md) first: this crate is for a small
message format, not for general JSON work.

| `serde_json` | `oxml_json` |
| :--- | :--- |
| `serde_json::from_str::<Value>(s)?` | `oxml_json::parse(s)?` |
| `value.to_string()` | `value.to_json()` |
| `value.get("key")` | `value.get("key")` |
| `value.as_str()` | `value.as_str()` |
| `json!({"a": 1})` | `Json::object(vec![("a", Json::Number(1.0))])` |
| `Value::String("x".into())` | `Json::str("x")` |
| `value.as_f64()`, `as_i64()`, `as_array()` | match on `Json::Number(n)`, `Json::Array(items)` |
| `#[derive(Deserialize)]` | not available |
| `from_reader`, `to_writer` | not available: read the input into a string |

## Behaviour that differs

- **The error is a `String`,** not a type with a line and a column.
- **Every number is an `f64`.** An integer beyond 2^53 loses precision,
  and a literal outside the range of `f64` is an error.
- **Keys come out sorted,** whatever order they went in.
- **Limits are always on:** 16 MiB of input and 256 levels.
- **A repeated key keeps its last value,** as `serde_json::Value` does.
