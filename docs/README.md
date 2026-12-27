# Documentation

**[radar.wickra.org](https://radar.wickra.org)** takes you from the package to the first
alert. These pages are for the time after it, when you ask why a perp scored 0.52:

- [`SIGNALS.md`](SIGNALS.md) — the five signals, their formulas and parameters
- [`SCORING.md`](SCORING.md) — weights, severity, threshold and limit
- [`EVENTS.md`](EVENTS.md) — the kinds of event, and which signal needs which
- [`STREAMING.md`](STREAMING.md) — feeding event by event, and why it equals a scan
- [`Cookbook.md`](Cookbook.md) — commands and snippets
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — the pipeline, and the commands of a `Radar`

## Editing the docs

Somebody's alarm depends on the numbers in `SIGNALS.md`. A pull request that alters a
formula changes the page, the code and the reports in [`golden/`](../golden) together, and
the changelog names the signal. The website is maintained in
[wickra-radar-site](https://github.com/wickra-lib/wickra-radar-site).
