# AI 贡献政策（AI Contribution Policy）

Apache Fory 是一个对性能要求严苛、具有跨语言兼容性要求的基础序列化（serialization）框架。
欢迎将 AI 工具作为辅助使用，但项目对质量、法律安全与可维护性的标准保持不变。

关键词 MUST、MUST NOT、REQUIRED、SHOULD 与 MAY 按 RFC 2119 中的定义解释。

## 1. 核心原则

- AI 工具 MAY 协助贡献工作。
- AI 工具 MUST NOT 替代贡献者对结果负责。
- 提交人是所有提交改动在正确性、安全性、性能与可维护性方面的责任人。
- 许可证 / 来源（provenance）确认：贡献者 MUST 确认所提交材料在法律上兼容且可追溯，并 MUST 遵守 [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html)。
- 由 AI 辅助生成的代码 MUST 在提交前由贡献者逐行仔细评审。
- 对于实质性（substantial）AI 协助，贡献者 MUST 在打开或更新 PR 供维护者评审之前，完成第 5 节中要求的 AI 评审循环。
- 贡献者 MUST 能够在评审中对设计与实现细节做出解释和辩护。

### 为何要求 AI 评审

- AI 生成的代码可能看起来合理，却仍可能存在正确性、协议、性能、可维护性或许可方面的问题。
- 当 AI 实质性地贡献了技术内容时，贡献者的主要责任会从“起草”转向严谨的评审、修正与验证。
- 如果贡献者跳过这部分评审工作，实际负担就转移给了维护者，这对本项目不是可接受的评审模式。
- 设立强制 AI 评审循环，是为了让贡献者在请求维护者投入时间之前，先完成这些评审与修正工作。

## 2. 信息披露（保护隐私）

对于实质性 AI 协助，PR 描述 MUST 包含一段简短的 `AI Usage Disclosure` 部分。
对于轻微或范围有限的 AI 协助，不要求完整披露。
PR 模板将这一节有意保持简短，并链接到第 9 节中的完整清单。

实质性 AI 协助的定义：

- “实质性”指 AI 在实质上影响了技术内容，而不仅仅是写作风格。
- 如果出现以下任一情形，贡献者 MUST 将 AI 协助标记为实质性（`yes`）：
  - AI 生成或重写了非平凡的代码 / 测试逻辑（即使是小改动或单个函数）。
  - AI 生成或 AI 重构的内容总计达到约 20 行或以上新增 / 修改。
  - AI 实质性地影响了 API、协议、类型映射、性能、内存或架构方面的决策。
  - AI 产出了在 PR 论证中被使用的实质性技术文本（超过语法 / 翻译方面的清理）。
- 贡献者 MAY 仅在轻微或范围狭小的协助情况下将“实质性 AI 协助”标记为 `no`，例如拼写 / 语法修正、格式化、对注释措辞的简单编辑，或其他对行为无影响的非技术性编辑。

要求披露的字段：

- 是否使用了实质性 AI 协助（`yes` 或 `no`）
- 协助范围（例如：设计起草、代码起草、重构建议、测试、文档）
- 受影响的文件或子系统（高层）
- AI 评审摘要（已完成自检、AI 评审循环状态及最终结论）
- 最终 AI 评审产物（嵌入的截图或链接，展示在当前 PR diff 或最新代码改动后的当前 HEAD 上，两位全新评审者的最终“干净”评审结果）
- 已完成的人工验证（在本地或 CI 中运行的检查，以及贡献者已审阅结果）
- 来源与许可确认（参见第 6 节）

标准披露模板（推荐）：

```text
AI Usage Disclosure
- substantial_ai_assistance: yes
- scope: <design drafting | code drafting | refactor suggestions | tests | docs | other>
- affected_files_or_subsystems: <high-level paths/modules>
- ai_review: <line-by-line self-review completed; summarize the two-reviewer loop and final no-further-comments result>
- ai_review_artifacts: <embedded screenshots or links showing the final clean review results from both fresh reviewers on the current PR diff or current HEAD after the latest code changes>
- human_verification: <checks run locally or in CI + pass/fail summary + contributor reviewed results>
- performance_verification: <N/A or benchmark/regression evidence summary>
- provenance_license_confirmation: <Apache-2.0-compatible provenance confirmed; no incompatible third-party code introduced>
```

