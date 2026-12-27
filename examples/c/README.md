# Wickra Radar — C / C++ examples

Two events, one alert: `scan.c` gets it with the four functions in
[`wickra_radar.h`](../../bindings/c/include/wickra_radar.h), `scan.cpp` with the class in
[`wickra_radar.hpp`](../../bindings/c/include/wickra_radar.hpp), and that in two ways.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-radar-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/scan.c -I bindings/c/include -L target/release -lwickra_radar -lm -o scan
LD_LIBRARY_PATH=target/release ./scan        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/scan.c -I bindings/c/include target/release/wickra_radar.dll -lm -o scan.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `scan.c` | Scans the universe and prints the report. |
| `scan.cpp` | Scans it, then feeds it, and reads the alerts of the second way too. |
| `golden_test.c` | A test: the five reports of [`golden/`](../../golden), byte for byte. |

## Usage shape

The second half of `scan.cpp` is the live case. Between two days, or after a gap in the
feed, send `reset`, so that old events no longer count.
