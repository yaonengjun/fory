# Swift

修改 `swift/` 或 Swift xlang 行为时加载本文件。

## 规则

- 在 `swift/` 目录内运行 Swift 命令。
- `swift/` 下的改动必须通过 lint 与测试。
- Swift 代码必须无编译器警告地通过编译。将警告视为阻塞项，包括生成的 Swift 代码中的警告。
- Swift lint 使用 `swift/.swiftlint.yml`。
- 调试 Swift 测试时使用 `ENABLE_FORY_DEBUG_OUTPUT=1`。
- 当 Foundation 中已有的公共值类型符合预期的 Swift 接口时，优先使用用户要求的或已存在的该类型；不要仅仅为了避免 import 歧义而新造带 Fory 前缀的包装类型。
- 保留不同的时间语义。时间戳（timestamp）值与仅日期的本地日期（day-only local date）应使用与协议一致的辅助命名，且重构后不要保留陈旧的别名。
- 当时间相关或公共类型的重构涉及生成的 Swift 代码时，应一并扫过消息字段、union 载荷、宏、xlang 测试支架以及集成测试夹具（fixture）。

## 命令

```bash
# 构建 package
swift build

# 运行测试
swift test

# 带调试输出运行测试
ENABLE_FORY_DEBUG_OUTPUT=1 swift test

# Lint 检查
swiftlint lint --config .swiftlint.yml

# 支持时自动修复
swiftlint --fix --config .swiftlint.yml
```

## Java 驱动的 Xlang 测试

```bash
cd swift
swift build -c release --disable-automatic-resolution --product ForyXlangTests
cd ../java
mvn -T16 install -DskipTests
cd fory-core
FORY_SWIFT_JAVA_CI=1 ENABLE_FORY_DEBUG_OUTPUT=1 mvn -T16 test -Dtest=org.apache.fory.xlang.SwiftXlangTest
```
