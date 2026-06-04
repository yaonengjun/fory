# Java

在修改 `java/` 下任何内容，或当 Java 驱动跨语言校验流程时加载此文件。

## 规则

- 所有 Maven 命令均在 `java/` 目录内运行。
- `java/` 下的修改必须通过代码风格检查和测试。
- Fory Java 需要 JDK `17+`。
- 使用 JDK `21+` 运行 Java `spotless`。如果当前运行时低于 21，请在执行 `mvn spotless:check` 或 `mvn spotless:apply` 之前将 `JAVA_HOME` 导出为 JDK 21 安装路径。
- `fory-core` 目标字节码为 Java 8，`fory-format` 目标字节码为 Java 11。这些模块中不要使用更新的 API。
- 不要使用通配符（wildcard）导入。
- 导入 config 与 annotation 类型，而不是完全限定 enum 常量或 annotation
  值；仅在真正存在命名冲突时使用限定名。
- 如果你使用 `java -cp` 运行临时测试，请先执行 `mvn -T16 install -DskipTests`，确保本地 Fory jar 是最新的。
- `WriteContext`、`ReadContext` 和 `CopyContext` 必须保持显式传递。不要重新引入 `ThreadLocal` 或环境式运行时上下文（ambient runtime-context）模式。
- 生成的序列化器不得保留运行时上下文字段。`Fory` 应保持为根操作的外观（facade），而不是累积序列化器或便利方法的状态。
- 当序列化器类与构造器形态在调用点已知时，优先使用直接构造器 lambda 或直接实例化，而不是反射式的 `Serializers.newSerializer(...)`。
- 对于 GraalVM，在构建原生镜像时使用 `fory codegen` 生成序列化器。除了 JDK `proxy` 之外，不要添加反射配置。
- 在 Java 原生模式（`xlang=false`）中，只有 `Types.BOOL` 到 `Types.STRING` 与 xlang 模式共享 type ID。其它原生模式的 type ID 不同。
- 为每个逻辑 Java 类型族选择一个序列化器所有权位置。仅在 wire format 或构造器契约确实不同时，才添加 native/xlang 序列化器变体。
- 不要在普通 JVM 进程中添加以用户类、生成类、序列化器类、classloader 或类绑定的 method handle 为键的全局缓存。优先使用按 runtime 的状态、不可变的共享元数据，或仅在构建期使用的模板数据。
- 具体的序列化器仅在审计保留字段之后才可以选择共享。保留 `TypeResolver`、`RefResolver`、可变 scratch buffer、运行时状态或对 classloader 敏感状态的序列化器视为不可共享，除非这些状态已被外部化。
- Resolver 与序列化器的热路径应保持快路径/null 慢路径的形状明显。对于多步操作，将重复的 buffer 或缓存状态访问提升到局部变量中，并将 rebuild/restore 逻辑放在冷路径。
- 在 Java codec 热路径中，避免对攻击者可控的原始类型
  校验使用 `Preconditions.checkArgument`。使用直接的原始类型分支，并在冷错误路径上抛出异常，以保持内联（inlining）并
  避免 varargs/辅助方法的开销。
- 不要引入可能导致行为或性能
  回归的代码生成或生成式序列化器变更。当编辑 `java/fory-core/src/main/java/org/apache/fory/builder/**` 或被生成式序列化器使用的 API
  时，请额外自审：检查生成产物的影响，保留
  unsafe/codegen 优化（除非有意更改），并根据回归风险运行相应的
  验证。
- Android 与 JVM 序列化器必须使用统一的 wire protocol：双方必须都能
  反序列化对方写入的数据。如果实现路径出现分歧，写入方必须发出
  足够的元数据，使任一读取方能够识别并正确解析该路径；同时添加
  Android-read-JVM 与 JVM-read-Android 的回归覆盖。
- 在 `MemoryBuffer` 中，Android 分支是有意的方法边界出口。每个
  `if (AndroidSupport.IS_ANDROID)` 分支必须恰好包含一个 `MemoryOps` 调用，且不包含本地
  Android 堆逻辑。将堆索引运算、直接字段更新、typed array 循环以及
  reader/writer 索引变更保留在 `MemoryOps` 中；不要添加 Android 命名的辅助方法、堆封装
  辅助方法或 Android 特定的 `MemoryBuffer` 子类。
- 在 `MemoryBuffer` 和 `MemoryOps` 热路径中，当能保持控制流直接时，复制小段直线式的 copy/read/write 逻辑。
  不要为了减少局部代码重复而向热路径添加私有辅助方法的间接调用；将辅助方法保留给
  慢、冷或错误路径。
- 在 `MemoryBuffer` 的小型 varint 读写热路径中，一旦 Android 通过单一的
  `MemoryOps` 调用退出，就将 JVM 批量加载/存储保留在本地，使用原始的 Unsafe 操作，而不是经由
  带分支的 `_unsafeGet*` 或 `_unsafePut*` 辅助方法。在编辑这些方法时，添加或保留解释此内联
  不变式的源代码注释。
- 在原始类型数组的字节序交换读取器中，不要循环调用 `MemoryBuffer._unsafeGet*` 辅助方法。
  通过 typed payload API 复制载荷，然后在本地交换目标值，使路径
  保持 stream-safe，并避免 Android 分发辅助方法的漂移（drift）。
- 将 GraalVM feature 代码保持为薄的元数据/注册层。构建期应发布
  运行时重建所需的元数据，而不是在镜像堆中保留具体的生成或用户序列化器实例。
- 如果变更触及 GraalVM 启动引导、序列化器保留、native-image 元数据或 `ObjectStreamSerializer` 的 GraalVM 行为，必须验证 native-image 构建并运行所产出的二进制文件；仅做普通的 Java 编译是不够的。
- 将最新 JDK 或虚拟线程相关测试放入对应的 latest-JDK 测试模块中，并匹配相应的编译器/profile 下限，将运行时版本探测集中到现有的兼容性工具中。

## 关键模块

- `fory-core`：核心对象图序列化运行时
- `fory-format`：行格式（row-format）编码与解码
- `fory-extensions`：protobuf 序列化器及其它扩展
- `fory-simd`：SIMD 加速的序列化器与工具
- `fory-test-core`：共享的 Java 测试工具
- `testsuite`：由 issue 驱动以及复杂回归覆盖的测试
- `benchmark`：JMH 基准测试套件

## 命令

```bash
# 清理构建
mvn -T16 clean

# 构建
mvn -T16 package

# 安装
mvn -T16 install -DskipTests

# 格式化检查
mvn -T16 spotless:check

# 应用格式化
mvn -T16 spotless:apply

# 当前运行时较旧时使用 JDK 21 运行 Spotless
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
mvn -T16 spotless:check

# 风格检查
mvn -T16 checkstyle:check

# 运行测试
mvn -T16 test

# 运行特定测试
mvn -T16 test -Dtest=org.apache.fory.TestClass#testMethod
```

## 调试与 IDE 备注

- 设置 `FORY_CODE_DIR` 以 dump 生成的代码。
- 当你需要稳定的生成类名时，设置 `ENABLE_FORY_GENERATED_CLASS_UNIQUE_ID=false`。
- 调试 Java 测试或运行时行为时，除非需要更窄的级别，否则设置 `FORY_LOG_LEVEL=INFO`。
- 在 IntelliJ IDEA 中，使用 JDK 11+ 的 project SDK，并在 `--release` 阻碍 `sun.misc.Unsafe` 访问时将其禁用。
