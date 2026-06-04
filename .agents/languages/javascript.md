# JavaScript 与 TypeScript

在修改 `javascript/` 时加载此文件。

## 规则

- JavaScript 与 TypeScript 命令在 `javascript/` 目录内运行。
- 该实现使用 npm 或 yarn 进行包管理。
- IDL Jest 测试应当局限于生成代码的构造以及本地的 `Fory` 序列化/反序列化断言。Java 驱动的跨语言对端编排应放在已有的集成测试框架中。
- `integration_tests/idl_tests` 下的各语言对端入口应与现有对端保持一致，并验证语义相等性，而不仅仅是反序列化再重新序列化字节。
- 保留绑定 writer、reader、ref、resolver 和 metadata 局部变量在外层闭包中的生成式序列化器热路径；在没有可度量的理由之前，不要将其替换为每次调用都查找上下文。
- 运行时值载体（例如 decimal 或精度缩减的数值类型）归属于核心 `types/` 的所有权边界，并需同步更新 imports、exports 与 codegen externals。
- 将 `TypeInfo` 保持为 schema 元数据。对兼容性敏感的决策应归属于 `TypeResolver` 或显式操作，而不是作为保留在元数据对象上的 resolver 状态。
- 在 config 构造时对可选 boolean 类型的配置值进行归一化；不要在运行时路径中携带表示 `false` 的 `null`。

## 命令

```bash
# 安装依赖
npm install

# 运行测试
node ./node_modules/.bin/jest --ci --reporters=default --reporters=jest-junit

# Lint TypeScript
git ls-files -- '*.ts' | xargs -P 5 node ./node_modules/.bin/eslint
```
