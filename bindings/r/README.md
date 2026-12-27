<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — R

---

**See liquidation cascades before they happen — for R. `install.packages("wickraradar", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Early warning as a statistic: five signals per perpetual, each scaled to between 0 and 1,
and their weighted mean. What the weights should be is a question for your data.

## Install

```r
install.packages("wickraradar", repos = "https://wickra-lib.r-universe.dev")
```

Have R 4.1 or later and a C compiler ready, Rtools under Windows. The scorer is a library of
its own that the installation takes from the release.

### Building from this repository (contributors)

```bash
cargo build -p wickra-radar-c --release
export WKRADAR_INC="$PWD/bindings/c/include" WKRADAR_LIB="$PWD/target/release"   # nothing is taken from the release then
export LD_LIBRARY_PATH="$WKRADAR_LIB:$LD_LIBRARY_PATH"                           # PATH on Windows
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

## Quick start

```r
library(wickraradar)

spec <- paste0(
  '{"symbols":["AAA"],"signals":[{"kind":"funding_flip",',
  '"params":[0.0005]}],"threshold":0.0}'
)

radar <- wkradar_new(spec)
report <- wkradar_command(radar, paste0(
  '{"cmd":"scan","events":{"AAA":[',
  '{"kind":"derivatives","ts":1,"open_interest":1.0,"funding_rate":0.0003,"mark_price":50.0},',
  '{"kind":"derivatives","ts":2,"open_interest":1.0,"funding_rate":-0.0004,"mark_price":50.0}]}}'
))
cat(report, "\n")
cat(wkradar_version(), "\n")
```

### API

Read with `jsonlite::fromJSON`, `alerts$factors` is a data frame with a column for each
signal. `wkradar_new` stops with an error on a spec it cannot use; `wkradar_command` returns
a string in any case, with `"ok":false` where something was wrong. The
[commands](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol)
include `feed` for events one by one.

## Benchmark

About 3.8 ms in the core for 1 000 perps with 64 events each
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://radar.wickra.org/api/r>
- **Example:** [`examples/r/scan.R`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/r/scan.R)
- **The weighted mean, written out:** [SCORING.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/SCORING.md#severity--the-weighted-mean)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-radar/blob/main/SECURITY.md>.

## Disclaimer

Wickra Radar is analysis software: it computes early-warning signals over
historical and live market data. It is provided "as is", without warranty of any
kind, and is **not financial advice** — it places no orders. Trading carries risk
of loss; review the code and use at your own discretion.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-radar/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-radar/blob/main/LICENSE-MIT) at your option.
