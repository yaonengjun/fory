# Kotlin

修改 `kotlin/` 时加载本文件。

## 规则

- 在 `kotlin/` 目录内运行 Kotlin Maven 命令。
- Kotlin 序列化器构建于 Java 实现之上。如果 Java 已发生改动且更新后的 Java 构件尚未安装，请先运行 `cd ../java && mvn -T16 install -DskipTests`。

## 命令

```bash
# 构建
mvn clean package

# 运行测试
mvn test
```