为保护隐私和企业安全：

- 贡献者无需披露模型名称、提供商名称、私有提示词或内部工作流细节。
- 维护者 MAY 仅在法律或技术评审确有必要时请求额外的澄清。

## 3. 人工沟通要求

以下内容 MUST 由人工撰写（可以使用翻译与语法纠正工具）：

- 评审回复
- 设计依据与权衡讨论
- 风险分析与生产影响说明

生成式的填充文本、敷衍的回复，或与贡献者理解程度不符的内容，可能导致 PR 被关闭。

## 4. 实现前的范围对齐

对于非平凡的改动（尤其是架构 / 协议 / 性能敏感的工作），贡献者 SHOULD 在实现之前先通过 issue 或讨论对齐范围。

无论是否使用 AI 协助，该要求都适用于所有贡献者。
对于未事先对齐范围且使用了 AI 协助的非平凡工作，维护者 MAY 在继续评审之前要求先做范围对齐。

## 5. 验证要求

每个 AI 协助的 PR MUST 提供本地或 CI 验证的可核验证据：

对于实质性 AI 协助，每个 PR 在维护者评审之前还 MUST 提供一个已完成的 AI 评审循环的可核验证据：

- 贡献者首先亲自完成逐行自检，并在请求 AI 评审前先修复所有自查发现的问题。
- 然后贡献者在当前 PR diff 或最新代码改动后的当前 HEAD 上，运行两个全新的 AI 评审代理（agent）：
  - 一个评审者 MUST 使用 `.claude/skills/fory-code-review/SKILL.md`
  - 另一个评审者 MUST NOT 使用该 skill
- 贡献者处理两位评审者提出的所有可行动评论，在更新后的 diff 上再次运行两个评审者，并不断循环这一过程，直到两位评审者都报告没有进一步可行动的评论。
- PR 正文 MUST 在 `AI Usage Disclosure` 中包含来自两位评审者的最终干净 AI 评审结果及截图证据。
- 如果贡献者无法提供该证据，则 PR 尚未准备好供维护者评审。

AI 评审证据相关定义：

- “全新的 AI 评审代理”是指在最新代码改动后的当前 diff 上启动的、上下文干净的新评审会话。复用一个旧的评审者线程作为最终评审证据是不够的。
- “最终干净 AI 评审结果”是指在当前 PR diff 或当前 HEAD 上对两位评审者的最后一次重跑，并且没有未解决的可行动评论。
- 截图证据必须就每位评审者展示：评审者身份或工作流标签、所评审的 diff/commit 或 PR 状态，以及“无进一步可行动评论”的干净结果。当截图不便时，MAY 使用具有等效信息的持久化链接代替。

充分的人工验证的定义：

- 贡献者亲自在本地或项目 CI 中运行相关检查，并审阅结果。
- 验证应包含具体证据（确切的命令以及通过 / 失败结果），而不仅是声明。
- 在适用时，验证应覆盖被改变的行为，并包含针对性的测试。
- 对于协议或性能敏感的改动，验证应包含必需的兼容性测试和 / 或基准 / 回归证据。

- 确认贡献者对 AI 协助的代码改动完成了逐行自检
- 在本地或 CI 中运行了构建 / lint / 测试检查
- 针对被改变行为的有针对性测试
- 结果摘要（通过 / 失败以及相关环境上下文）

针对 Fory 关键路径的额外 REQUIRED 检查：

- 协议、类型映射或线上格式（wire-format）相关改动：
  - 更新 `docs/specification/**` 下的相关文档
  - 在适用处添加或更新跨语言兼容性测试
- 性能敏感的改动（序列化 / 反序列化热路径、内存分配行为、代码生成、缓冲区逻辑）：
  - 提供基准或回归证据
  - 为任何可测量的性能或分配影响提供说明

缺乏证据的主张 MAY 被视为不完整。

## 6. 许可、版权与来源

贡献者 MUST 遵循 ASF 法律指南及项目许可政策，包括：

- [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html)
- ASF 第三方许可要求
- Apache-2.0 兼容性义务

贡献者 MUST 确保：

- 不引入不兼容的第三方代码
- 复用的材料具有兼容的许可并附带所需署名
- AI 生成的输出不包含未经授权的受版权保护片段

