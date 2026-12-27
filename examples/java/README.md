# Wickra Radar examples — Java

`Scan.java` sends a spec and two events to the [Java binding](../../bindings/java). First
build what it runs on:

```bash
cargo build -p wickra-radar-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Scan.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Scan
```

If you are on Windows, write `;` where the class path has a `:`. `native.lib.dir` is there
because the classes come from the checkout and not from the jar.

## The examples

| Example | What it does |
|---------|--------------|
| `Scan.java` | Prints the report with its one alert. |
