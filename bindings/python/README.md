<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Radar — a liquidation-cascade early-warning radar over open interest, funding, order-book and liquidation events" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/ci.svg)](https://github.com/wickra-lib/wickra-radar/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-radar)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/pypi.svg)](https://pypi.org/project/wickra-radar/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-radar/license.svg)](https://github.com/wickra-lib/wickra-radar#license)

# Wickra Radar — Python

---

**See liquidation cascades before they happen — for Python. `pip install wickra-radar` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Would the warning have come in time? Scan the hour before a crash from your recordings,
change a weight, scan again. When the spec is good, the same file runs live.

## Install

```bash
pip install wickra-radar     # CPython 3.9 or newer, no dependencies
```

### Building from this repository (contributors)

```sh
maturin develop --release
pytest -q
```

## Quick start

```python
import json
from wickra_radar import Radar

spec = json.dumps({
    "symbols": ["AAA"],
    "signals": [{"kind": "funding_flip", "params": [0.0005]}],
    "threshold": 0.0,
})

radar = Radar(spec)
report = json.loads(radar.command(json.dumps({"cmd": "scan", "events": {
    "AAA": [
        {"kind": "derivatives", "ts": 1, "open_interest": 1.0, "funding_rate": 0.0003, "mark_price": 50.0},
        {"kind": "derivatives", "ts": 2, "open_interest": 1.0, "funding_rate": -0.0004, "mark_price": 50.0},
    ],
}})))
print(report["scanned"], report["alerts"][0]["symbol"])  # 1 AAA
```

### Surface

`report["alerts"][0]["factors"]` holds the score of each signal, which is what you look at
when you tune. `feed` and `alerts` take the place of `scan` for live events; they and the
others are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/ARCHITECTURE.md#the-command-protocol).
`Radar` raises `ValueError` for a wrong spec, a wrong event yields a dict with
`"ok": False`.

## Benchmark

A thousand specs tried on a hundred perps are less than half a second of scanning, at about
0.43 ms each
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-radar/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://radar.wickra.org/api/python>
- **Example:** [`examples/python/scan.py`](https://github.com/wickra-lib/wickra-radar/blob/main/examples/python/scan.py)
- **What each parameter does:** [SIGNALS.md](https://github.com/wickra-lib/wickra-radar/blob/main/docs/SIGNALS.md)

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

[PyO3]: https://pyo3.rs
[maturin]: https://www.maturin.rs