如果来源不明，贡献者 MUST 在提交前移除或替换相关材料。
当需要时，维护者 MAY 请求来源说明。

## 7. 质量门槛与不可接受情形

维护者 MAY 关闭或退回那些在实质上不符合项目标准的 PR，包括：

- 贡献者无法解释关键实现逻辑
- 对实质性 AI 协助缺失必需的披露
- 在 PR 正文中缺失必需的 AI 评审循环证据、最终干净的评审者输出或截图产物
- 对被改变的行为缺失或不充分的人工验证证据
- 在没有明确必要性的情况下重复实现已有工具
- 在没有正当理由的情况下引入死代码、未使用的辅助方法或占位抽象
- 协议或性能主张缺乏可重复证据
- 范围或归属不明的大型不聚焦改动

这不是禁止使用 AI，而是质量与可维护性的门槛。

## 8. 评审与执行流程

合入前，维护者 MAY 请求：

- 补充测试、基准或规范更新
- 将 PR 拆分为更小的可核验提交
- 澄清技术依据、来源或许可
- 重做不符合标准的部分

维护者 MAY 关闭在收到反馈后仍不合规的 PR。
对于缺失必需最终 AI 评审证据的实质性 AI 协助 PR，维护者 MAY 直接关闭 PR，而无需代替贡献者执行评审。

任何长期的贡献限制 MUST 遵循 Apache 项目治理和社区流程，并 SHOULD 附有清晰的理由文档。

## 9. 贡献者清单（用于 AI 协助的 PR）

这是 PR 模板 AI 部分的规范清单。

- [ ] 本 PR 中使用了实质性 AI 协助：`yes` / `no`
- [ ] 若选 `yes`，我在下方包含了标准化的 `AI Usage Disclosure` 块。
- [ ] 若选 `yes`，我可以在没有 AI 帮助的情况下解释并捍卫所有重要改动。
- [ ] 若选 `yes`，我在提交前逐行评审了 AI 协助的代码改动。
- [ ] 若选 `yes`，我先完成了逐行自检，并在请求 AI 评审前修复了发现的问题。
- [ ] 若选 `yes`，我在当前 PR diff 或最新代码改动后的当前 HEAD 上运行了两个全新的 AI 评审代理：一个使用 `.claude/skills/fory-code-review/SKILL.md`，另一个不使用该 skill。
- [ ] 若选 `yes`，我处理了所有 AI 评审评论，并不断重复评审循环，直到两位 AI 评审者都报告没有进一步可行动的评论。
- [ ] 若选 `yes`，我在本 PR 正文中附上了两位全新评审者在当前 PR diff 或最新代码改动后的当前 HEAD 上的最终干净 AI 评审结果的截图证据。
- [ ] 若选 `yes`，我执行了充分的人工验证，并记录了证据（在本地或 CI 中运行的检查、通过 / 失败摘要，以及我已审阅结果的确认）。
- [ ] 若选 `yes`，我在必要处添加 / 更新了测试与规范。
- [ ] 若选 `yes`，我在适用时以证据验证了协议 / 性能影响。
- [ ] 若选 `yes`，我核实了许可与来源合规性。

AI Usage Disclosure（仅当“实质性 AI 协助 = `yes`”时填写）：

```text
AI Usage Disclosure
- substantial_ai_assistance: yes
- scope: <design drafting | code drafting | refactor suggestions | tests | docs | other>
- affected_files_or_subsystems: <high-level paths/modules>
- ai_review: <line-by-line self-review completed; summarize the two-reviewer loop and final no-further-comments result>
- ai_review_artifacts: <embedded screenshots or links showing the final clean review results from both fresh reviewers on the current PR diff or current HEAD after the latest code changes>
- human_verification: <checks run locally or in CI + pass/fail summary + contributor reviewed results>
- performance_verification: <N/A or benchmark/regression evidence summary>
- provenance_license_confirmation: <Apache-2.0-compatible provenance confirmed; no incompatible third-party code introduced>
```

## 10. 治理说明

本政策是对现有 ASF 与 Apache Fory 的治理、贡献及法律政策的补充，而非替代。
若发生冲突，以 ASF 法律与项目治理规则为准。
