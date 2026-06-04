# Go

在修改 `go/fory/` 或 Go xlang 行为时加载此文件。

## 规则

- Go 命令在 `go/fory/` 目录内运行。
- `go/` 下的修改必须通过格式化检查和测试。
- Go 实现专注于基于反射（reflection-based）和基于代码生成（codegen-based）的序列化。
- 在调试失败的 Go 测试时设置 `FORY_PANIC_ON_ERROR=1`，以便获取完整的调用栈。
- 运行完整的 Go 测试套件时不要设置 `FORY_PANIC_ON_ERROR=1`，因为部分测试会对错误内容进行断言。

## 关键路径

- `fory.go`
- `resolver.go`
- `type.go`
- `slice.go`
- `map.go`
- `set.go`
- `struct.go`
- `string.go`
- `buffer.go`
- `codegen/`
- `meta/`

## 命令

```bash
# 格式化代码
go fmt ./...

# 运行测试
go test -v ./...

# 带 race 检测运行测试
go test -race -v ./...

# 构建
go build

# 生成代码
go generate ./...
```

## Java 驱动的 Xlang 测试

```bash
cd java
mvn -T16 install -DskipTests
cd fory-core
FORY_GO_JAVA_CI=1 ENABLE_FORY_DEBUG_OUTPUT=1 mvn test -Dtest=org.apache.fory.xlang.GoXlangTest
```
