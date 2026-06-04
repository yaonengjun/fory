# Scala

修改 `scala/` 时加载本文件。

## 规则

- 在 `scala/` 目录内运行 Scala 命令。
- Scala 序列化器构建于 Java 实现之上。如果 Java 已发生改动且更新后的 Java 构件尚未安装，请先运行 `cd ../java && mvn -T16 install -DskipTests`。

## 命令

```bash
# 编译
sbt compile

# 运行测试
sbt test

# 格式化代码
sbt scalafmt
```
