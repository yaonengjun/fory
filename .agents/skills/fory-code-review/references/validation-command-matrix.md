# 验证命令矩阵 (Validation Command Matrix)

使用能够证明所变更行为的最小命令集。如果协议或 xlang 行为发生变化，要点出应该运行的跨语言测试，即便作者尚未运行。

各运行时的规范规则现位于 `../../../languages/*.md` 与 `../../../testing/integration-tests.md`。本文件作为面向审查的快捷矩阵。

## 全仓库通用锚点 (Repo-Wide Anchors)

- 格式/lint 全量扫描：`bash ci/format.sh --all`
- 在与 main 分支比较前刷新远端 main：`git fetch apache main`

## Java

- 在 `java/` 下进行构建/测试
- 常用检查：
  - `mvn -T16 spotless:check`
  - `mvn -T16 checkstyle:check`
  - `mvn -T16 test`
  - 定向：`mvn -T16 test -Dtest=<Class>#<method>`

## C\#

- 在 `csharp/` 下进行构建/测试
- 常用检查：
  - `dotnet format Fory.sln --verify-no-changes`
  - `dotnet build Fory.sln -c Release --no-restore`
  - `dotnet test Fory.sln -c Release`

## C++

- 在仓库根目录或 `cpp/` 下进行构建/测试
- 架构注意事项：仅在 `x86_64` 或 `amd64` 上添加 `--config=x86_64`，arm64 上不要加。
- 常用检查：
  - `bazel build //cpp/...`
  - `bazel test $(bazel query //cpp/...)`

## Python

- 在 `python/` 下工作
- 常用检查：
  - `ruff format .`
  - `ruff check .`
  - `ENABLE_FORY_CYTHON_SERIALIZATION=0 pytest -v -s .`
  - `ENABLE_FORY_CYTHON_SERIALIZATION=1 pytest -v -s .`

## Rust

- 在 `rust/` 下工作
- 常用检查：
  - `cargo fmt --check`
  - `cargo clippy --all-targets --all-features -- -D warnings`
  - `cargo test --features tests`

## Swift

- 在 `swift/` 下工作
- 常用检查：
  - `swiftlint lint --config .swiftlint.yml`
  - `swift build`
  - `swift test`

## Go

- 在 `go/fory/` 下工作
- 常用检查：
  - `go fmt ./...`
  - `go test -v ./...`

## Xlang 矩阵触发条件 (Xlang Matrix Triggers)

当 patch 触及 xlang 行为、类型映射、协议字节、兼容模式（compatible mode）、`TypeMeta` 或跨语言容器语义时，需要运行相关的、由 Java 驱动的 xlang 测试：

- `org.apache.fory.xlang.CPPXlangTest`
- `org.apache.fory.xlang.CSharpXlangTest`
- `org.apache.fory.xlang.RustXlangTest`
- `org.apache.fory.xlang.GoXlangTest`
- `org.apache.fory.xlang.PythonXlangTest`

如果所触及语言是 Swift 且 xlang 行为发生变化，还需包含 `org.apache.fory.xlang.SwiftXlangTest`。
