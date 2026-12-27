<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/release.svg)](https://github.com/wickra-lib/wickra-radar/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — C / C++

---

**See liquidation cascades before they happen — for C / C++. `cargo build -p wickra-radar-c --release` — a prebuilt shared/static library plus a generated `wickra_radar.h`, no system dependencies.**

A risk guard for an engine in C or C++: hand over each funding, open-interest, book and
liquidation event as it comes, and read how dangerous every perp looks at the moment.

## Install

```bash
# wickra-radar-c-<target>.tar.gz with the headers for C and C++, shared and static library:
#   https://github.com/wickra-lib/wickra-radar/releases
# or from a checkout, into target/release/:
cargo build -p wickra-radar-c --release
```

## Quick start

[`examples/c/scan.c`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/c/scan.c) lets the funding of one perp turn negative and gets an alert:

```c
/* A minimal C example: scan a perp universe through the wickra-radar C ABI. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_radar.h"

static const char *SPEC =
    "{\"symbols\":[\"AAA\"],\"signals\":["
    "{\"kind\":\"funding_flip\",\"params\":[0.0005]}],\"threshold\":0.0}";

static const char *SCAN =
    "{\"cmd\":\"scan\",\"events\":{\"AAA\":["
    "{\"kind\":\"derivatives\",\"ts\":1,\"open_interest\":1.0,\"funding_rate\":0.0003,\"mark_price\":50.0},"
    "{\"kind\":\"derivatives\",\"ts\":2,\"open_interest\":1.0,\"funding_rate\":-0.0004,\"mark_price\":50.0}]}}";

/* Length-out protocol: learn the length, then read into a caller buffer.
   Returns a malloc'd NUL-terminated string the caller must free, or NULL. */
static char *run(WickraRadar *radar, const char *cmd) {
    int len = wickra_radar_command(radar, cmd, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        return NULL;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        return NULL;
    }
    wickra_radar_command(radar, cmd, buf, (size_t)len + 1);
    return buf;
}

int main(void) {
    WickraRadar *radar = wickra_radar_new(SPEC);
    if (!radar) {
        fprintf(stderr, "failed to build radar\n");
        return 1;
    }

    char *report = run(radar, SCAN);
    if (!report) {
        wickra_radar_free(radar);
        return 1;
    }

    printf("wickra-radar %s\n", wickra_radar_version());
    printf("report: %s\n", report);

    free(report);
    wickra_radar_free(radar);
    return 0;
}
```

### Surface

```c
#include "wickra_radar.h"

WickraRadar *wickra_radar_new(const char *spec_json);
void        wickra_radar_free(WickraRadar *handle);
int32_t     wickra_radar_command(WickraRadar *handle,
                                const char *cmd_json,
                                char *out, size_t cap);
const char *wickra_radar_version(void);
```

An event is acknowledged with `{"ok":true}`, which fits anywhere; for the alerts let the
radar say how much room they need:

```c
char ok[64];
wickra_radar_command(r, feed_cmd, ok, sizeof ok);

const char *ask = "{\"cmd\":\"alerts\"}";
int32_t len = wickra_radar_command(r, ask, NULL, 0);
char *alerts = malloc((size_t)len + 1);                   /* and one for the NUL */
wickra_radar_command(r, ask, alerts, (size_t)len + 1);
/* len < 0: -1 a null pointer, -2 the command is not UTF-8, -3 a panic was caught */
```

If a buffer was too small nothing is lost and nothing happens twice: the answer waits for
the same command to come again. `wickra_radar_new` takes `"{}"` for a radar without signals
and answers `NULL` to a spec it cannot read. A command it cannot carry out is reported with
`"ok":false`; all seven are named in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

### C++

`wickra::Radar` in `wickra_radar.hpp`, C++17, spares you buffer and `free`. It throws
`wickra::RadarError` for the negative codes and leaves `"ok":false` to you.
[`scan.cpp`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/c/scan.cpp) uses
it for a scan and for a stream.

### Header generation

```sh
# after a change to the ABI; a stale header does not pass CI
cbindgen --config cbindgen.toml --crate wickra-radar-c --output include/wickra_radar.h
```

## Benchmark

100 perps with five signals are scored in about 0.43 ms, 10 000 in 37:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://radar.wickra.org/api/c>
- **Examples:** [`scan.c` and `scan.cpp`](https://github.com/wickra-lib/wickra-radar/tree/main/examples/c)
- **Fields of an event:** [EVENTS.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/EVENTS.md)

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

[cbindgen]: https://github.com/mozilla/cbindgen
