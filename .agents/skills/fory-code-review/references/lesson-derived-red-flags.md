# 经验教训提炼出的红旗信号 (Lesson-Derived Red Flags)

## 协议漂移 (Protocol Drift)

- 只改了一个运行时，但其他运行时存在相同的 xlang 行为。
- 辅助函数名做了统一，但函数签名仍硬编码了模式特定的类型。
- 在协议本应共享的地方，patch 显式加入了 `if (xlang)` 分支。
- 描述兼容模式（compatible mode）或类型映射语义时，是凭记忆而不是依据当前规范文本。

## 基准方法论问题 (Benchmark Methodology Problems)

- 仅用于基准的 config 标志或捷径绕过了真实的运行时工作。
- 在被计时的循环内部进行序列化器特定的模型转换，但未被点出。
- 前后对比结果是在同一台主机上并行运行得到的。
- 基准逻辑变更后，没有重新生成报告或图表。
- 结论是基于 smoke 配置或噪声很大的单次运行得出的。

## API 与架构漂移 (API And Architecture Drift)

- 已经移除的 API 又以别名或 shim 形式回来了。
- 薄 wrapper 与透传辅助函数在累积，而不是被删除。
- 公共 API 因为修复一个内部 bug 而扩大。
- 出现仅在某语言本地的 wrapper 类型、pending 状态栈或附加缓存，与参考运行时中找不到对应概念。
- Wrapper 层持有了本应归属于 resolver/context/buffer 类型的所有权。

## 流式与缓冲风险 (Streaming And Buffer Risks)

- 两个对象看起来同时拥有同一个 reader/writer 索引。
- Stream 的 bind 或 rebind 路径没有解除陈旧的反向引用。
- Flush 行为依赖隐式副作用，而不是某个明确的所有者。
- 审查评论假设来自 socket reader 的 `(0, nil)` 必然是即时致命错误。

## 测试与验证缺口 (Tests And Verification Gaps)

- 测试被放在了与所审行为不匹配的 package 或语言测试套件中。
- 协议或 xlang 变更缺少必需的跨语言测试覆盖。
- 性能敏感的变更没有基准或回归证据。
- 声称完成了清理，但没有全树搜索或具体命令输出作为支撑。

## 文档与表述精确度 (Docs And Claim Precision)

- 把语言数量或支持范围表述成一个固定的封闭集合。
- 笼统的竞争性陈述没有拆分到具体的技术维度上。
- 标题或摘要夸大了正文实际证明的内容。
- 面向 package 的文档指向了错误的规范来源。
