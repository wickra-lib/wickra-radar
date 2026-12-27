# Wickra Radar examples — R

`scan.R` scores two funding events with the [R package](../../bindings/r). These lines
install it with a scorer built from the sources around you:

```bash
cargo build -p wickra-radar-c --release
export WKRADAR_INC="$PWD/bindings/c/include" WKRADAR_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKRADAR_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/scan.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `scan.R` | Shows an alert as JSON, with its `factors`. |
