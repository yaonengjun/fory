# 集成测试（Integration Tests）

当修改 `integration_tests/`、xlang 行为、编译器生成的产物或跨语言兼容性时，加载本文件。

## 规则

- 所有命令均在 `integration_tests/` 目录下运行。
- 对于与 Java 相关的集成测试，如果 Java 发生了变更，请先用 `cd ../java && mvn -T16 install -DskipTests` 安装 Java 库。如果不确定，就执行一次。
- 在 macOS 上，GraalVM 通常安装在 `/Library/Java/JavaVirtualMachines/graalvm-xxx`。
- 对于 `integration_tests/idl_tests`：
  - 如果自上次安装以来 Java 有变更，在测试前始终运行 `cd ../java && mvn -T16 install -DskipTests`。如果不确定，就执行一次。
  - 如果 Python 或 Cython 代码有变更，在测试前始终运行 `cd ../python && pip install -v -e .`。必要时重新构建 Cython。
  - 对端（peer）入口必须与既有的对端编排保持一致，并验证语义上的相等，而非仅做反序列化再序列化字节比对。
- 永远不要手工修改 IDL 测试中由 Fory 编译器生成的代码，应从源 IDL 重新生成。
- 对于 GraalVM 相关变更，必须构建 native image 并运行生成的二进制；普通的 Java 编译不足以验证。

## 主要模块

- `graalvm_tests`
- `jdk_compatibility_tests`
- `jpms_tests`
- `idl_tests`
- `cpython_benchmark`

## 命令

```bash
it_dir=$(pwd)

# Run GraalVM tests
cd "$it_dir/graalvm_tests" && mvn -T16 -DskipTests=true -Pnative package && target/main

# Run JDK compatibility tests
cd "$it_dir/jdk_compatibility_tests" && mvn -T16 test

# Run JPMS tests
cd "$it_dir/jpms_tests" && mvn -T16 test

# Run Python benchmarks
cd "$it_dir/cpython_benchmark" && pip install -r requirements.txt && python benchmark.py
```

## 跨语言验证提示（Cross-Language Validation Note）

当变更影响 xlang 行为时，应将这些集成检查与 `.agents/languages/` 下各语言文件中相应的、由 Java 驱动的 xlang 测试结合在一起执行。

当运行时 wire 行为、IDL 对端或生成的 xlang 代码发生变更时，本地包测试与冒烟测试不能替代由 Java 驱动的 xlang 路径。
