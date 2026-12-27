# Wickra Radar examples — C#

`Scan/Program.cs` watches the funding of one perp turn, through the
[C# binding](../../bindings/csharp). Cargo builds the scorer that it loads:

```bash
cargo build -p wickra-radar-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Scan
```

## The examples

| Example | What it does |
|---------|--------------|
| `Scan/Program.cs` | Reports `alerts: 1`. |
