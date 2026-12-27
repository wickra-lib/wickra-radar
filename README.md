<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/status.svg)](https://github.com/wickra-lib/wickra-radar)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codeql.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/release.svg)](https://github.com/wickra-lib/wickra-radar/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/crates.svg)](https://crates.io/crates/wickra-radar)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/pypi.svg)](https://pypi.org/project/wickra-radar/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/npm.svg)](https://www.npmjs.com/package/wickra-radar)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/nuget.svg)](https://www.nuget.org/packages/Wickra.Radar)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-radar)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-radar-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-radar)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/best-practices.svg)](https://www.bestpractices.dev/projects/18833)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/provenance.svg)](https://github.com/wickra-lib/wickra-radar/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/docs.svg)](https://radar.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/verified.svg)](golden/)
[![Live demo](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/live-demo.svg)](https://live.wickra.org)

---

**See liquidation cascades before they happen — open-interest, funding, order-book and liquidation signals scored across every perp in parallel.**

Your first alert, in the language you use, is at **[radar.wickra.org](https://radar.wickra.org)**;
the formulas of the five signals are in [`docs/SIGNALS.md`](docs/SIGNALS.md). For indicators
over price see [docs.wickra.org](https://docs.wickra.org).

Wickra Radar is one data-driven core, [`wickra-radar-core`](crates/radar-core): a serde
`RadarSpec` is folded over a perp universe — open interest, funding, order-book
and liquidation events — into a `RadarReport` of severity-scored `RadarAlert`s.
Each symbol runs a handful of O(1) streaming signals; the per-signal scores are
aggregated with weights into a single severity in `[0, 1]`. Thousands of symbols
update in parallel, turning the whole market into a **crash early-warning
seismograph** that price-only tools never see.

Because the alert is **data, not code**, the exact same output crosses the C ABI
and WASM unchanged — and stays byte-for-byte identical between the parallel
(rayon) and sequential (the WASM fallback) builds. The core is exposed as a
**JSON-over-C-ABI data API** (`Radar::command`) in **Rust, Python, Node.js, WASM,
C, C++, C#, Go, Java and R**, with a command-line reference consumer.

- **OI delta** — a burst in open interest over a rolling window.
- **Funding flip** — funding rate crossing zero (longs ↔ shorts pay).
- **Book imbalance** — resting bid/ask liquidity skew.
- **Liquidation cluster** — liquidation events bunching in a short window.
- **OI / price divergence** — open interest rising while price stalls or falls.

```bash
# Scan a perp universe from a spec + an event batch, raw RadarReport JSON
# (the same bytes every binding returns):
cargo run -p wickra-radar -- --spec golden/specs/composite.json --stdin --format json < golden/events.json

# Human-readable table of alerts:
cargo run -p wickra-radar -- --spec golden/specs/composite.json --stdin < golden/events.json
```

```text
symbol   severity              signal
SOLUSDT    0.5176 [#####     ]  oi_price_divergence(2,0.1)=1.0000
ETHUSDT    0.2588 [###       ]  funding_flip(0.0005)=1.0000
2 alert(s), 5 scanned
```

## Status

**0.2.4 — the current release.** Five signals, in one scan or event by event. The command
line tool comes with `cargo install wickra-radar`; what is planned is in
[ROADMAP.md](ROADMAP.md).

## Documentation

- [Architecture](ARCHITECTURE.md) — from an event to an alert.
- [Signals](docs/SIGNALS.md) and [scoring](docs/SCORING.md) — what each parameter does, and how five scores become one severity.
- [Events](docs/EVENTS.md) — what you have to feed in, per signal.
- [Streaming](docs/STREAMING.md) and the [cookbook](docs/Cookbook.md) — for a radar that runs all day.

## Quickstart

The `--spec` file is a `RadarSpec`; events are read either from `--stdin` (one
JSON object `{"SYMBOL":[event, …], …}`) or from `--events <dir>`, a directory of
per-symbol `<SYMBOL>.jsonl` files (one JSON `Event` per line). `--limit` and
`--threshold` override the spec.

## RadarSpec / signals

A spec is a JSON (or TOML) document: a list of `signals`, an optional severity
`threshold`, and an optional top-N `limit`. Each signal names a `kind`, its
numeric `params`, and an optional `weight` (default `1.0`). The report scores
every symbol, keeps those at or above `threshold`, and returns the top `limit`
sorted by severity (descending), then symbol (ascending).

```json
{
  "signals": [
    { "kind": "oi_delta", "params": [2.0, 0.1], "weight": 1.0 },
    { "kind": "funding_flip", "params": [0.0005], "weight": 2.0 },
    { "kind": "book_imbalance", "params": [1.0], "weight": 1.0 },
    { "kind": "liq_cluster", "params": [5.0, 30.0], "weight": 1.5 },
    { "kind": "oi_price_divergence", "params": [2.0, 0.1], "weight": 3.0 }
  ],
  "threshold": 0.2,
  "limit": 3
}
```

- **Signals** (`kind`): `oi_delta`, `funding_flip`, `book_imbalance`, `liq_cluster`, `oi_price_divergence`.
- **Alert** — `RadarAlert { symbol, severity, factors, ts }`; `factors` is the
  per-signal score map plus the aggregated `severity`, so every alert explains
  itself. The report is `RadarReport { alerts, scanned }`.

## Streaming, and why it is deterministic

`scan` folds a whole batch at once; `feed` / `feed_batch` drive the same per-symbol
state incrementally and `alerts` reads the report at any point — the streaming
path and the batch path go through one shared `report_from_states`, so they
return **byte-identical** JSON. The parallel (rayon) and sequential builds agree
bit-for-bit too: alerts sort by a total order (`f64::total_cmp` on severity, then
symbol), never a partial float compare.

## Use in any language

Two events are enough to see a funding flip. In Python:

```python
from wickra_radar import Radar
r = Radar('{"signals":[{"kind":"funding_flip","params":[0.0005]}],"threshold":0.0}')
report = r.command('{"cmd":"scan","events":{"AAA":['
                   '{"kind":"derivatives","ts":1,"open_interest":1.0,"funding_rate":0.0003,"mark_price":50.0},'
                   '{"kind":"derivatives","ts":2,"open_interest":1.0,"funding_rate":-0.0004,"mark_price":50.0}]}}')
# report is a JSON RadarReport: {"alerts":[{"symbol":"AAA","severity":1.0,...}],"scanned":1}
```

The same two events open the pages for [Node.js](bindings/node/README.md),
[Python](bindings/python/README.md), [Go](bindings/go/README.md),
[Java](bindings/java/README.md), [C#](bindings/csharp/README.md),
[C and C++](bindings/c/README.md), [R](bindings/r/README.md) and
[WebAssembly](bindings/wasm/README.md), each with its install line. Rust programs depend on
`wickra-radar-core`.

## Project layout

```
crates/radar-core     the data-driven core (RadarSpec, Universe, signals, aggregate, scan, command_json)
crates/radar-cli      the CLI (bin: wickra-radar)
crates/radar-bench    criterion benchmarks
bindings/{python,node,wasm,c,go,csharp,java,r}   the ten-language surface
golden/               a deterministic event universe, specs, and byte-exact expected reports
fuzz/                 cargo-fuzz targets (spec_parse, command_json, scan)
examples/             one runnable "scan a universe" example per language
```

## Building everything from source

```bash
cargo build --workspace
cargo test  --workspace --all-features
cargo test  --workspace --no-default-features   # sequential build path
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo run -p wickra-radar -- --spec golden/specs/composite.json --stdin --format json < golden/events.json
```

All bindings but Python, Node.js and WASM sit on the C library, which
`cargo build -p wickra-radar-c --release` builds; their READMEs go on from there.

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-radar-core`** — unit tests per signal, the scoring and aggregation
  path, the parallel-versus-sequential parity, property tests over the event
  stream and the command envelope. The golden fixtures in `golden/` are the
  anchor: the same `(spec, events)` pair must scan to the same report bytes
  here as in every binding.
- **Every binding** scans five symbols against the five specs of [`golden/`](golden) and
  compares the reports byte by byte: Python with pytest (and a plain runner on 3.9),
  Node with `node --test`, WASM through the nodejs build, C and C++ through
  `ctest`, C# with `dotnet test`, Go with `go test`, Java with JUnit, and R
  with the shipped `tests/smoke.R` plus the repository's `run_tests.R`.
- **Examples** — CI runs every program and looks for the alert on `AAA`; the script of
  the web page is only parsed.
- **Fuzz** — `fuzz/` holds libFuzzer targets over spec parsing, the command
  envelope and the scan; CI runs each for a short smoke.

## Requirements

The oldest versions supported: Python 3.9, Node.js 22, Go 1.23, Java 22, R 4.1, .NET 8. From
source it takes Rust 1.87, 1.88 for the Node.js binding, and for the C and C++ examples
a C11 / C++17 compiler with CMake 3.15.

## Benchmarks

All five signals over 1 000 perps take about 3.7 ms, over 10 000 about 37; four times the
events per perp add next to nothing. Setup and table: [BENCHMARKS.md](BENCHMARKS.md).

## Ecosystem

An alert says that something is going on. To feed the radar, and to find out what it saw:

- [**wickra-exchange**](https://github.com/wickra-lib/wickra-exchange) — funding, open
  interest, books and liquidations from ten exchanges.
- [**wickra-copilot**](https://github.com/wickra-lib/wickra-copilot) — the facts behind a
  move as sentences, for you or for a language model.
- [**wickra-xray**](https://github.com/wickra-lib/wickra-xray) — the liquidation map and
  the divergence of one symbol, drawn.

For the whole family see [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Commits are signed and in English; open a PR against `main`.

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Report
vulnerabilities privately — never in a public issue.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Radar is analysis software: it computes early-warning signals over
historical and live market data. It is provided "as is", without warranty of any
kind, and is **not financial advice** — it places no orders. Trading carries risk
of loss; review the code and use at your own discretion.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-radar">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-radar/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-radar/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-radar star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/star-history.svg">
</p>
