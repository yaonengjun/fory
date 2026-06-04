# C\#

在修改 `csharp/` 或 C# xlang 行为时加载此文件。

## 规则

- 所有 `dotnet` 命令均在 `csharp/` 目录内运行。
- `csharp/` 下的修改必须通过格式化检查和测试。
- C# 代码必须在无编译器或分析器警告的情况下通过构建。在项目、测试以及生成代码中，将警告视为阻断问题（blocker）。
- Fory C# 需要 .NET SDK `8.0+` 和 C# `12+`。
- 使用 `dotnet format` 保持 C# 代码风格一致。
- 当根据 Java 参考扩展 C# 测试时，优先考虑 xlang 规范行为和 C# 公共契约，再添加复杂的 Java 特定对齐用例。

## 命令

```bash
# 还原
dotnet restore Fory.sln

# 构建
dotnet build Fory.sln -c Release --no-restore

# 运行测试
dotnet test Fory.sln -c Release

# 运行特定测试
dotnet test tests/Fory.Tests/Fory.Tests.csproj -c Release --filter "FullyQualifiedName~ForyRuntimeTests.DynamicObjectReadDepthExceededThrows"

# 格式化
dotnet format Fory.sln

# 格式化检查
dotnet format Fory.sln --verify-no-changes
```

## Java 驱动的 Xlang 测试

```bash
cd java
mvn -T16 install -DskipTests
cd fory-core
FORY_CSHARP_JAVA_CI=1 ENABLE_FORY_DEBUG_OUTPUT=1 mvn -T16 test -Dtest=org.apache.fory.xlang.CSharpXlangTest
```
