# 仓库参考

当你在深入某个子系统之前需要了解仓库布局、协议背景、编译器指引或快速的运行时映射时，加载本文件。

## 关键目录

- `docs/`：规范、指南、编译器文档以及基准测试报告
- `benchmarks/`：基准测试 harness 以及基准测试专用资源
- `examples/`：使用示例与样例代码
- `compiler/`：Fory 编译器、parser、IR 以及代码生成器
- `java/`、`csharp/`、`python/`、`cpp/`、`go/`、`rust/`、`swift/`、`javascript/`、`dart/`、`kotlin/`、`scala/`：各语言实现
- `integration_tests/`：跨语言集成测试
- `.github/workflows/` 与 `ci/`：CI 配置与辅助脚本
- `licenses/`：第三方 license 报告与元数据

## 重要文件

- `AGENTS.md`：仓库范围内 AI 指南的入口
- `CLAUDE.md`：兼容性占位文件，指向 `AGENTS.md`
- `README.md`：项目概览与快速上手
- `CONTRIBUTING.md`：贡献者工作流与环境说明
- `docs/DEVELOPMENT.md`：开发环境搭建与构建说明
- `docs/cpp_debug.md`：C++ 调试指引
- `licenserc.toml`：license 头部配置

## 协议概览

Apache Fory 是一个支持多种 wire format（线上格式）的多语言序列化框架。在改动任何协议行为之前，请先阅读相关规范。

- 跨语言（Xlang）序列化格式：`docs/specification/xlang_serialization_spec.md`
- 行格式（Row format）：`docs/specification/row_format_spec.md`
- Java 序列化格式：`docs/specification/java_serialization_spec.md`
- 类型映射：`docs/specification/xlang_type_mapping.md`

## 编译器与 IDL 说明

- 主要参考资料：
  - `docs/compiler/index.md`
  - `docs/compiler/compiler-guide.md`
  - `docs/compiler/schema-idl.md`
  - `docs/compiler/type-system.md`
  - `docs/compiler/generated-code.md`
  - `docs/compiler/protobuf-idl.md`
  - `docs/compiler/flatbuffers-idl.md`
- 编译器位置：`compiler/`
- 安装与 CLI：
  - `cd compiler && pip install -e .`
  - `foryc --help`
  - `foryc schema.fdl --lang <langs> --output <dir>`
- 永远不要手工编辑生成的代码。请更新源 schema 或 IDL 后重新生成。
- 协议变更必须更新 `docs/specification/**` 以及相关的跨语言测试。

## 运行时映射

### Java

- `java/fory-core`：核心对象图序列化运行时
- `java/fory-format`：行格式（row format）的编码与解码
- `java/fory-extensions`：可选扩展，例如 protobuf 序列化器与 zstd 元数据压缩
- `java/fory-simd`：SIMD 加速路径
- `java/fory-test-core`：共享的 Java 测试工具
- `java/testsuite`：由 issue 驱动的复杂回归测试
- `java/benchmark`：JMH 基准测试

### Bazel

- `MODULE.bazel`：bzlmod 依赖管理
- `bazel/cython_library.bzl`：用于 Cython 扩展构建的 `pyx_library` 支持

### C++

- `cpp/fory/row`：行格式数据结构
- `cpp/fory/meta`：编译期反射工具
- `cpp/fory/encoder`：行格式编码器与解码器
- `cpp/fory/util`：核心工具，例如 buffer 与 status 类型

### Python

- `python/pyfory/serialization.pyx`：Cython 实现的 xlang 序列化核心
- `python/pyfory/_fory.py`：纯 Python 的 xlang 序列化入口
- `python/pyfory/registry.py`：类型注册表与序列化器派发
- `python/pyfory/resolver.py`：纯 Python 的引用解析器
- `python/pyfory/format`：行格式支持
- `python/pyfory/buffer.pyx`：共享的 buffer 与字符串辅助函数

### Go

- `go/fory/fory.go`：入口
- `go/fory/resolver.go`：共享与循环引用追踪
- `go/fory/type.go`：类型解析与派发
- `go/fory/codegen`：代码生成支持

### Rust

- `rust/fory/src/lib.rs`：公共入口
- `rust/fory-core/src/fory.rs`：核心运行时入口
- `rust/fory-core/src/resolver/`：resolver 与上下文状态
- `rust/fory-core/src/serializer/`：各序列化器
- `rust/fory-derive/src/`：用于代码生成的 derive 宏

## 共享调试启发

- 对于协议问题，先看相关规范，再改代码。
- 对于性能问题，先做 profile，并核实内存分配行为与所有权边界。
- 对于构建问题，在怀疑工具有 bug 之前，优先做干净重建并显式核对依赖版本。
- 对于 Bazel 特有的构建问题，需要彻底清理时使用 `bazel clean --expunge`。
