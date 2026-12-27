# Wickra Radar examples — Go

`main.go` is a radar without a feed: the events are written into the source and scanned by
the [Go binding](../../bindings/go). The scorer to link with is not in this repository; make
it and move it into place:

```bash
cargo build -p wickra-radar-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_radar.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `main.go` | Prints one alert, on `AAA`. |
