<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/npm.svg)](https://www.npmjs.com/package/wickra-radar-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — WASM

---

**See liquidation cascades before they happen — for WASM. `npm install wickra-radar-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A heat map of the perp market in a browser tab: public WebSockets bring the events, this
module scores them, and the tiles take their colour from the severity. The tab scores perp
after perp on one thread and arrives at the numbers a server would.

## Install

```bash
npm install wickra-radar-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # into pkg/; its init() is awaited by the page itself
```

## Quick start

```js
import { Radar, version } from "wickra-radar-wasm";

const spec = JSON.stringify({
  symbols: ["AAA"],
  signals: [{ kind: "funding_flip", params: [0.0005] }],
  threshold: 0.0,
});

const radar = new Radar(spec);
const events = {
  AAA: [
    { kind: "derivatives", ts: 1, open_interest: 1.0, funding_rate: 0.0003, mark_price: 50.0 },
    { kind: "derivatives", ts: 2, open_interest: 1.0, funding_rate: -0.0004, mark_price: 50.0 },
  ],
};
const report = JSON.parse(radar.command(JSON.stringify({ cmd: "scan", events })));

console.log(report.scanned, report.alerts[0].symbol);
console.log(version());
```

### API

For the WebSockets use `feed`, and read `alerts` once per frame; both are among the
[seven commands](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol).
A mistake in the spec throws, one in an event gives `{ ok: false, error }`. Call
`radar.free()` when the map is closed.

## Benchmark

Nothing has been measured in a browser so far. The parallel, native scan of 1 000 perps
takes about 3.7 ms, and here one thread has to do it
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://radar.wickra.org/api/wasm>
- **Alerts as a table:** [`examples/wasm/scan.html`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/wasm/scan.html)
- **Turning messages into events:** [EVENTS.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/EVENTS.md#event-kinds)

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
