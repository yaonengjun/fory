# 语言命令矩阵（Language Command Matrix）

将此文件作为性能更改后的默认验证矩阵。除非另有说明，命令应从对应语言目录下运行。

各运行时具体的规范性规则现已迁移至 `../../../languages/*.md` 与 `../../../testing/integration-tests.md`。请将本文件作为性能优化的快速检查清单，而非长篇的权威参考。

## Swift

- 构建：`swift build`
- 测试：`swift test`
- Lint：`swiftlint lint --config .swiftlint.yml`
- 基准测试：`cd benchmarks/swift && swift build -c release && ./.build/release/swift-benchmark --duration <N>`
- 性能剖析（macOS sample）：先以较长时长运行基准测试，然后执行 `sample <pid> 10 1 -mayDie -file /tmp/<name>.sample.txt`

## C++

- 构建：`bazel build //cpp/...`
- 测试：`bazel test $(bazel query //cpp/...)`
- 性能测试：`bazel test $(bazel query //cpp/fory/serialization/...)`
- 性能剖析：使用 `CONTRIBUTING.md` 和 `docs/cpp_debug.md` 中仓库认可的采样工具

## Java

- 构建：`mvn -T16 package`
- 测试：`mvn -T16 test`
- 按需进行格式/代码风格检查：`spotless:check`、`checkstyle:check`
- 性能剖析：对完全相同的基准/测试负载使用 JFR 或 async-profiler

## Python/Cython

- 安装：`pip install -v -e .`
- 测试（python 模式）：`ENABLE_FORY_CYTHON_SERIALIZATION=0 pytest -v -s .`
- 测试（cython 模式）：`ENABLE_FORY_CYTHON_SERIALIZATION=1 pytest -v -s .`
- 格式化/Lint：`ruff format . && ruff check --fix .`
- 性能剖析：按需使用 `py-spy`、`cProfile` 与 Cython 注解（annotations）

## Rust

- 构建：`cargo build`
- 检查：`cargo check`
- Lint：`cargo clippy --all-targets --all-features -- -D warnings`
- 测试：`cargo test --features tests`
- 性能剖析：对基准测试或目标测试使用 flamegraph/perf 工具链

## Go

- 构建：`go build`
- 测试：`go test -v ./...`
- 格式化：`go fmt ./...`
- 性能剖析：`pprof`（`go test -bench` + cpu/mem profiles）

## C\#

- 构建：`dotnet build Fory.sln -c Release --no-restore`
- 测试：`dotnet test Fory.sln -c Release`
- 格式检查：`dotnet format Fory.sln --verify-no-changes`
- 性能剖析：在基准/测试运行中使用 `dotnet-trace` / `dotnet-counters`

## JavaScript/TypeScript

- 安装：`npm install`
- 测试：`node ./node_modules/.bin/jest --ci --reporters=default --reporters=jest-junit`
- Lint：`git ls-files -- '*.ts' | xargs -P 5 node ./node_modules/.bin/eslint`

## Dart

- 代码生成：`dart run build_runner build`
- 测试：`dart test`
- 分析/修复：`dart analyze && dart fix --dry-run`

## Kotlin

- 构建：`mvn clean package`
- 测试：`mvn test`

## Scala

- 构建：`sbt compile`
- 测试：`sbt test`
- 格式化：`sbt scalafmt`

## 跨语言 Xlang 验证（Cross-Language Xlang Verification）

当修改 xlang/运行时语义时，针对受影响的语言，从 `java/fory-core` 运行相关的由 Java 驱动的 xlang 测试（开启调试输出）：

- `CPPXlangTest`
- `CSharpXlangTest`
- `RustXlangTest`
- `GoXlangTest`
- `PythonXlangTest`
- `SwiftXlangTest`
