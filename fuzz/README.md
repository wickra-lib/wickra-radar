# Fuzzing Wickra Radar

An early-warning system that crashes on a strange event fails exactly when events are
strange. Three [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets supply
such events beforehand.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a radar spec, JSON and TOML, and as a config. |
| `command_json` | Arbitrary bytes as a command to a radar that works. |
| `scan` | A spec and a universe of events, neither of them sensible. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu command_json
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu scan
```

None of the three stops on its own account. For a quick check do as CI does:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
