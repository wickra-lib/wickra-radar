# Wickra Radar examples

A runnable "scan a perp universe" example in every language. Each one builds a
Radar from the same spec (a single `funding_flip` signal), scans a two-event
inline universe (funding flips `+0.0003 → -0.0004` on `AAA`) and prints the
version and the report.

One alert comes out, with the severity 1. Every command is run in the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Calls the function `scan`, no handle and no command. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-radar-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `scan.c` | One scan. |
| `scan.cpp` | One scan, then the same two events fed one after the other. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-radar-c --release
dotnet run --project examples/csharp/Scan
```

| Example | What it does |
| --- | --- |
| `Scan/Program.cs` | Prints the number of alerts below the report. |

## Go — `examples/go/`

```bash
cargo build -p wickra-radar-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `main.go` | Hands constants to `Command`. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/scan.R
```

| Example | What it does |
| --- | --- |
| `scan.R` | Joins the command with `paste0`. |

## Java — `examples/java/`

```bash
cargo build -p wickra-radar-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Scan.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Scan
```

| Example | What it does |
| --- | --- |
| `Scan.java` | Two constants, one call. |

## Python — `examples/python/`

```bash
pip install wickra-radar
python examples/python/scan.py
```

| Example | What it does |
| --- | --- |
| `scan.py` | Counts the alerts with `len`. |

## Node.js — `examples/node/`

It takes the addon from `../../bindings/node`; build it, then run:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/scan.js
```

| Example | What it does |
| --- | --- |
| `scan.js` | Prints the report as a string and as a count. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/scan.html
```

| Example | What it does |
| --- | --- |
| `scan.html` | A row per alert, its factors spelled out. |

## Example datasets

The events are in the programs. More of them, for five perps and all five signals, are in
[`../golden/events.json`](../golden/events.json), which the
[quickstart](../README.md#quickstart) pipes into the command line tool.
