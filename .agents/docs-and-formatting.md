# 文档与格式化

在改动文档、公共 API、协议规范、基准测试或编译器生成产物时加载本文件。

## 源文档

- `README.md`
- `CONTRIBUTING.md`
- `docs/DEVELOPMENT.md`
- `docs/guide/` 下的语言指南
- `docs/specification/**`
- `docs/compiler/**`

## 规则

- 不要对 `tasks/` 下的 Markdown 进行格式化，包括任务设计、计划、进度、状态、历史
  以及经验教训文件。这些文件属于智能体工作状态，而非仓库文档。
- 当重要的公共 API 发生变化时，更新 `docs/` 下的相关文档。
- 当协议行为发生变化时，更新 `docs/specification/**`。
- 让示例保持可运行，并与当前的 API 与协议行为保持一致。
- 文档中不要使用 emoji，包括标题、特性列表、状态
  表格、提示框（callouts）以及 README。请使用普通文字，例如 "Supported"（支持）或
  "Unsupported"（不支持）。
- 在添加新特性或对工作流做实质性变更时，提供或更新可运行的示例。
- 当变更属于 breaking change 或对工作流有实质影响时，添加迁移指引。
- `docs/DEVELOPMENT.md` 以及 `docs/guide/` 和 `docs/benchmarks/` 下的更新会同步到 `apache/fory-site`；其他网站内容应在那个仓库中改动，而不是本仓库。
- 当基准测试逻辑、脚本、配置或参与对比的序列化器发生变化时，重新跑相关基准测试，并刷新 `docs/benchmarks/**` 下的报告与图表。
- 永远不要手工编辑编译器或 IDL 输出中的生成代码；请从源 schema 或 IDL 重新生成。
- 不要把仓库内已签入的基准测试报告当作当前数值的权威来源。请运行当前活跃的 harness，或做一次与源对齐的尺寸校验，并在比较运行时之前先匹配 schema、配置与模式。
- 仓库文档中应使用可移植的仓库相对路径或网页链接，而不是本地文件系统路径。如果包的 README 由外部包管理器渲染，那么用户面向的语境就是已发布的文档页面，应该链接到正式发布的文档页。
- 已发布的 `docs/guide/**` 页面应优先讲清最终用户的安装与使用流程，除非该文件本身明确是贡献者或开发指南。
- 文档示例应使用普通的显式 import，避免未使用的 import，并在符合习惯的位置让常见的 Fory 类型保持非全限定名。
- `docs/benchmarks/**` 下生成的 Markdown 应在生成时即满足 markdownlint 的空行规则：不重复的空行，且最终内容之后没有多余空行。
- 默认推荐保持精简。把不常用的优化或传输方式放到带有清晰标注的可选小节里。
- 在每次 git commit 之前，请运行掌管所有改动 tracked 文件的格式化工具。如果某个格式化工具改写了文件，先审阅并把格式化输出加入暂存再提交。不要只依赖 `git diff --check`；CI 的 `Code Style Check` 也会运行各语言的格式化工具，并在它们会改动代码时（比如 Google Java Format 折行了一段被改过的 Java builder 链）让构建失败。

## 格式化命令

- Markdown：`prettier --write <file>`
- Python 代码，包括 `compiler/`、`benchmarks/`、`integration_tests/` 和 `python/`：
  `python -m ruff format <changed-python-files>` 与
  `python -m ruff check --fix <changed-python-files>`
- `javascript/` 下的 JavaScript/TypeScript：使用该 package 中由 ESLint 掌管的格式化路径
  （修风格用 `npm run lint -- --fix`，仅检查用 `npm run lint -- --quiet`）。除非该 package 有显式的 Prettier 配置或
  脚本，否则不要在 JavaScript 或 TypeScript 文件上运行 Prettier；否则会带来无关的格式化噪音。
- 仓库范围的格式化与 lint 巡检：`bash ci/format.sh --all`

当代码改动涉及 `compiler/` 或 `benchmarks/` 时，使用 CI 所用的同一语言格式化工具
对这些被改动的源文件进行格式化。这些目录并非纯文档面：编译器
生成器、编译器测试、基准测试 harness 与基准测试脚本都是 CI 由格式化工具掌管的代码。
不要只修复被截断的 CI 日志里第一个格式化 diff。请提取完整的改动文件
范围，或对该语言所有改动文件运行格式化，然后确认不再残留格式化 diff。

## 文档要求

- 优先使用精确、能够在技术上站得住脚的表述，而不是营销话术。
- 让术语与规范文档以及语言指南保持一致。
- 如果协议或行为描述在文档与代码之间存在差异，请将其视为完成前必须先解决的问题。
- 对比性文字中，把宽泛的论断拆成具体的技术维度，提及有意义的例外，并避免绝对化的"竞品"或"赢家/输家"框架，除非用户明确要求。
