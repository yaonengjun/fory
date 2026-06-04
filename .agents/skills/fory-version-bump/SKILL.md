---
name: fory-version-bump
description: 在 Java、Kotlin、Scala、Python、Rust、Go、C++、C#、Dart、JavaScript、Swift、集成测试、示例和源码文档中，统一升级 Apache Fory 的发布版本或发布后开发版本。在以下场景使用：准备发布版本、将 main 推进到下一个开发版本、将安装文档切换到已发布版本，或在 release 脚本运行后审计 Fory 版本一致性。
---

# Fory 版本升级 (Fory Version Bump)

## 任务目标 (Mission)

在 package 元数据、构建文件、集成测试、示例、lockfile 与源码文档之间一致地推进 Apache Fory 版本号，避免把发布版的安装文档与"下一个开发版本"的 package 版本混淆。

本 skill 是一道护栏，并非完整的事实来源。版本相关面会随时间变化。在按检查清单执行后，要再独立做一次审计，找出遗漏文件、过期文档、生成的 lockfile 以及不一致的生态特定版本格式。

## 加载上下文 (Load Context)

1. 阅读 `AGENTS.md`、`tasks/lessons.md`、`.agents/docs-and-formatting.md` 和 `.agents/ci-and-pr.md`。
2. 如果存在 `./.local/AGENTS.md`，阅读它。
3. 如果改动不仅限于版本字符串、还涉及语言特定的构建文件，阅读对应的 `.agents/languages/*.md`。
4. 编辑前先看当前的脏状态：

```bash
git status --short --branch
```

## 决定版本意图 (Decide Version Intent)

编辑前先把以下两个目标分清：

- **发布/包版本**：要发布的版本，例如 `1.0.0`。
- **下一个开发版本**：发布之后的版本，例如 `1.1.0-dev`。

常见的"发布后切分"：

- 活跃的 package/构建元数据切到下一个开发版本。
- 用户面向的安装文档、示例和包管理器代码片段指向已发布的版本。
- 网站仓库的配置不在本仓库；除非当前用户明确要求一并修改 `fory-site`，否则不要去改它。

## 各生态的版本形态 (Ecosystem Version Forms)

优先使用 `ci/release.py` 做归一化，而不是手动在每个生态里转换。

对输入 `1.1.0-dev`，期望的形式如下：

| 表面（Surface）                                  | 期望形式         |
| ------------------------------------------------ | ---------------- |
| Java、Kotlin、Scala、Maven 集成项目              | `1.1.0-SNAPSHOT` |
| Python 与编译器（compiler）相关包                | `1.1.0.dev0`     |
| Rust 包以及 path 依赖的版本                      | `1.1.0-alpha.0`  |
| 依赖 Fory 的 Go module                           | `v1.1.0-alpha.0` |
| JavaScript 包版本                                | `1.1.0-alpha.0`  |
| Dart 包                                          | `1.1.0-dev`      |
| C# 包元数据                                      | `1.1.0-dev`      |
| CMake 项目版本                                   | `1.1.0`          |
| Bazel module 版本                                | `1.1.0`          |
| 在 `1.0.0` 发布后的用户安装文档                  | `1.0.0`          |

不要重写无关的第三方依赖版本、基准数字、旧的 changelog 章节、被忽略的 `bin/`、`obj/`、`target/` 下的生成产物，或 lockfile 中的第三方包条目。

## 主要工作流 (Primary Workflow)

1. 当本次升级范围较广时，新建或更新一个长期任务文件。
2. 用 release helper 处理 package/构建元数据：

```bash
python ci/release.py bump_version -l all -version <next-dev-version>
```

3. 审计 release helper 没覆盖到的地方。历史上重要的位置包括：

- `MODULE.bazel`
- `javascript/package-lock.json`
- `integration_tests/idl_tests/kotlin/pom.xml`
- `integration_tests/idl_tests/dart/pubspec.yaml`
- `integration_tests/idl_tests/rust/Cargo.lock`
- 各包级 changelog，尤其是 `dart/packages/fory/CHANGELOG.md`

4. 更新源码文档与示例：

- `README.md`
- 各运行时 README，例如 `java/README.md`、`rust/README.md`、`scala/README.md`、`csharp/README.md`、`swift/README.md`、`dart/packages/fory/README.md`
- `docs/guide/**`
- 当编译器示例中包含 Fory 包版本时，更新 `docs/compiler/**`
- `examples/**`

5. 保持文档切分清晰：

