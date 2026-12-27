<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-radar)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — Java

---

**See liquidation cascades before they happen — for Java. `org.wickra:wickra-radar` — prebuilt native library inside the jar, no JNI, no system dependencies.**

Risk limits that react to the market and not only to the position: score every perp your
desk trades, and let a high severity cut the size your order gateway accepts.

## Requirements

The binding calls native code through the API that became final in Java 22, so use that or a
later one and start it with `--enable-native-access=ALL-UNNAMED`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-radar</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-radar:0.2.3")
```

One jar serves all platforms, with a scorer for each inside. Your own build of the scorer,
from `cargo build -p wickra-radar-c`, takes its place with `-Dnative.lib.dir=target/debug`.

## Quick start

```java
import org.wickra.radar.Radar;

String spec = """
    {"symbols":["AAA"],"signals":[{"kind":"funding_flip","params":[0.0005]}],"threshold":0.0}""";

try (Radar radar = new Radar(spec)) {
    String report = radar.command("""
        {"cmd":"scan","events":{"AAA":[
        {"kind":"derivatives","ts":1,"open_interest":1.0,"funding_rate":0.0003,"mark_price":50.0},
        {"kind":"derivatives","ts":2,"open_interest":1.0,"funding_rate":-0.0004,"mark_price":50.0}]}}""");
    System.out.println(report);
}
System.out.println(Radar.version());
```

### API

For a gateway use `feed` and `alerts` instead of `scan`; the seven commands stand in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol).
`factors` in an alert gives the score of each signal, enough to write the reason into a log.
Expect `IllegalArgumentException` from the constructor alone; an event it does not
understand gives `"ok":false`.

## Benchmark

37 ms for 10 000 perps with 16 events each, 40 with 64, both in the core: it is the number
of symbols that counts
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://radar.wickra.org/api/java>
- **Example:** [`examples/java/Scan.java`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/java/Scan.java)
- **Scores in an alert:** [SCORING.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/SCORING.md#the-factors-map)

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
