# 性能轮次模板（Performance Round Template）

在 `tasks/perf_optimization_rounds.md` 中为每一次优化轮次使用本模板。

````markdown
## <日期> Round <N> - <简短标题>

- 目标（Goal）：
  - <单一瓶颈目标与 KPI>

- 假设（Hypothesis）：
  - <为什么该变更应能改善实测开销>

- 代码变更（Code change）：
  - <涉及的文件与结构性变更>
  - <对所有权/缓存/分派的影响>

- 验证命令（Verification commands）：
  ```bash
  <build/test/lint commands>
  <targeted benchmark command>
  <repeat targeted benchmark command>
  <optional short full-suite sanity command>
  ```
````

- 改动前（Before）：
  - <KPI 指标与命令上下文>

- 改动后（After）：
  - <KPI 指标与命令上下文>

- 结果（Result）：
  - <变化量及解读：收益/损失/噪声>
  - <正确性与兼容性状态>

- 决策（Decision）：
  - <保留/回退>
  - <与数据和约束相关联的理由>

````

## 基线快照模板（Baseline Snapshot Template）

```markdown
## Baseline <commit-sha>

- 命令（Command）：
  ```bash
  <exact command>
````

- 环境（Environment）：
  - <机器、操作系统、构建模式、时长>
- 指标（Metrics）：
  - <ops/sec 或 ns/op>
- 备注（Notes）：
  - <为何选取此基线作为对比锚点>

````

## 最终总结模板（Final Summary Template）

```markdown
## Final Summary

- 主 KPI（Primary KPI）：
  - before：<value>
  - after：<value>
  - delta：<value>

- 保留的轮次（Retained rounds）：
  - <list>

- 回退的轮次（Reverted rounds）：
  - <list>

- 正确性检查（Correctness checks）：
  - <tests/lint/xlang>

- 剩余风险（Remaining risk）：
  - <未解决的瓶颈或噪声方面的注意事项>
````
