<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Benchmarks

`benches/parse.rs` times `parse` and `to_json` on the message shapes
this crate exists for: a JSON-RPC request, a `tools/list` reply, and
three synthetic shapes. It uses no benchmark framework, because the
crate has no dependencies. The figure is the fastest of 200 runs, the
run least disturbed by the rest of the machine.

```bash
cargo bench --bench parse
```

## Results

Measured 2026-12-02 on Apple A18 Pro, macOS (Darwin arm64), Rust 1.98.0,
release profile. Absolute figures describe the machine as much as the
code: compare runs, not numbers.

| Input | Bytes | `parse` | Throughput | `to_json` |
| :--- | ---: | ---: | ---: | ---: |
| MCP request | 189 | 1.625 µs | 116.3 MB/s | 0.542 µs |
| `tools/list` reply | 1,557 | 10.125 µs | 153.8 MB/s | 3.375 µs |
| string-heavy (500 entries) | 28,391 | 162.833 µs | 174.4 MB/s | 56.000 µs |
| number-heavy (500 entries) | 12,136 | 95.542 µs | 127.0 MB/s | 48.000 µs |
| nested (64 deep) | 385 | 10.875 µs | 35.4 MB/s | 2.000 µs |

Per byte, string-heavy input parsed at 5.77 ns and number-heavy at
7.97 ns. The two shapes are different workloads, so that ratio does not
isolate the cost of owning every string; see the roadmap for what
would.
