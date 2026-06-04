# C++

在修改 `cpp/`、Cython 构建相关代码或 C++ xlang 行为时加载此文件。

## 规则

- 所有命令必须在 `cpp/` 目录内执行。
- 在 `cpp/` 中使用 C++17；不要引入更新的语言特性。
- Bazel 通过 `MODULE.bazel` 使用 bzlmod；首选 Bazel 8+。
- C++ 代码必须在无编译器警告的情况下通过编译。在 Bazel、生成代码以及原生构建相关代码中，将警告视为阻断问题（blocker）。
- 对于 Bazel C++ 测试，仅在 `x86_64` 或 `amd64` 上添加 `--config=x86_64`。不要在 `arm64` 或 `aarch64` 上使用。
- 对更新过的 C++ 文件运行 `clang-format`。
- 调用返回 `Result` 的方法时，使用 `FORY_TRY`，除非你处于无法干净使用它的控制流逻辑中。
- 使用 `FORY_PREDICT_FALSE` 包裹错误检查以进行分支预测。
- 在轻微错误上继续执行；只在严重错误（例如缓冲区溢出）时提前返回。
- 在类定义中将私有方法放在最后，紧接在私有字段之前。
- 不要为基于别名（alias-based）或低层公共类型形状重新设计以添加便利方法，除非用户明确要求该 API 变更。
- 在跨语言特性移植时，匹配协议行为，但使用符合 C++ 习惯的所有权与分层方式，而不是字面照搬 Java 结构。

## 关键路径

- `cpp/fory/row`
- `cpp/fory/meta`
- `cpp/fory/encoder`
- `cpp/fory/util`

## 命令

```bash
# 构建 C++ 库
bazel build //cpp/...

# 构建 Cython 扩展（将 X.Y 替换为 Python 版本）
bazel build //:cp_fory_so --@rules_python//python/config_settings:python_version=X.Y

# 运行所有 C++ 测试
bazel test $(bazel query //cpp/...)

# 运行序列化测试
bazel test $(bazel query //cpp/fory/serialization/...)

# 运行特定测试
bazel test //cpp/fory/util:buffer_test

# 格式化文件
clang-format -i <file>
```

## Java 驱动的 Xlang 测试

```bash
cd java
mvn -T16 install -DskipTests
cd fory-core
FORY_CPP_JAVA_CI=1 ENABLE_FORY_DEBUG_OUTPUT=1 mvn -T16 test -Dtest=org.apache.fory.xlang.CPPXlangTest
```

## 调试与性能分析

- 参见 `docs/cpp_debug.md` 获取 C++ 调试指南。
- 使用 `bazel run :refresh_compile_commands` 生成 `compile_commands.json`。
- 基于 DTrace 的栈采样在 `CONTRIBUTING.md` 中有文档说明。
