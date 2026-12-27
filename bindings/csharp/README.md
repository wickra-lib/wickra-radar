<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/nuget.svg)](https://www.nuget.org/packages/Wickra.Radar)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — C#

---

**See liquidation cascades before they happen — for C#. `dotnet add package Wickra.Radar` — prebuilt native library, no system dependencies.**

A hosted service that watches every perpetual and turns the light red before the cascade:
feed it from your exchange client, poll the alerts, push the worst to the desk.

## Install

```bash
dotnet add package Wickra.Radar     # .NET 8 or later
```

Nothing has to be put on a search path; the scoring library lies in the package, one for
each platform.

## Quick start

```csharp
using Wickra.Radar;

const string spec = """
{"symbols":["BTCUSDT","ETHUSDT"],
 "signals":[{"kind":"funding_flip","params":[0.0005]},
            {"kind":"oi_delta","params":[3,0.1]}],
 "threshold":0.2}
""";

using var radar = new Radar(spec);

// Feed events as they arrive ...
radar.Command("""{"cmd":"feed","symbol":"BTCUSDT","event":{"kind":"derivatives","ts":1,"open_interest":100.0,"funding_rate":0.0004,"mark_price":60000.0}}""");
radar.Command("""{"cmd":"feed","symbol":"BTCUSDT","event":{"kind":"derivatives","ts":2,"open_interest":101.0,"funding_rate":-0.0004,"mark_price":60000.0}}""");

// ... and read the alerts whenever you like.
Console.WriteLine(radar.Command("""{"cmd":"alerts"}""")); // the funding of BTCUSDT flipped
```

A recording can be scored in one go with `scan` and its events by symbol; the report is the
same, byte for byte. A spec that cannot be read ends in an `ArgumentException`, an event that
cannot be read in an answer with `"ok":false`. For the other commands see
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

About 3.7 ms in the core for 1 000 perps and all five signals
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)), so
the alerts can be read after every single event.

## Documentation

- **C# API page:** <https://radar.wickra.org/api/csharp>
- **A scan instead of a stream:** [`Program.cs`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/csharp/Scan/Program.cs)
- **How the severity comes about:** [SCORING.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/SCORING.md)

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
