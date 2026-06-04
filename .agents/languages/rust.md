# Rust

修改 `rust/` 或 Rust xlang 行为时加载本文件。

## 规则

- 在 `rust/` 目录内运行所有 cargo 命令。
- `rust/` 下的改动必须通过 `clippy` 与测试。
- Rust 代码必须无编译器与 Clippy 警告地通过编译。将警告视为阻塞项，并保持 `cargo clippy --all-targets --all-features -- -D warnings` 通过。
- 调试失败的 Rust 测试时使用 `RUST_BACKTRACE=1 FORY_PANIC_ON_ERROR=1`。
- 调试时需要查看测试输出，请加上 `-- --nocapture`。
- 运行完整 Rust 测试套件时不要设置 `FORY_PANIC_ON_ERROR=1`，因为部分测试会对错误内容进行断言。
- 当逻辑上的模块名与调用点已经稳定时，避免单纯为美化而进行的文件系统或模块改动。
- `ReadContext`、`WriteContext` 等操作上下文（operation context）应与运行时门面（runtime facade）并列，并聚合 resolver、buffer 与 config 状态；它们不是由 resolver 持有的子模块。
- 运行时载体（runtime carrier）属于 `types/`；schema 或 type-hash 辅助工具属于 metadata hashing，而不是放进通用的 wire/type-id 模块。
- 如果在 Rust 模块重构期间显式接受破坏性变更，请把宏、测试与同级 crate 直接接到新的边界上，而不要新增兼容性重导出（compatibility re-export）。
- 为保证热路径下的 panic 安全，需要保留 TLS 上下文的复用。请添加作用域守卫（scoped guard）或自有所有权的回退（owned fallback），而不是每次调用都分配新上下文，并在入口与成功出口处重置被复用的上下文。

## 关键路径

- `fory/src/lib.rs`
- `fory-core/src/fory.rs`
- `fory-core/src/resolver/type_resolver.rs`
- `fory-core/src/resolver/metastring_resolver.rs`
- `fory-core/src/resolver/context.rs`
- `fory-core/src/buffer.rs`
- `fory-core/src/meta`
- `fory-core/src/serializer`
- `fory-core/src/row`
- `fory-derive/src/object`
- `fory-derive/src/fory_row`

## 命令

```bash
# 检查代码
cargo check

# 构建
cargo build

# Lint
cargo clippy --all-targets --all-features -- -D warnings

# 运行测试
cargo test --features tests

# 运行指定测试
cargo test -p tests --test <test_file> <test_method>

# 运行子目录下的指定测试
cargo test --test mod <dir>::<test_file>::<test_method>

# 调试指定测试
RUST_BACKTRACE=1 FORY_PANIC_ON_ERROR=1 ENABLE_FORY_DEBUG_OUTPUT=1 cargo test --test mod <dir>::<test_file>::<test_method> -- --nocapture

# 查看 derive 宏展开后的生成代码
cargo expand --test mod <mod>::<file> > expanded.rs

# 格式化
cargo fmt

# 检查格式
cargo fmt --check

# 构建文档
cargo doc --lib --no-deps --all-features

# 运行基准测试
cd <project_dir>/benchmarks/rust
cargo bench
```

## Java 驱动的 Xlang 测试

```bash
cd java
mvn -T16 install -DskipTests
cd fory-core
RUST_BACKTRACE=1 FORY_PANIC_ON_ERROR=1 FORY_RUST_JAVA_CI=1 ENABLE_FORY_DEBUG_OUTPUT=1 mvn test -Dtest=org.apache.fory.xlang.RustXlangTest
```
