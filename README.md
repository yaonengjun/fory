<div align="center">
  <img width="65%" alt="Apache Fory logo" src="docs/images/logo/fory-horizontal.png"><br>
</div>

[![Build Status](https://img.shields.io/github/actions/workflow/status/apache/fory/ci.yml?branch=main&style=for-the-badge&label=GITHUB%20ACTIONS&logo=github)](https://github.com/apache/fory/actions/workflows/ci.yml)
[![Slack Channel](https://img.shields.io/badge/slack-join-3f0e40?logo=slack&style=for-the-badge)](https://join.slack.com/t/fory-project/shared_invite/zt-36g0qouzm-kcQSvV_dtfbtBKHRwT5gsw)
[![X](https://img.shields.io/badge/@ApacheFory-follow-blue?logo=x&style=for-the-badge)](https://x.com/ApacheFory)
[![Maven Version](https://img.shields.io/maven-central/v/org.apache.fory/fory-core?style=for-the-badge)](https://search.maven.org/#search|gav|1|g:"org.apache.fory"%20AND%20a:"fory-core")
[![Crates.io](https://img.shields.io/crates/v/fory.svg?style=for-the-badge)](https://crates.io/crates/fory)
[![PyPI](https://img.shields.io/pypi/v/pyfory.svg?logo=PyPI&style=for-the-badge)](https://pypi.org/project/pyfory/)
[![npm](https://img.shields.io/npm/v/%40apache-fory%2Fcore?logo=npm&style=for-the-badge)](https://www.npmjs.com/package/@apache-fory/core)
[![NuGet](https://img.shields.io/nuget/v/Apache.Fory?logo=nuget&style=for-the-badge)](https://www.nuget.org/packages/Apache.Fory)
[![pub.dev](https://img.shields.io/pub/v/fory?logo=dart&style=for-the-badge)](https://pub.dev/packages/fory)

**Apache Fory™** 是一个面向地道领域对象（idiomatic domain objects）、模式 IDL（schema IDL）以及跨语言数据交换的、极速的多语言序列化（serialization）框架。

<https://fory.apache.org>

## 为什么选择 Fory

Fory 为跨语言、跨运行时的高速紧凑序列化而生。它能直接使用各语言中的地道对象，在需要契约时支持共享 schema，并能保留诸如共享引用与循环引用等对象特性。

- **高效的跨语言编码（Cross-Language Encoding）**：在多种受支持的语言之间交换载荷（payload），具备紧凑的二进制编码、元数据打包（metadata packing）、schema 演进（schema evolution）、共享/循环引用以及多态运行时类型（polymorphic runtime types）。
- **领域对象优先（Domain Objects First）**：直接序列化 Java 类、Python dataclass、Go struct、Rust/C++ struct，以及由生成器产出的或带注解的模型类型。当对象身份（identity）很重要时，保留共享与循环引用。
- **引用感知的 Schema IDL（Reference-Aware Schema IDL）**：在 schema 中直接支持共享与循环引用，同时支持数值、字符串、列表、映射、数组、枚举、struct 与 union。Schema 只需定义一次，即可为各语言生成原生的领域对象，无需向用户代码强行引入包装类型。
- **行格式随机访问（Row-Format Random Access）**：无需重建整个对象即可读取字段、数组与嵌套值，支持零拷贝（zero-copy）访问与部分读取（partial reads）。
- **运行时优化（Optimized Runtimes）**：Java 的 JIT 序列化器以及其他运行时中生成式/静态序列化器让热路径（hot path）保持高速、载荷保持紧凑。
- **语言与平台支持**：Java、Python、C++、Go、Rust、JavaScript/TypeScript、C#、Swift、Dart、Scala 与 Kotlin，覆盖 GraalVM 原生镜像、Android、Dart VM/Flutter/Web、以及 Node.js/浏览器 JavaScript。

## 性能

基准测试显示，在代表性的工作负载（workload）上，Fory 相比常见序列化框架具有更高的吞吐量（throughput）和更小的序列化载荷。Java 的对比集最为完整；其他图表展示了各受支持语言在其特定运行时上的结果。

**Java** [基准测试](docs/benchmarks/java)

在 Java 序列化基准测试中，Fory 在特定工作负载上可达到 JDK 序列化吞吐量的 **170 倍**。

<p align="center">
<img src="docs/benchmarks/java/java_repo_serialization_throughput.png" width="95%" alt="Java serialization throughput">
</p>

<p align="center">
<img src="docs/benchmarks/java/java_repo_deserialization_throughput.png" width="95%" alt="Java deserialization throughput">
</p>

<p align="center">
<img src="docs/benchmarks/java/throughput.png" width="95%" alt="Java xlang throughput">
</p>

**Python** [基准测试](benchmarks/python)

<p align="center">
<img src="docs/benchmarks/python/throughput.png" width="95%" alt="Python serialization throughput">
</p>

**Rust** [基准测试](benchmarks/rust)

<p align="center">
<img src="docs/benchmarks/rust/throughput.png" width="95%" alt="Rust serialization throughput">
</p>

<details>
<summary><strong><a href="benchmarks/cpp">C++</a>、<a href="benchmarks/go">Go</a>、<a href="docs/benchmarks/javascript">JavaScript/TypeScript</a>、<a href="docs/benchmarks/csharp">C#</a>、<a href="docs/benchmarks/swift">Swift</a> 以及 <a href="docs/benchmarks/dart">Dart</a> 的基准测试</strong></summary>

**C++** [基准测试](benchmarks/cpp)

<p align="center">
<img src="docs/benchmarks/cpp/throughput.png" width="95%" alt="C++ serialization throughput">
</p>

**Go** [基准测试](benchmarks/go)

<p align="center">
<img src="docs/benchmarks/go/throughput.png" width="95%" alt="Go serialization throughput">
</p>

**JavaScript/TypeScript** [基准测试](docs/benchmarks/javascript)

<p align="center">
<img src="docs/benchmarks/javascript/throughput.png" width="95%" alt="JavaScript serialization throughput">
</p>

**C#** [基准测试](docs/benchmarks/csharp)

<p align="center">
<img src="docs/benchmarks/csharp/throughput.png" width="95%" alt="C# serialization throughput">
</p>

**Swift** [基准测试](docs/benchmarks/swift)

<p align="center">
<img src="docs/benchmarks/swift/throughput.png" width="95%" alt="Swift serialization throughput">
</p>

**Dart** [基准测试](docs/benchmarks/dart)

<p align="center">
<img src="docs/benchmarks/dart/throughput.png" width="95%" alt="Dart serialization throughput">
</p>

</details>

## 安装

选择你使用的运行时，运行对应的包管理器命令，或将依赖块粘贴到你的构建文件中。

**Java**

Maven：

```xml
<dependency>
  <groupId>org.apache.fory</groupId>
  <artifactId>fory-core</artifactId>
  <version>1.0.0</version>
</dependency>
```

Gradle：

```gradle
implementation "org.apache.fory:fory-core:1.0.0"
```

**Scala**

sbt：

```scala
libraryDependencies += "org.apache.fory" %% "fory-scala" % "1.0.0"
```

**Kotlin**

Gradle：

```kotlin
implementation("org.apache.fory:fory-kotlin:1.0.0")
```

Maven：

```xml
<dependency>
  <groupId>org.apache.fory</groupId>
  <artifactId>fory-kotlin</artifactId>
  <version>1.0.0</version>
</dependency>
```

**Python**

```bash
pip install pyfory
```

如需启用行格式（row-format）支持：

```bash
pip install "pyfory[format]"
```

**Rust**

`Cargo.toml`：

```toml
[dependencies]
fory = "1.0.0"
```

**C++**

CMake：

```cmake
include(FetchContent)
FetchContent_Declare(
  fory
  GIT_REPOSITORY https://github.com/apache/fory.git
  GIT_TAG v1.0.0
  SOURCE_SUBDIR cpp
)
FetchContent_MakeAvailable(fory)
target_link_libraries(my_app PRIVATE fory::serialization)
```

Bazel：

```bazel
# MODULE.bazel
bazel_dep(name = "fory", version = "1.0.0")
git_override(module_name = "fory", remote = "https://github.com/apache/fory.git", commit = "v1.0.0")

# BUILD
deps = ["@fory//cpp/fory/serialization:fory_serialization"]
```

使用 MSVC 构建 C++ 时，请启用符合标准的预处理器选项 `/Zc:preprocessor`；具体设置请参见 C++ 安装指南。

完整的 CMake、Bazel 及源码构建细节，请参见 [C++ 安装指南](https://fory.apache.org/docs/guide/cpp/#installation)。

**Go**

```bash
go get github.com/apache/fory/go/fory
```

**JavaScript/TypeScript**

```bash
npm install @apache-fory/core
```

如需启用 Node.js 字符串快路径（fast path）：

```bash
npm install @apache-fory/core @apache-fory/hps
```

**C#**

```bash
dotnet add package Apache.Fory --version 1.0.0
```

**Dart**

```bash
dart pub add fory:^1.0.0
dart pub add dev:build_runner
```

**Swift**

将 Fory 加入 `Package.swift`：

```swift
dependencies: [
  .package(url: "https://github.com/apache/fory.git", exact: "1.0.0")
],
targets: [
  .target(
    name: "YourTarget",
    dependencies: [.product(name: "Fory", package: "fory")]
  )
]
```

生成式序列化器（generated serializer）的配置请参见 [Swift 指南](https://fory.apache.org/docs/guide/swift/)。

**从源码开发**

参见 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。

Java、Scala 与 Kotlin 的快照（snapshot）版本可从 `https://repository.apache.org/snapshots/` 获取，对应的版本号后缀为 `-SNAPSHOT`。

## 选择序列化模式

| 模式            | 适用场景                                                  | 起步阅读                                                |
| --------------- | --------------------------------------------------------- | ------------------------------------------------------- |
| Xlang 模式      | 数据需要跨语言边界传输                                    | [跨语言指南](docs/guide/xlang)                          |
| Native 模式     | 生产方与消费方在同一种语言                                | 对应运行时的语言指南                                    |
| 行格式（Row format） | 需要随机字段访问或分析型的部分读取                    | [行格式规范](docs/specification/row_format_spec.md)     |

对于 Java、Scala、Kotlin、Python、C++、Go 与 Rust，同语言流量请使用 native 模式。它避免了 xlang 的跨语言类型映射和元数据约束，更贴近各运行时的原生类型系统，并能支持更广泛的语言专属对象图。当生产方与消费方都在同一运行时家族、且你希望使用原生对象模型而非可移植的跨语言 schema 时，就使用 native 模式。

对于纯 JVM 系统，native 模式是 JDK 序列化、Kryo、FST、Hessian 以及仅在 Java 内使用的 Protocol Buffers 载荷的替代路径。对于纯 Python 系统，native 模式是 pickle 与 cloudpickle 的替代路径。

Compatible（兼容）模式是 Fory 的 schema 演进模式。它会写入读取方与写入方在 schema 不一致时所需的元数据。Xlang 模式默认启用 compatible 模式，以更好地处理语言类型系统之间的差异；Native 模式默认关闭它，以获得更小的载荷与更高的吞吐量。

当服务独立部署、或字段可能随时间增删时，请使用 compatible 模式。当读写两端 schema 同步发布、且你追求最小载荷时，请使用 schema-consistent（schema 一致）模式。

对于 xlang 模式，所有对等端（peer）都必须就类型身份（type identity）达成一致。基于名称（name-based）的注册在示例中可读性更好；数字 ID 更小、更快，但要求所有读写方都协调一致。

## 跨语言序列化

Xlang 模式写入的是跨语言 Fory 线协议（wire format）。当运行时使用相同的类型身份、相同的 compatible 模式设置以及相同的字段 schema 时，一种运行时产生的字节可被另一种运行时读取。

**Java**

```java
import org.apache.fory.Fory;

public class Example {
  public static class Person {
    public String name;
    public int age;
  }

  public static void main(String[] args) {
    Fory fory = Fory.builder().withXlang(true).build();
    fory.register(Person.class, "example.Person");

    Person person = new Person();
    person.name = "Alice";
    person.age = 30;

    byte[] bytes = fory.serialize(person);
    Person decoded = (Person) fory.deserialize(bytes);
    System.out.println(decoded.name);
  }
}
```

**Python**

```python
from dataclasses import dataclass

import pyfory

@dataclass
class Person:
    name: str
    age: pyfory.Int32

fory = pyfory.Fory(xlang=True)
fory.register_type(Person, typename="example.Person")

data = fory.serialize(Person("Alice", 30))
person = fory.deserialize(data)
print(person.name)
```

**Go**

```go
package main

import (
    "fmt"

    "github.com/apache/fory/go/fory"
)

type Person struct {
    Name string
    Age  int32
}

func main() {
    f := fory.New(fory.WithXlang(true))
    if err := f.RegisterStructByName(Person{}, "example.Person"); err != nil {
        panic(err)
    }

    data, _ := f.Serialize(&Person{Name: "Alice", Age: 30})
    var person Person
    if err := f.Deserialize(data, &person); err != nil {
        panic(err)
    }
    fmt.Println(person.Name)
}
```

**Rust**

```rust
use fory::{Error, Fory, ForyStruct};

#[derive(ForyStruct, Debug, PartialEq)]
struct Person {
    name: String,
    age: i32,
}

fn main() -> Result<(), Error> {
    let mut fory = Fory::builder().xlang(true).build();
    fory.register_by_name::<Person>("example", "Person")?;

    let bytes = fory.serialize(&Person {
        name: "Alice".to_string(),
        age: 30,
    })?;
    let person: Person = fory.deserialize(&bytes)?;
    println!("{}", person.name);
    Ok(())
}
```

**C++**

```cpp
#include "fory/serialization/fory.h"
#include <cstdint>
#include <iostream>
#include <string>

using namespace fory::serialization;

struct Person {
  std::string name;
  int32_t age;
};
FORY_STRUCT(Person, name, age);

int main() {
  auto fory = Fory::builder().xlang(true).build();
  fory.register_struct<Person>("example", "Person");

  auto bytes = fory.serialize(Person{"Alice", 30}).value();
  Person person = fory.deserialize<Person>(bytes).value();
  std::cout << person.name << std::endl;
}
```

**JavaScript/TypeScript**

```ts
import Fory, { Type } from "@apache-fory/core";

const personType = Type.struct(
  { typeName: "example.Person" },
  {
    name: Type.string(),
    age: Type.int32(),
  },
);

const fory = new Fory();
const { serialize, deserialize } = fory.register(personType);

const bytes = serialize({ name: "Alice", age: 30 });
const person = deserialize(bytes);
console.log(person.name);
```

**C#**

```csharp
using Apache.Fory;

[ForyStruct]
public sealed class Person
{
    public string Name { get; set; } = string.Empty;
    public int Age { get; set; }
}

Fory fory = Fory.Builder().Build();
fory.Register<Person>("example", "Person");

byte[] bytes = fory.Serialize(new Person { Name = "Alice", Age = 30 });
Person person = fory.Deserialize<Person>(bytes);
Console.WriteLine(person.Name);
```

C# 始终写入 xlang 帧头（frame header），因此没有单独的 xlang builder 开关。

**Dart**

```dart
import 'package:fory/fory.dart';

part 'person.fory.dart';

@ForyStruct()
class Person {
  Person();

  String name = '';

  @ForyField(type: Int32Type())
  int age = 0;
}

void main() {
  final fory = Fory();
  PersonFory.register(
    fory,
    Person,
    namespace: 'example',
    typeName: 'Person',
  );

  final bytes = fory.serialize(Person()
    ..name = 'Alice'
    ..age = 30);
  final person = fory.deserialize<Person>(bytes);
  print(person.name);
}
```

Dart 直接使用 xlang 线协议。运行前请先生成配套文件：

```bash
dart run build_runner build --delete-conflicting-outputs
```

**Swift**

```swift
import Fory

@ForyStruct
struct Person {
    var name: String = ""
    var age: Int32 = 0
}

let fory = Fory()
try fory.register(Person.self, namespace: "example", name: "Person")

let bytes = try fory.serialize(Person(name: "Alice", age: 30))
let person: Person = try fory.deserialize(bytes)
print(person.name)
```

**Scala**

```scala
import org.apache.fory.scala.ForyScala

case class Person(name: String, age: Int)

val fory = ForyScala.builder().withXlang(true).build()
fory.register(classOf[Person], "example.Person")

val bytes = fory.serialize(Person("Alice", 30))
val person = fory.deserialize(bytes).asInstanceOf[Person]
println(person.name)
```

**Kotlin**

```kotlin
import org.apache.fory.kotlin.ForyKotlin

data class Person(val name: String, val age: Int)

fun main() {
    val fory = ForyKotlin.builder().withXlang(true).build()
    fory.register(Person::class.java, "example.Person")

    val bytes = fory.serialize(Person("Alice", 30))
    val person = fory.deserialize(bytes) as Person
    println(person.name)
}
```

关于共享/循环引用、多态、数字 ID 与名称的取舍、以及类型映射规则，请参见[跨语言指南](docs/guide/xlang)与[类型映射规范](docs/specification/xlang_type_mapping.md)。

## 原生序列化（Native Serialization）

当写入方与读取方位于同一种语言时，请使用 native 模式。它针对各运行时的原生类型系统做了优化，可覆盖语言专属类型、对象图，以及那些 xlang 模式因可移植线协议约束而不能涵盖的框架替代场景。下文列出的语言提供了显式的 `xlang=false` 或 native 模式开关；未提供该开关的运行时仍走其文档所规定的默认路径。

在 Java 端，对 JDK 序列化、Kryo、FST、Hessian 或仅在 Java 内使用的 Protocol Buffers 载荷做替换时，请选择 Java native 模式。在 Python 端，替换仅在 Python 内使用的 pickle 或 cloudpickle 载荷时，请选择 Python native 模式。

对于不受信任的输入，请保持启用类/类型注册（class/type registration）。运行时专属的安全与兼容设置请参见各语言指南。

**Java**

```java
Fory fory = Fory.builder()
    .withXlang(false)
    .requireClassRegistration(true)
    .build();
// 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

**Python**

```python
fory = pyfory.Fory(xlang=False, ref=True)
# 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

**Go**

```go
f := fory.New(fory.WithXlang(false))
// 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

**Rust**

```rust
let mut fory = Fory::builder().xlang(false).build();
// 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

**C++**

```cpp
auto fory = Fory::builder().xlang(false).build();
// 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

**Scala**

```scala
import org.apache.fory.scala.ForyScala

val fory = ForyScala.builder()
  .withXlang(false)
  .requireClassRegistration(true)
  .build()
// 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

**Kotlin**

```kotlin
import org.apache.fory.kotlin.ForyKotlin

val fory = ForyKotlin.builder()
    .withXlang(false)
    .requireClassRegistration(true)
    .build()
// 注册、序列化与反序列化的写法同上面的 xlang 示例。
```

## Schema IDL

Fory IDL 是 Fory 用于共享数据模型的 schema 语言。它支持引用、可空字段、列表、映射、数组、枚举、消息（message）与 union，能为 Java、Python、C++、Go、Rust、JavaScript/TypeScript、C#、Swift、Dart、Scala 与 Kotlin 生成原生数据结构。当多种语言需要共享同一份契约时使用它。

```protobuf
package tree;

message TreeNode {
    string id = 1;
    string name = 2;

    list<ref TreeNode> children = 3;
    ref(weak=true) TreeNode parent = 4; // back-pointer
}
```

参见 [Fory IDL 与编译器指南](https://fory.apache.org/docs/compiler)。

## 行格式（Row Format）

行格式用于随机访问与部分读取。下面的示例将一个带有整型数组字段的对象编码为二进制行，然后在不重建对象的前提下，从该二进制行中读取数组中的某一个元素。

**Python**

```python
from dataclasses import dataclass
from typing import List

import pyfory

@dataclass
class User:
    id: pyfory.Int32
    name: str
    scores: List[pyfory.Int32]

encoder = pyfory.encoder(User)
binary = encoder.to_row(User(1, "Alice", [98, 100, 95])).to_bytes()

row = pyfory.RowData(encoder.schema, binary)
print(row.name)
print(row.scores[1])
```

**Java**

```java
public class User {
  public int id;
  public String name;
  public int[] scores;
}

RowEncoder<User> encoder = Encoders.bean(User.class);

User user = new User();
user.id = 1;
user.name = "Alice";
user.scores = new int[] {98, 100, 95};

BinaryRow row = encoder.toRow(user);

Schema schema = encoder.schema();
Schema.StringField nameField = schema.stringField("name");
Schema.ArrayField scoresField = schema.arrayField("scores");

String name = nameField.get(row);
ArrayData scores = scoresField.get(row);
int secondScore = scores.getInt32(1);
```

关于 Java 端的 import、嵌套 struct、数组/映射、Arrow 集成以及部分反序列化（partial deserialization），请参见 [Java 行格式指南](https://fory.apache.org/docs/guide/java/row_format)、[Python 行格式指南](docs/guide/python/row-format.md) 以及[行格式规范](docs/specification/row_format_spec.md)。

## 文档

**用户指南**

| 指南                  | 源文件                                                                       | 网站                                                               |
| --------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Java                  | [docs/guide/java](docs/guide/java)                                           | [查看](https://fory.apache.org/docs/guide/java/)                   |
| Python                | [docs/guide/python](docs/guide/python)                                       | [查看](https://fory.apache.org/docs/guide/python/)                 |
| Rust                  | [docs/guide/rust](docs/guide/rust)                                           | [查看](https://fory.apache.org/docs/guide/rust/)                   |
| C++                   | [docs/guide/cpp](docs/guide/cpp)                                             | [查看](https://fory.apache.org/docs/guide/cpp/)                    |
| Go                    | [docs/guide/go](docs/guide/go)                                               | [查看](https://fory.apache.org/docs/guide/go/)                     |
| JavaScript/TypeScript | [docs/guide/javascript](docs/guide/javascript)                               | [查看](https://fory.apache.org/docs/guide/javascript/)             |
| C#                    | [docs/guide/csharp](docs/guide/csharp)                                       | [查看](https://fory.apache.org/docs/guide/csharp/)                 |
| Swift                 | [docs/guide/swift](docs/guide/swift)                                         | [查看](https://fory.apache.org/docs/guide/swift/)                  |
| Dart                  | [docs/guide/dart](docs/guide/dart)                                           | [查看](https://fory.apache.org/docs/guide/dart/)                   |
| Scala                 | [docs/guide/scala](docs/guide/scala)                                         | [查看](https://fory.apache.org/docs/guide/scala/)                  |
| Kotlin                | [docs/guide/kotlin](docs/guide/kotlin)                                       | [查看](https://fory.apache.org/docs/guide/kotlin/)                 |
| 跨语言 xlang          | [docs/guide/xlang](docs/guide/xlang)                                         | [查看](https://fory.apache.org/docs/guide/xlang/)                  |
| Schema IDL/编译器     | [docs/compiler](docs/compiler)                                               | [查看](https://fory.apache.org/docs/compiler/)                     |
| GraalVM 原生镜像      | [docs/guide/java/graalvm-support.md](docs/guide/java/graalvm-support.md)     | [查看](https://fory.apache.org/docs/guide/java/graalvm_support)    |
| Android               | [docs/guide/kotlin/android-support.md](docs/guide/kotlin/android-support.md) | [查看](https://fory.apache.org/docs/guide/kotlin/android_support/) |
| 开发                  | [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)                                   | [查看](docs/DEVELOPMENT.md)                                        |

**规范**

| 规范                   | 源文件                                                                        | 网站                                                                        |
| ---------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Xlang 序列化           | [xlang_serialization_spec.md](docs/specification/xlang_serialization_spec.md) | [查看](https://fory.apache.org/docs/specification/xlang_serialization_spec) |
| Java 序列化            | [java_serialization_spec.md](docs/specification/java_serialization_spec.md)   | [查看](https://fory.apache.org/docs/specification/java_serialization_spec)  |
| 行格式                 | [row_format_spec.md](docs/specification/row_format_spec.md)                   | [查看](https://fory.apache.org/docs/specification/row_format_spec)          |
| 跨语言类型映射         | [xlang_type_mapping.md](docs/specification/xlang_type_mapping.md)             | [查看](https://fory.apache.org/docs/specification/xlang_type_mapping)       |

## 社区

- [Slack 工作空间](https://join.slack.com/t/fory-project/shared_invite/zt-36g0qouzm-kcQSvV_dtfbtBKHRwT5gsw)
- [X 上的 @ApacheFory](https://x.com/ApacheFory)
- [GitHub issues](https://github.com/apache/fory/issues)
- 用于开发讨论的 Apache Fory 邮件列表

## 贡献

提交 pull request 之前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。欢迎提交 Bug 报告、文档修复、测试、基准测试以及运行时改进。

## 许可证

Apache Fory™ 基于 [Apache License 2.0](LICENSE) 授权。
