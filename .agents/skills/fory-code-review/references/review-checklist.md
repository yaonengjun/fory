# 审查检查清单 (Review Checklist)

## 1. 范围与 Diff 准备 (Scope And Diff Setup)

- 明确审查目标：`apache/main...HEAD`、PR 分支、提交范围或文件子集。
- 深入检查之前先运行 `git diff --stat`。
- 如果审查基线是 `apache/main`，先用 `git fetch apache main` 刷新它。

## 2. 协议与跨语言 (Protocol And Xlang)

- patch 是否触及 `docs/specification/**`、`TypeMeta`、`TypeInfo`、type ID、ref 标志、schema 演化或 xlang header/state？
- 作者是否更新了所有受影响的运行时，或显式证明了其他运行时已经对齐？
- 改动是否保持了应有的边界：仅在必要处改 xlang，未明确要求时不动 native？
- 是否本应有跨语言测试但缺失？
- 实现是否遵循当前规范文本，而不是按记忆中的旧行为编写？

## 3. 运行时所有权与 API 形态 (Runtime Ownership And API Shape)

- patch 是否把所有权放到了正确的层（`TypeResolver`、`ReadContext`、`WriteContext`、buffer/stream owner），而不是让 `Fory` facade 越来越臃肿？
- 是否引入了在参考运行时中并不存在、且没有充分证据支持的 wrapper、carrier 对象、pending 状态栈或附加缓存？
- 是否在已明确反对的方向上重新引入了已移除的 API、别名或兼容性 shim？
- 是否新增了应该被内联的一行式转发辅助函数？
- 模式布尔值或模式特定的参数类型是否泄漏到了热共享路径中？

## 4. 性能与基准 (Performance And Benchmarks)

- patch 是否优化的是运行时本身，而不是基准 harness？
- 是否依赖反复使用同一 payload、仅根节点的捷径或 fixture 特定行为？
- 基准对比是否是顺序执行而非并发执行的？
- 如果基准逻辑/报告发生了变化，`docs/benchmarks/**` 下的 markdown 报告与图表是否做了刷新？
- 跨语言、跨序列化器模式的吞吐量与体积对比是否做到了 apples-to-apples（同口径）？

## 5. 测试与验证 (Tests And Verification)

- 测试是否放在了正确的子系统中，而不是顺手放进哪个套件？
- 是否针对变更行为加入了有针对性的回归测试？
- 如果协议或 xlang 行为变了，是否点出了相应的 xlang 测试矩阵？
- 如果性能敏感代码变了，是否有基准或回归证据？
- 报告中给出的命令是否与所触及的语言/模块匹配？

## 6. 文档与公开表述 (Docs And Public Claims)

- README、guides、specs 或基准文档是否随代码改动一起更新？
- 文档是否使用了精确的术语和当前的语义？
- 表格、图注、摘要是否与正文一致？
- patch 依赖的既有文档或已发表文章，是否给出了规范链接和引用？

## 7. 审查输出 (Review Output)

- 先列结论。
- 按严重程度排序。
- 包含文件/行号引用。
- 即使没有发现问题，也要说明残余风险或测试盲点。
