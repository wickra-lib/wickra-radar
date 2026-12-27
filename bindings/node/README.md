<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/npm.svg)](https://www.npmjs.com/package/wickra-radar)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — Node.js

---

**See liquidation cascades before they happen — for Node.js. `npm install wickra-radar` — prebuilt native binary, no system dependencies.**

Behind a liquidation bot there are usually five WebSockets and a pile of `if`s. This keeps
the WebSockets and replaces the `if`s by one number per perp, between 0 and 1.

## Install

```bash
npm install wickra-radar     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```sh
npm install
npm run build
npm test
```

## Quick start

```js
const { Radar } = require("wickra-radar");

const spec = JSON.stringify({
  symbols: ["AAA"],
  signals: [{ kind: "funding_flip", params: [0.0005] }],
  threshold: 0.0,
});

const radar = new Radar(spec);
const report = JSON.parse(radar.command(JSON.stringify({ cmd: "scan", events: {
  AAA: [
    { kind: "derivatives", ts: 1, open_interest: 1.0, funding_rate: 0.0003, mark_price: 50.0 },
    { kind: "derivatives", ts: 2, open_interest: 1.0, funding_rate: -0.0004, mark_price: 50.0 },
  ],
}})));
console.log(report.scanned, report.alerts[0].symbol); // 1 AAA
```

### Surface

```js
// In the message handler of a WebSocket: one event in, the current alerts out
radar.command(JSON.stringify({ cmd: "feed", symbol: "AAA", event }));
const { alerts } = JSON.parse(radar.command('{"cmd":"alerts"}'));
```

`new Radar("{}")` starts without signals and takes them by `set_spec`; it throws on a spec
with a mistake. `command` does not throw for an odd event, it answers `{ ok: false, error }`.
[All commands](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

A scan of 1 000 perps is about 3.7 ms on the event loop, one of 100 about 0.43
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://radar.wickra.org/api/node>
- **Example:** [`examples/node/scan.js`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/node/scan.js)
- **Running it live:** [STREAMING.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/STREAMING.md#driving-a-live-radar)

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

[napi-rs]: https://napi.rs
