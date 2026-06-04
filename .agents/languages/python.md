# Python

修改 `python/`、Cython 序列化或 Python xlang 行为时加载本文件。

## 规则

- 在 `python/` 目录内运行 Python 命令。
- `python/` 下的改动必须通过格式化检查与测试。
- Fory Python 要求 CPython `3.8+`。
- 调试协议行为时，优先使用 `ENABLE_FORY_CYTHON_SERIALIZATION=0`。
- Python 模式是纯 Python 的 xlang 实现，主要用于调试与测试。
- Cython 模式是默认的高性能实现。
- Cython 模式拥有运行时热路径（hot path）。不要在 Python 与 Cython 之间复制核心运行时类型，不要把 Python 门面（facade）方法暗中转发到隐藏的 Cython 内部，也不要保留已废弃的兼容垫片（shim），除非用户明确需要某条兼容模块路径。
- 对固定的热路径形状，使用显式的 Cython 字段与方法。避免 `__getattr__`、泛化的 `object` 字段、公开桥接内部，或在所有权可保持显式时使用 `Fory` 反向引用。
- Python 与 Cython 的上下文/引用追踪分支条件与栈变更应在语义上保持对齐，除非存在文档化的有意差异。
- 公共值构造函数应接受常规 Python 值。原始位（raw-bit）、原始缓冲区（raw-buffer）与 memoryview 入口应作为显式的底层 API；打包载体（packed carrier）在合适情况下应由实际存储所有者暴露 buffer 协议。
- 调试运行时或基准行为时，把本地包安装到正在测试的目标解释器中，而不要依赖混合的 `PYTHONPATH` 状态。
- 修改 wheel 或扩展构建流水线时，扩展模块路径应来自当前的构建目标、打包配置或 wheel 载荷发现，而不是沿用历史的模块名。
- 新增 Python 测试名称保持简洁并聚焦于行为；避免使用句子长度的命名重述测试体里已显而易见的 setup 细节。
- `ENABLE_FORY_DEBUG_OUTPUT=1` 启用结构体序列化与反序列化的详细日志。

## 关键路径

- `pyfory/serialization.pyx`
- `pyfory/_fory.py`
- `pyfory/registry.py`
- `pyfory/serializer.py`
- `pyfory/includes`
- `pyfory/resolver.py`
- `pyfory/format`
- `pyfory/buffer.pyx`

## 命令

```bash
# 清理构建产物
rm -rf build dist .pytest_cache
bazel clean --expunge

# 格式化与 lint
ruff format .
ruff check --fix .

# 安装
pip install -v -e .

# 在 x86_64 上构建原生扩展
bazel build //:cp_fory_so --@rules_python//python/config_settings:python_version=X.Y --config=x86_64

# 在 arm64 / aarch64 上构建原生扩展
bazel build //:cp_fory_so --@rules_python//python/config_settings:python_version=X.Y --copt=-fsigned-char

# 不使用 Cython 运行测试
ENABLE_FORY_CYTHON_SERIALIZATION=0 pytest -v -s .

# 使用 Cython 运行测试
ENABLE_FORY_CYTHON_SERIALIZATION=1 pytest -v -s .
```

## Java 驱动的 Xlang 测试

```bash
cd java
mvn -T16 install -DskipTests
cd fory-core
FORY_PYTHON_JAVA_CI=1 ENABLE_FORY_CYTHON_SERIALIZATION=0 ENABLE_FORY_DEBUG_OUTPUT=1 mvn -T16 test -Dtest=org.apache.fory.xlang.PythonXlangTest
FORY_PYTHON_JAVA_CI=1 ENABLE_FORY_CYTHON_SERIALIZATION=1 ENABLE_FORY_DEBUG_OUTPUT=1 mvn -T16 test -Dtest=org.apache.fory.xlang.PythonXlangTest
```

## 调试

- 使用 `cython --cplus -a pyfory/serialization.pyx` 生成带注解的 Cython 输出。
- 使用 `FORY_DEBUG=true python setup.py build_ext --inplace` 构建调试版扩展。
