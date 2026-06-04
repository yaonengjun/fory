# CI 与 PR 指南

在排查 GitHub Actions、准备 Pull Request 或撰写提交信息时加载本文件。

## 工作流指引

- `ci.yml`：跨语言的主 CI 工作流
- `build-native-*.yml`：macOS 与 Windows 的 Python wheel 构建
- `build-containerized-*.yml`：Linux 容器化的 Python wheel 构建
- `lint.yml`：格式化与 lint 检查
- `pr-lint.yml`：PR 标题及 PR 专属检查

## GitHub CLI 故障排查

```bash
# List all checks for a PR and their status
gh pr checks <PR_NUMBER> --repo apache/fory

# View failed job logs (get the job ID from gh pr checks output)
gh run view <RUN_ID> --repo apache/fory --job <JOB_ID> --log-failed

# View full job logs
gh run view <RUN_ID> --repo apache/fory --job <JOB_ID> --log
```

典型流程：

1. 运行 `gh pr checks <PR_NUMBER> --repo apache/fory`。
2. 通过 `gh run view ... --log-failed` 检查失败的 job。
3. 在本地复现失败、修复根因，然后重跑相关检查。
4. 持续关注最新的 PR head SHA，直到所有必需的工作流都已稳定结束；本地的定向验证与远端的全绿确认是两个独立要求。

## 工作范围与 worktree

- 评审任务与修复任务务必分开。对于纯评审请求，只汇报发现，不要修改文件、提交、推送、修复测试或更新文档，除非用户明确开启了修复任务。
- 当前分支上的修复应在当前工作区中进行。除非用户要求一个独立的实现 worktree，否则只为只读基线或隔离的 PR 评审使用额外的 worktree。
- 在推送 PR 工作前，请核实 `git remote -v`、当前分支以及 PR 的 head 仓库/分支；不要根据贡献者名字推断推送目标。
- 不要把任务草稿文件（如 `tasks/task-*.md`、`tasks/lessons.md` 或综合/计划笔记）加入暂存或提交，除非用户明确要求纳入版本管理。

## 常见 CI 失败

- 代码风格失败：运行相应的格式化工具（`clang-format`、`prettier`、`spotless:apply`、`dotnet format`、`cargo fmt` 等等）。
- Markdown lint 失败：运行 `prettier --write <file>`。
- C++ 构建失败：检查缺失的依赖、include 头文件以及与架构相关的 Bazel 标志。
- 测试失败：用能够证明修复有效的最小命令集在本地复现。
- 那些会捕获子进程 stdout/stderr 的 Java 测试框架，必须在等待之前并发地排空（drain）这些流或将其重定向，否则话痨型的对端测试会死锁。

## 工作流变更

- 在 ASF GitHub Actions 中，需要将新增的 `uses:` 条目与已批准的 Apache 基础设施 action 模式进行核对；当需要时，用已批准的 action 加上 shell 或 Python 逻辑替换未批准的 action。
- 当 GitHub Actions 上下文、常量或仓库内已有的配置文件可以提供稳定的非敏感取值时，不要让工作流去依赖新增的仓库变量或 secret。如果不存在安全默认值，请在合入之前先协调好所需的仓库配置。
- 如果某个 setup action 因为 runtime 弃用而失败，应该先核实当前官方的主版本号，然后升级到兼容的主版本，而不是给 runner 增加临时标志。
- 可复用的发布自动化属于 `ci/`，除非用户明确要求一个语言本地化的脚本。

## PR 期望

- PR 标题必须遵循 Conventional Commits（约定式提交）规范。
- 性能变更应使用 `perf` 类型，并附上基准测试数据。

## 提交信息格式

使用 Conventional Commits（约定式提交）规范，必要时附上语言或领域 scope：

```text
feat(java): add codegen support for xlang serialization
fix(rust): fix collection header when collection is empty
docs(python): add docs for xlang serialization
refactor(java): unify serialization exceptions hierarchy
perf(cpp): optimize buffer allocation in encoder
test(integration): add cross-language reference cycle tests
ci: update build matrix for latest JDK versions
chore(deps): update guava dependency to 32.0.0
```
