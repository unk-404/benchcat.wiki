# Source formats

Cards below are generated from mock inputs by `cargo run --example sources`.
Each card is parsed by the corresponding `.oops` source or built-in adapter.

| Format | OOPS | Parser | Description |
|---|---|---|---|
| `go` | OOPS v1 | [`sources/go.oops`](https://github.com/unk-404/benchcat/blob/master/sources/go.oops) | go test -bench columns; ns/op |
| `jmh` | OOPS v1 | [`sources/jmh.oops`](https://github.com/unk-404/benchcat/blob/master/sources/jmh.oops) | JMH JSON; ns/op lower is better |
| `google` | OOPS v1 | [`sources/google.oops`](https://github.com/unk-404/benchcat/blob/master/sources/google.oops) | cpu_time normalised to ns/op |
| `google-console` | OOPS v1 | [`sources/google_console.oops`](https://github.com/unk-404/benchcat/blob/master/sources/google_console.oops) | BM_ columns copied from the console table |
| `swift` | OOPS v1 | [`sources/swift.oops`](https://github.com/unk-404/benchcat/blob/master/sources/swift.oops) | swift-benchmark --format json |
| `androidx` | OOPS v1 | [`sources/androidx.oops`](https://github.com/unk-404/benchcat/blob/master/sources/androidx.oops) | benchmarkData.json; ns/op or ms/op |
| `phpbench` | OOPS v1 | [`sources/phpbench.oops`](https://github.com/unk-404/benchcat/blob/master/sources/phpbench.oops) | PHPBench JSONL report |
| `techempower` | OOPS v1 | [`sources/techempower.oops`](https://github.com/unk-404/benchcat/blob/master/sources/techempower.oops) | results.json rawData; req/s higher is better |
| `benchmark-test-human` | OOPS v1 | [`sources/benchmark_test_human.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmark_test_human.oops) | Dart benchmark_test default output |
| `benchmark-test-benchmarkjs` | OOPS v1 | [`sources/benchmark_test_benchmarkjs.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmark_test_benchmarkjs.oops) | Dart benchmark_test --output=benchmarkjs |
| `benchmark-runner` | OOPS v1 | [`sources/benchmark_runner.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmark_runner.oops) | Dart benchmark_runner report blocks |
| `criterion` | OOPS v1 | [`sources/criterion.oops`](https://github.com/unk-404/benchcat/blob/master/sources/criterion.oops) | criterion target directory |
| `benchmark-test-jsonl` | built-in | built-in | Dart benchmark_test --output=jsonl |
| `benchmarkdotnet` | OOPS v2 | [`sources/benchmarkdotnet.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmarkdotnet.oops) | C#/.NET Markdown and CSV tables; ns/op or us/op |
| `hyperfine` | built-in | built-in | hyperfine --export-json |

## Go testing

`go` · **OOPS v1**

![Go testing](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/go.svg)

go test -bench columns; ns/op

Source preset: [`sources/go.oops`](https://github.com/unk-404/benchcat/blob/master/sources/go.oops)

## JMH

`jmh` · **OOPS v1**

![JMH](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/jmh.svg)

JMH JSON; ns/op lower is better

Source preset: [`sources/jmh.oops`](https://github.com/unk-404/benchcat/blob/master/sources/jmh.oops)

## Google Benchmark JSON

`google` · **OOPS v1**

![Google Benchmark JSON](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/google.svg)

cpu_time normalised to ns/op

Source preset: [`sources/google.oops`](https://github.com/unk-404/benchcat/blob/master/sources/google.oops)

## Google Benchmark console

`google-console` · **OOPS v1**

![Google Benchmark console](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/google-console.svg)

BM_ columns copied from the console table

Source preset: [`sources/google_console.oops`](https://github.com/unk-404/benchcat/blob/master/sources/google_console.oops)

## swift-benchmark

`swift` · **OOPS v1**

![swift-benchmark](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/swift.svg)

swift-benchmark --format json

Source preset: [`sources/swift.oops`](https://github.com/unk-404/benchcat/blob/master/sources/swift.oops)

## AndroidX Benchmark

`androidx` · **OOPS v1**

![AndroidX Benchmark](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/androidx.svg)

benchmarkData.json; ns/op or ms/op

Source preset: [`sources/androidx.oops`](https://github.com/unk-404/benchcat/blob/master/sources/androidx.oops)

## PHPBench

`phpbench` · **OOPS v1**

![PHPBench](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/phpbench.svg)

PHPBench JSONL report

Source preset: [`sources/phpbench.oops`](https://github.com/unk-404/benchcat/blob/master/sources/phpbench.oops)

## TechEmpower

`techempower` · **OOPS v1**

![TechEmpower](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/techempower.svg)

results.json rawData; req/s higher is better

Source preset: [`sources/techempower.oops`](https://github.com/unk-404/benchcat/blob/master/sources/techempower.oops)

## benchmark_test human

`benchmark-test-human` · **OOPS v1**

![benchmark_test human](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/benchmark-test-human.svg)

Dart benchmark_test default output

Source preset: [`sources/benchmark_test_human.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmark_test_human.oops)

## benchmark_test BenchmarkJS

`benchmark-test-benchmarkjs` · **OOPS v1**

![benchmark_test BenchmarkJS](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/benchmark-test-benchmarkjs.svg)

Dart benchmark_test --output=benchmarkjs

Source preset: [`sources/benchmark_test_benchmarkjs.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmark_test_benchmarkjs.oops)

## benchmark_runner

`benchmark-runner` · **OOPS v1**

![benchmark_runner](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/benchmark-runner.svg)

Dart benchmark_runner report blocks

Source preset: [`sources/benchmark_runner.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmark_runner.oops)

## Criterion

`criterion` · **OOPS v1**

![Criterion](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/criterion.svg)

criterion target directory

Source preset: [`sources/criterion.oops`](https://github.com/unk-404/benchcat/blob/master/sources/criterion.oops)

## benchmark_test JSONL

`benchmark-test-jsonl` · **built-in**

![benchmark_test JSONL](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/benchmark-test-jsonl.svg)

Dart benchmark_test --output=jsonl

## BenchmarkDotNet

`benchmarkdotnet` · **OOPS v2**

![BenchmarkDotNet](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/benchmarkdotnet.svg)

C#/.NET Markdown and CSV tables; ns/op or us/op

Source preset: [`sources/benchmarkdotnet.oops`](https://github.com/unk-404/benchcat/blob/master/sources/benchmarkdotnet.oops)

## hyperfine

`hyperfine` · **built-in**

![hyperfine](https://raw.githubusercontent.com/unk-404/benchcat/master/assets/sources/hyperfine.svg)

hyperfine --export-json
