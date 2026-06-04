# 智能体参考索引

请先加载 `AGENTS.md`。默认情况下不要加载 `.agents/` 下的所有文件，只读取与当前任务相关的文件。

## 共享参考

- `repo-reference.md`：仓库布局、协议概览、编译器说明以及运行时映射。
- `docs-and-formatting.md`：文档、规范、Markdown 格式化、发布说明以及生成产物规则。
- `ci-and-pr.md`：GitHub Actions 故障排查、PR 期望以及提交信息格式。
- `testing/integration-tests.md`：`integration_tests/` 的前置条件、再生规则与命令。

## 运行时参考

- `languages/java.md`：Java 运行时规则、模块映射、Maven 命令以及 Java 专属调试。
- `languages/csharp.md`：C# 规则、`dotnet` 命令以及由 Java 驱动的 C# 跨语言（xlang）校验。
- `languages/cpp.md`：C++ 规则、Bazel 与架构约束、核心布局以及调试 / profile 指引。
- `languages/python.md`：Python/Cython 模式、Bazel 构建变体、测试以及调试流程。
- `languages/go.md`：Go 规则、`go test` 流程以及 panic/debug 指引。
- `languages/rust.md`：Rust 规则、cargo 流程以及 debug/backtrace 指引。
- `languages/swift.md`：Swift 规则、lint/test 流程以及由 Java 驱动的跨语言（xlang）校验。
- `languages/javascript.md`：JavaScript/TypeScript 命令以及包管理器期望。
- `languages/dart.md`：Dart 代码生成、测试与分析命令。
- `languages/kotlin.md`：Kotlin 构建/测试命令以及对已安装 Java 产物的依赖。
- `languages/scala.md`：Scala 构建/测试/格式化命令以及对已安装 Java 产物的依赖。

## 常见加载组合

- Java 或 JVM 运行时工作：
  - `AGENTS.md`
  - `languages/java.md`
  - `repo-reference.md`
- 跨语言协议或 xlang 工作：
  - `AGENTS.md`
  - `docs-and-formatting.md`
  - `testing/integration-tests.md`
  - `languages/` 下每一个被改动的运行时文件
- 性能工作：
  - `AGENTS.md`
  - `languages/` 下相关的运行时文件
  - `docs-and-formatting.md`
  - 如果使用了性能相关 skill，则加上对应 skill 的参考
- PR 评审或 CI 故障排查：
  - `AGENTS.md`
  - `ci-and-pr.md`
  - `languages/` 下相关的运行时文件

## 权威性

- 将本目录下的文件视为针对智能体的权威指引。
- `.agents/skills/` 下已有的 skill 参考矩阵是面向具体任务的快速参考；当它们与运行时规则有重叠时，优先以 `languages/` 或 `testing/` 下的对应文件为准。
