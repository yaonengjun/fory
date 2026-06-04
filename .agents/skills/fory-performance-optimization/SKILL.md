---
name: fory-performance-optimization
description: 跨 Apache Fory 各语言实现（Java、C++、Python/Cython、Go、Rust、Swift、C#、JavaScript/TypeScript、Dart、Kotlin、Scala）执行基于性能剖析（profile）驱动的瓶颈优化。当需要提升序列化/反序列化吞吐量或降低延迟、相对参考提交（reference commit）恢复回归、诊断火焰图（flamegraph）、修复与性能相关的 CI 失败，或在不引入协议与 API 回归的前提下将已验证的优化跨语言移植时使用。
---

# Fory 性能优化

## 任务目标（Mission）

在不引入协议漂移、正确性回归、基准测试形态作弊（benchmark-shape tricks）或意外的 API 回滚的前提下，为 Apache Fory 交付可度量的性能提升。

## 操作原则（Operating Principles）

- 从数据出发，而非依赖直觉。
- 修改热点代码前先做性能剖析。
- 每次只针对一个瓶颈进行更改。
- 在相同的机器状态下顺序运行基准测试（同一时刻只运行一个基准测试进程）。
- 仅保留可度量的收益，或用户明确请求的架构清理。
- 回退（revert）未带来收益的推测性更改。
- 当行为与所有权模型存在差异时，向参考运行时（通常先是 C++，然后是 Rust/Java）对齐。

## 强制硬性约束（Enforce Hard Constraints）

- 除非明确请求，否则保留 wire protocol（传输协议）。
- 保留跨语言（cross-language）语义与 xlang 兼容性。
- 永远不要在同一台主机上同时运行两个基准测试；任何时刻只运行一条基准测试命令。
- 不要通过修改基准测试 payload 定义、字段编码或基准测试方法学来获取优化。
- 不要添加依赖于基准测试形态的 payload 身份（payload-identity）或重复输入缓存。
- 当用户禁止时，不要恢复已移除的 API 或遗留包装器。
- 在优化轮次中不要保留遗留/死代码或过时文档；触及时应一并清理。
- 保持 API 表面最小化：除非协议/正确性要求或明确请求，否则不要添加新 API。
- 永远不要为性能捷径添加公开的 hacky API；将优化辅助物保持为内部/私有，且概念上整洁。
- 不要通过不安全的编译器标志或仅在基准测试中走的代码路径来掩盖回归。
- 保持优化面（optimization surface）在嵌套场景下安全；避免根级（root-only）捷径，除非其在架构上合法且被明确请求。

## 执行工作流（Execute Workflow）

1. 阅读上下文与约束。

- 阅读 `tasks/perf_optimization_rounds.md` 与 `tasks/lessons.md`。
- 对任何可能影响 wire 行为的路径，阅读 `docs/specification/` 中的相关规范。
- 记录用户明确给出的约束（禁用 API、命名规范、架构要求、协议规则）。

2. 定义目标与基线。

- 确定一个主要 KPI（例如 `Struct Serialize ns/op` 或 ops/sec）。
- 对当前 `HEAD` 进行基准测试。
- 如果提供了参考提交，则对其进行一次基准测试并将结果持久化到文件中（例如 `tasks/perf_baselines/<id>.md`），以避免重复运行。

3. 剖析热点。

- 针对完全相同的基准测试命令采集火焰图或采样栈。
- 按桶（bucket）量化主要开销（运行时簿记、分派、分配/拷贝、map/cache 操作、缓冲区增长、元数据解析/校验）。
- 在提出更改前，将每个桶绑定到具体的文件/行级所有权位置。

4. 形成单轮假设。

- 陈述一个瓶颈和一个预期效果。
- 优先选择结构性修复而非微调。
- 若另一运行时已解决相同瓶颈，先移植其设计形态（design shape）。

5. 实施最小化变更。

- 仅触及能够验证该假设的最小代码面。
- 明确不变量：协议字节、所有权、缓存生命周期、引用语义、可空性、 schema-compatible 行为。

6. 验证正确性。

- 针对受影响的实现运行语言本地的 build/test/lint。
- 当运行时/类型/协议行为可能影响 xlang 时，运行跨语言检查。
- 在适用场景下确认序列化大小和兼容性预期。

7. 基准测试并比较。

- 至少顺序运行目标基准测试两次。
- 当信号有噪声时使用更长的运行时长。
- 运行一次较短的全套（full-suite）健全性基准测试，以发现连带回归。

8. 决定保留或回退。

- 仅当收益可重复，或清理被明确请求并接受了可度量的折衷时，才保留。
- 当性能回归，或收益在噪声范围内但复杂度增加时，回退。
- 若一项必要的清理导致回归，应在新架构内重新设计，而不是恢复被禁止的模式。

9. 记录每一轮。

- 在开始下一轮之前，向 `tasks/perf_optimization_rounds.md` 追加一条轮次记录。
- 包含假设、代码更改、精确命令、改动前/后数据、保留/回退决策。
- 立即提交保留下来的非平凡轮次。

10. 出现不稳定时重新规划。

- 当基准测试运行结果冲突、怀疑机器存在资源争用，或剖析结果与假设不匹配时，停下并重新规划。
- 在 reset/rebase/checkout 等事件之后，先重新对齐当前 `HEAD`，再做进一步更改。

## 应用决策规则（Apply Decision Rules）

- 将 <1-2% 的波动视为噪声，除非在受控运行中重复出现。
- 对增加复杂度的优化要求明确证据。
- 在重构后尽快删除死亡 API 与死亡状态。
- 仅当性能仍在合理区间时才保留命名/API 清理。
- 永远不要并行运行改动前/后的对比测试。

## 使用参考资料（Use References）

- 使用 [`references/workflow-checklist.md`](references/workflow-checklist.md) 获取执行检查清单与停机条件（stop conditions）。
- 使用 [`references/language-command-matrix.md`](references/language-command-matrix.md) 获取按语言划分的快速验证矩阵，使用 `../../languages/*.md` 下的规范性运行时文档获取完整的语言特定规则。
- 使用 [`references/bottleneck-playbook.md`](references/bottleneck-playbook.md) 获取从热点到修复（hotspot-to-fix）的映射。
- 使用 [`references/round-template.md`](references/round-template.md) 以一致的格式记录每个优化轮次。

## 产出输出（Produce Output）

在完成一次优化任务时，报告以下内容：

- 基线命令与数据。
- 最终命令与数据。
- 主 KPI 上的净变化（net delta）。
- 正确性与兼容性的验证运行情况。
- 保留的轮次与回退的轮次，及其理由。
