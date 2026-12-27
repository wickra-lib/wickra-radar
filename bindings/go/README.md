<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-radar-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — Go

---

**See liquidation cascades before they happen — for Go. `go get github.com/wickra-lib/wickra-radar-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

A pager for funding and liquidations: let a small Go service read the public streams of an
exchange, and have it wake somebody only when several signals agree on a symbol.

## Install

```bash
go get github.com/wickra-lib/wickra-radar-go     # uses cgo, so install a C compiler too
```

It links the scorer that the module carries for your platform. The Windows one,
`wickra_radar.dll`, has to travel with the finished program.

### Building from this repository (contributors)

```bash
cargo build -p wickra-radar-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_radar.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	wickra "github.com/wickra-lib/wickra-radar-go"
)

func main() {
	spec := `{"symbols":["AAA"],"signals":[{"kind":"funding_flip","params":[0.0005]}],"threshold":0.0}`
	r, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer r.Close()

	events := map[string]any{"AAA": []map[string]any{
		{"kind": "derivatives", "ts": 1, "open_interest": 1.0, "funding_rate": 0.0003, "mark_price": 50.0},
		{"kind": "derivatives", "ts": 2, "open_interest": 1.0, "funding_rate": -0.0004, "mark_price": 50.0},
	}}
	scan, _ := json.Marshal(map[string]any{"cmd": "scan", "events": events})

	report, _ := r.Command(string(scan))
	fmt.Println(report)
	fmt.Println(wickra.Version())
}
```

In the service replace `scan` by `feed`, one event at a time, and `alerts`; the
[commands](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol)
take the same events. `New` complains about a spec with an error. `Command` complains about
an event in its answer, `"ok":false`, and returns nil.

## Benchmark

With 64 events on each of 10 000 perps, 640 000 in all, a scan takes about 40 ms in the core
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://radar.wickra.org/api/go>
- **Example:** [`examples/go/main.go`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/go/main.go)
- **Keeping false alarms down:** [SCORING.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/SCORING.md#tuning-threshold-and-limit)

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