- 已发布包的安装片段使用发布版本。
- 开发用的构建文件使用下一个开发版本。
- 仅供内部测试使用的 snapshot 文档，在描述本地 Maven 消费时可以使用 snapshot 版本。
- 包发布的 changelog 必须在发布后的开发版本升级之前提及该包对应的发布版本。Dart pub 会针对 `CHANGELOG.md` 校验当前包版本，缺少发布版本会导致发布失败。

## 独立审计 (Independent Audit Pass)

在机械式升级完成后，始终再做一次独立审计。不要假设上面的清单已经穷尽。

推荐搜索：

```bash
rg -n '0\.(13|14|16|17|18)(\.0|-dev|-alpha\.0)?|v0\.17\.0' \
  README.md docs csharp/README.md swift/README.md scala/README.md \
  java/README.md rust/README.md dart/packages/fory/README.md examples \
  --glob '!docs/benchmarks/**' --glob '!**/target/**' --glob '!**/build/**' \
  --glob '!**/node_modules/**'

rg -n '<next-dev-version-regex>' \
  README.md docs csharp/README.md swift/README.md scala/README.md \
  java/README.md rust/README.md dart/packages/fory/README.md examples \
  --glob '!**/target/**' --glob '!**/build/**' --glob '!**/node_modules/**'

rg -n '<previous-release-or-dev-version-regex>' \
  --glob '!tasks/**' --glob '!**/target/**' --glob '!**/build/**' \
  --glob '!**/bin/**' --glob '!**/obj/**' --glob '!**/node_modules/**'
```

随后逐条检查命中。预期的误报包括第三方依赖版本、基准测量值、历史 changelog 章节，以及测试数据中故意包含的类似版本字符串。

## 验证检查清单 (Verification Checklist)

- [ ] 编辑前已查看 `git status --short --branch`。
- [ ] 已写下发布版本与下一个开发版本的目标值。
- [ ] 在适用时已运行 `ci/release.py bump_version`。
- [ ] 已审计并补齐 helper 的盲点。
- [ ] CMake/Bazel 使用的是数值版本，而不是 `.dev` 后缀。
- [ ] Maven/SBT/Kotlin 在开发期使用 `-SNAPSHOT`。
- [ ] Python 版本符合 PEP 440，例如 `.dev0`。
- [ ] Rust、Go、JavaScript 版本使用 semver 预发布形式，例如 `-alpha.0`。
- [ ] Dart 与 C# 的开发版本使用 `-dev`。
- [ ] 用户面向的安装文档使用发布版本，而不是下一个开发版本。
- [ ] 各包级 `CHANGELOG.md` 在发布前已提及该包确切的发布版本。
- [ ] 发布后的 changelog 仅在发布版本章节存在之后，才保留或新增顶部的"下一个开发版本"章节。
- [ ] `javascript/package-lock.json` 与变更后的 JS 包版本保持一致。
- [ ] 受影响集成测试的 Rust lockfile 与变更后的 Rust 包版本保持一致。
- [ ] 除 `tasks/` 外的 markdown 文件已用 Prettier 格式化。
- [ ] JSON package 文件能够正常解析。
- [ ] POM 文件能够解析或 Maven parent 通过校验。
- [ ] 当 CMake 项目版本变更时，CMake 配置通过校验。
- [ ] 独立审计未发现无法解释的过期或不一致的 Fory 版本命中。
- [ ] `tasks/` 下的任务文件未被加入暂存区。

## 常用验证命令 (Useful Validation Commands)

```bash
prettier --write <changed-markdown-files>
git diff --check
node -e 'const fs=require("fs"); for (const p of process.argv.slice(1)) JSON.parse(fs.readFileSync(p,"utf8"));' \
  javascript/package-lock.json javascript/packages/core/package.json javascript/packages/hps/package.json
mvn -q -f java/pom.xml -N validate
mvn -q -f kotlin/pom.xml -N validate
cmake -S cpp -B /tmp/fory-cmake-version-check -DFORY_BUILD_TESTS=OFF
cargo metadata --locked --format-version 1
```

请在相应的工作目录下运行命令。对于 `cargo metadata`，使用 lockfile 发生变更的具体 Rust workspace 或集成测试目录。

## 收尾 (Finish)

- 汇总各生态实际使用的版本形态。
- 列出已执行的审计搜索与验证命令。
- 标注任何被有意保留的旧版本命中。
- 提交受版本管理的代码与文档变更，但不要包含 task 草稿文件。
