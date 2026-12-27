# Wickra Radar WASM examples

`scan.html` raises an alert in the browser. Its two events stand in the script; exchange
them for a WebSocket and you have the beginning of a dashboard.

## Build

```bash
wasm-pack build bindings/wasm --target web     # scan.html takes the module from its pkg/
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/scan.html>. Over `file://` a browser keeps
the module from loading.

## Demos

| Demo | What it shows |
|------|---------------|
| `scan.html` | Severity and factors of the alert. Make the second funding rate positive, and the severity falls: without the flip the score is not doubled. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — from npm into a bundled page;
  there is no `init()` to call then.
- [`docs/SIGNALS.md`](../../docs/SIGNALS.md) — four more signals to put into the spec.
