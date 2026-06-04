# Dart

在修改 `dart/` 时加载此文件。

## 规则

- Dart 命令在 `dart/` 目录内运行。
- 使用基于 `pub` 的工具链；当涉及 build runner 产物时，在测试前先生成代码。
- Dart 代码必须在无警告的情况下通过分析和编译。将分析器警告和编译器警告视为阻断问题（blocker），包括生成的 Dart 代码中的警告。
- 不要为 Dart VM 和 Flutter/no-mirrors 设计不同的面向用户的生成式注册行为。跨平台注册流程必须保持一致。
- 绝不要求用户调用私有的生成式辅助方法，例如 `_ensure...` 或 `_install...`。
- 如果 `Fory.register(...)` 无法在 Dart 各平台上自给自足，应使用显式的公共封装 API，而不是拆分 VM 与 Flutter 行为。
- 生成式注册基于所有权（ownership-based）：生成的类型通过 `Fory.register(...)` 注册，手动或自定义序列化器使用 `Fory.registerSerializer(...)`，生成的描述符/支持辅助方法保持为内部使用。
- 将根级数字封装类（root numeric wrapper）的默认值与生成的字段元数据分开。根封装类的解析归属于 builtin resolver，而注解和生成的元数据负责选择 fixed、tagged 或 declared-field 编码方式。
- Dart 64 位载体针对每个平台进行了优化。不要将原生扩展类型封装替换为分配开销大的类，也不要将 web/原生热路径通过 `BigInt` 路由，除非用户批准表示形式变更。
- 在 `Buffer`、cursor、序列化器及生成式代码热路径中，优先使用直接的字节/本地整型操作以及条件 import/export 文件，而不是回调、records、holder 对象、封装类往返或运行时平台分支。
- 代码生成必须通过同库 `part` 生成来支持私有字段。如果生成文件命名从 `*.fory.dart` 变更，需要同时更新 builder 配置、源 `part` 指令、分析排除、文档、CI 片段和过时产物。
- 在本仓库中，保持生成的 Dart 输出（`*.fory.dart`）和 Dart `pubspec.lock` 文件不纳入版本控制。
- 对于生成式数字或 xlang 变更，需要在 schema-consistent 和 compatible 序列化器、元数据 type ID、拒绝路径以及每种受影响的编码模式下测试根值与生成的 required/nullable 字段。
- Dart xlang 或运行时所有权变更需要本地 Dart 包测试以及 Java 驱动的 `DartXlangTest`；仅做包级别 smoke 测试是不够的。
- 当声明支持非 VM 的 Dart 时，需要针对当前的运行时或示例代码，证明一条相关的非 VM 编译路径（例如 `dart compile js`）可用。

## 命令

```bash
# 生成代码
dart run build_runner build

# 运行测试
dart test

# 分析并应用修复
dart analyze
dart fix --dry-run
dart fix --apply
```
