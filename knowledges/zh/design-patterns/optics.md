# 函数式语言中的 Optics

Optics 是函数式语言中常见的一种 API 设计方式。这是一个纯函数式概念，在 Rust 中并不常用。

尽管如此，探索这一概念有助于理解 Rust API 中的其他模式，例如[访问者模式（visitors）](../patterns/behavioural/visitor.md)。此外，它们也有一些小众的使用场景。

这是一个相当庞大的主题，要全面深入其能力需要专门的语言设计书籍。不过，它们在 Rust 中的应用要简单得多。

为了解释这一概念的相关部分，本文将以 `Serde` API 为例，因为许多人仅通过阅读其 API 文档很难理解它的设计。

在此过程中，我们会介绍几种被称为 Optics 的具体模式，分别是 *Iso*、*Poly Iso* 和 *Prism*。

## 一个 API 示例：Serde

仅通过阅读 API 来理解 *Serde* 的工作原理是一项挑战，尤其是第一次接触时。以 `Deserializer` trait 为例，任何解析新数据格式的库都需要实现它：

```rust,ignore
pub trait Deserializer<'de>: Sized {
    type Error: Error;

    fn deserialize_any<V>(self, visitor: V) -> Result<V::Value, Self::Error>
    where
        V: Visitor<'de>;

    fn deserialize_bool<V>(self, visitor: V) -> Result<V::Value, Self::Error>
    where
        V: Visitor<'de>;

    // remainder omitted
}
```

下面是通过泛型传入的 `Visitor` trait 的定义：

```rust,ignore
pub trait Visitor<'de>: Sized {
    type Value;

    fn visit_bool<E>(self, v: bool) -> Result<Self::Value, E>
    where
        E: Error;

    fn visit_u64<E>(self, v: u64) -> Result<Self::Value, E>
    where
        E: Error;

    fn visit_str<E>(self, v: &str) -> Result<Self::Value, E>
    where
        E: Error;

    // remainder omitted
}
```

这里涉及大量的类型擦除（type erasure），多层关联类型在两者之间来回传递。

但从宏观来看，这究竟是为了什么？为什么不直接让 `Visitor` 在流式 API 中返回调用者所需的片段就完事了呢？为什么要引入这么多额外的部分？

理解这一点的一种方式，是考察函数式语言中的一个概念，称为 *optics*。

这是一种组合行为与属性的方式，旨在促进 Rust 中常见的模式：错误处理、类型转换等。[^1]

Rust 语言本身并不直接很好地支持这些概念。然而，它们出现在语言自身的设计中，其思想也能帮助我们理解一些 Rust API。因此，本文将尝试以 Rust 的方式来解释这些概念。

这或许能揭示这些 API 所实现的目标：特定的可组合性（composability）属性。

## 基础 Optics

### Iso

Iso 是两个类型之间的值转换器。它极其简单，但在概念上是一个重要的构建块。

举个例子，假设我们有一个自定义哈希表结构，用作文档的词汇索引（concordance）。[^2] 它使用字符串作为键（单词），使用索引列表作为值（例如文件偏移量）。

一个关键特性是能够将这种格式序列化到磁盘。一种“快速而粗糙”的方法是实现与 JSON 格式字符串之间的相互转换。（暂时忽略错误处理，稍后再处理。）

用函数式语言用户熟悉的标准形式来写：

```text
case class ConcordanceSerDe {
  serialize: Concordance -> String
  deserialize: String -> Concordance
}
```

因此，Iso 就是一对用于转换不同类型值的函数：`serialize` 和 `deserialize`。

一个直接的实现如下：

```rust
use std::collections::HashMap;

struct Concordance {
    keys: HashMap<String, usize>,
    value_table: Vec<(usize, usize)>,
}

struct ConcordanceSerde {}

impl ConcordanceSerde {
    fn serialize(value: Concordance) -> String {
        todo!()
    }
    // invalid concordances are empty
    fn deserialize(value: String) -> Concordance {
        todo!()
    }
}
```

这看起来可能有点多余。在 Rust 中，这类行为通常通过 trait 来实现。毕竟，标准库里就已经有 `FromStr` 和 `ToString`。

而这正是我们下一个主题的切入点：Poly Iso。

### Poly Iso

前面的例子只是在两个固定类型的值之间进行转换。接下来这个构建块在此基础上引入了泛型，变得更加有趣。

Poly Iso 允许一个操作对任意类型保持泛型，同时返回单一类型。

这让我们更接近解析器（parser）的概念。考虑一个忽略错误情况的基础解析器会做什么。同样，这是它的标准形式：

```text
case class Serde[T] {
    deserialize(String) -> T
    serialize(T) -> String
}
```

这里我们引入了第一个泛型参数，即待转换的类型 `T`。

在 Rust 中，这可以用标准库中的一对 trait 来实现：`FromStr` 和 `ToString`。Rust 的版本甚至还处理了错误：

```rust,ignore
pub trait FromStr: Sized {
    type Err;

    fn from_str(s: &str) -> Result<Self, Self::Err>;
}

pub trait ToString {
    fn to_string(&self) -> String;
}
```

与 Iso 不同，Poly Iso 允许应用于多种类型，并以泛型方式返回它们。这正是基础字符串解析器所需要的。

乍一看，这似乎是编写解析器的不错选择。让我们看看它的实际效果：

```rust,ignore
use anyhow;

use std::str::FromStr;

struct TestStruct {
    a: usize,
    b: String,
}

impl FromStr for TestStruct {
    type Err = anyhow::Error;
    fn from_str(s: &str) -> Result<TestStruct, Self::Err> {
        todo!()
    }
}

impl ToString for TestStruct {
    fn to_string(&self) -> String {
        todo!()
    }
}

fn main() {
    let a = TestStruct {
        a: 5,
        b: "hello".to_string(),
    };
    println!("Our Test Struct as JSON: {}", a.to_string());
}
```

这看起来合情合理。但这种做法存在两个问题。

首先，`to_string` 并不会向 API 使用者表明“这是 JSON”。每个类型都必须就 JSON 表示达成一致，而 Rust 标准库中的许多类型本来就不是这样做的。使用它并不合适。不过这个问题很容易通过定义我们自己的 trait 来解决。

但还有第二个更微妙的问题：可扩展性（scaling）。

当每个类型都手写 `to_string` 时，这是可行的。但如果每个想要让自己的类型支持序列化的人都必须自己编写一大堆代码——甚至可能使用不同的 JSON 库——很快就会变得一团糟！

答案正是 Serde 的两大核心创新之一：一个独立的数据模型，用数据序列化语言共有的结构来表示 Rust 数据。这样一来，它就可以利用 Rust 的代码生成能力创建一个中间转换类型，称之为 `Visitor`。

用标准形式表示（为简化起见，同样跳过错误处理）：

```text
case class Serde[T] {
    deserialize: Visitor[T] -> T
    serialize: T -> Visitor[T]
}

case class Visitor[T] {
    toJson: Visitor[T] -> String
    fromJson: String -> Visitor[T]
}
```

这样就分别得到了一个 Poly Iso 和一个 Iso。两者都可以用 trait 来实现：

```rust
trait Serde {
    type V;
    fn deserialize(visitor: Self::V) -> Self;
    fn serialize(self) -> Self::V;
}

trait Visitor {
    fn to_json(self) -> String;
    fn from_json(json: String) -> Self;
}
```

由于存在一套统一的规则将 Rust 结构体转换为独立数据模型形式，甚至可以通过代码生成来创建与类型 `T` 关联的 `Visitor`：

```rust,ignore
#[derive(Default, Serde)] // the "Serde" derive creates the trait impl block
struct TestStruct {
    a: usize,
    b: String,
}

// user writes this macro to generate an associated visitor type
generate_visitor!(TestStruct);
```

但让我们实际试一下这种方法：

```rust,ignore
fn main() {
    let a = TestStruct { a: 5, b: "hello".to_string() };
    let a_data = a.serialize().to_json();
    println!("Our Test Struct as JSON: {a_data}");
    let b = TestStruct::deserialize(
        generated_visitor_for!(TestStruct)::from_json(a_data));
}
```

结果发现，这种转换其实并不对称！理论上是对称的，但在自动生成的代码中，从 `String` 一路转换回来所需的实际类型名称被隐藏了。我们需要某种 `generated_visitor_for!` 宏来获取该类型名称。

虽然有些别扭，但它还能工作……直到我们面对那个显而易见的大问题。

目前唯一支持的格式是 JSON。我们该如何支持更多格式？

当前的设计需要彻底重写所有代码生成逻辑，并创建一个新的 Serde trait。这非常糟糕，而且完全没有扩展性！

为了解决这个问题，我们需要更强大的工具。

## Prism

为了把格式考虑进来，我们需要如下标准形式的结构：

```text
case class Serde[T, F] {
    serialize: T, F -> String
    deserialize: String, F -> Result[T, Error]
}
```

这种构造称为 Prism。它在泛型层次上比 Poly Iso “高一层”（在这里，“相交”的类型 F 是关键）。

遗憾的是，由于 `Visitor` 是一个 trait（因为每个具体实现都需要自己的定制代码），这将需要一种 Rust 不支持的泛型类型约束。

幸运的是，我们仍然保留了之前的 `Visitor` 类型。`Visitor` 在做什么？它试图让每个数据结构定义自己被解析的方式。

那么，如果我们能再为泛型格式增加一个接口呢？这样 `Visitor` 就只是实现细节，并将这两个 API “桥接”起来。

用标准形式表示：

```text
case class Serde[T] {
    serialize: F -> String
    deserialize F, String -> Result[T, Error]
}

case class VisitorForT {
    build: F, String -> Result[T, Error]
    decompose: F, T -> String
}

case class SerdeFormat[T, V] {
    toString: T, V -> String
    fromString: V, String -> Result[T, Error]
}
```

你看，底层变成了一对 Poly Iso，而它们完全可以用 trait 来实现！

由此我们便得到了 Serde API：

1. 每个需要序列化的类型实现 `Deserialize` 或 `Serialize`，等价于上面的 `Serde` 类。
1. 它们会获得一个实现 `Visitor` trait 的类型（确切地说是两个，每个方向各一个），这通常（但不总是）通过 derive 宏生成的代码来完成。其中包含了在数据类型与 Serde 数据模型格式之间进行构造或拆解的逻辑。
1. 实现 `Deserializer` trait 的类型处理所有特定于格式的细节，并由 `Visitor` 来“驱动”。

这种拆分与 Rust 的类型擦除，实质上是通过间接层来实现一个 Prism。

你可以在 `Deserializer` trait 中看到这一点：

```rust,ignore
pub trait Deserializer<'de>: Sized {
    type Error: Error;

    fn deserialize_any<V>(self, visitor: V) -> Result<V::Value, Self::Error>
    where
        V: Visitor<'de>;

    fn deserialize_bool<V>(self, visitor: V) -> Result<V::Value, Self::Error>
    where
        V: Visitor<'de>;

    // remainder omitted
}
```

以及 `Visitor`：

```rust,ignore
pub trait Visitor<'de>: Sized {
    type Value;

    fn visit_bool<E>(self, v: bool) -> Result<Self::Value, E>
    where
        E: Error;

    fn visit_u64<E>(self, v: u64) -> Result<Self::Value, E>
    where
        E: Error;

    fn visit_str<E>(self, v: &str) -> Result<Self::Value, E>
    where
        E: Error;

    // remainder omitted
}
```

还有由宏实现的 `Deserialize` trait：

```rust,ignore
pub trait Deserialize<'de>: Sized {
    fn deserialize<D>(deserializer: D) -> Result<Self, D::Error>
    where
        D: Deserializer<'de>;
}
```

前面讲得比较抽象，让我们来看一个具体的例子。

实际的 Serde 是如何将一段 JSON 反序列化为前面提到的 `struct Concordance` 的？

1. 用户调用库函数来反序列化数据。这会基于 JSON 格式创建一个 `Deserializer`。
1. 根据结构体中的字段，创建一个 `Visitor`（稍后会详细介绍），它知道如何创建表示该结构体所需的泛型数据模型中的每种类型：`Vec`（列表）、`u64` 和 `String`。
1. `Deserializer` 在解析各个数据项时调用 `Visitor` 的方法。
1. `Visitor` 判断解析到的数据项是否符合预期；如果不符合，则抛出错误以表明反序列化失败。

对于上面这个非常简单的结构体，预期的访问模式如下：

1. 开始访问一个 map（*Serde* 中对应 `HashMap` 或 JSON 字典的概念）。
1. 访问名为 `"keys"` 的字符串键。
1. 开始访问一个 map 值。
1. 对于每一项，先访问一个字符串键，再访问一个整数值。
1. 访问 map 的结束标记。
1. 将该 map 存入数据结构的 `keys` 字段。
1. 访问名为 `"value_table"` 的字符串键。
1. 开始访问一个列表值。
1. 对于每一项，访问一个整数。
1. 访问列表的结束标记。
1. 将该列表存入 `value_table` 字段。
1. 访问 map 的结束标记。

但是，是什么决定了预期哪种“观察”模式呢？

函数式编程语言可以使用柯里化（currying），基于类型本身为每种类型创建反射。Rust 不支持这一点，因此每个类型都需要根据其字段和属性编写各自的代码。

*Serde* 通过 derive 宏解决了这一易用性难题：

```rust,ignore
use serde::Deserialize;

#[derive(Deserialize)]
struct IdRecord {
    name: String,
    customer_id: String,
}
```

该宏只是生成一个 `impl` 块，使该结构体实现名为 `Deserialize` 的 trait。

这就是决定如何创建该结构体本身的函数。代码是基于结构体的字段生成的。当调用解析库时——在我们的例子中是一个 JSON 解析库——它会创建一个 `Deserializer`，并将其作为参数调用 `Type::deserialize`。

随后 `deserialize` 代码会创建一个 `Visitor`，其调用会被 `Deserializer` “折射（refracted）”。如果一切顺利，最终该 `Visitor` 会构造出对应于所解析类型的值并将其返回。

完整示例请参阅 [*Serde* 文档](https://serde.rs/deserialize-struct.html)。

这样做的结果是：需要反序列化的类型只需实现 API 的“顶层”，而文件格式只需实现“底层”。由于泛型类型将它们桥接在一起，每一部分都可以与生态系统的其余部分无缝协作。

总而言之，正如这个 API 设计所展示的，Rust 受泛型启发的类型系统可以使其非常接近这些概念并发挥它们的威力。不过，它也可能需要过程宏来为泛型搭建桥梁。

如果你有兴趣深入了解这一主题，请查阅下一节内容。

## 另请参阅

- [lens-rs crate](https://crates.io/crates/lens-rs)：提供了现成的 lenses 实现，接口比本文示例更加简洁
- [Serde](https://serde.rs) 本身：它让终端用户（即定义结构体的人）无需理解底层细节即可直观地使用这些概念
- [luminance](https://github.com/phaazon/luminance-rs)：一个计算机图形绘制 crate，采用了类似的 API 设计，包括使用过程宏为不同像素类型的泛型缓冲区创建完整的 prism
- [关于 Scala 中 Lenses 的文章](https://web.archive.org/web/20221128185849/https://medium.com/zyseme-technology/functional-references-lens-and-other-optics-in-scala-e5f7e2fdafe)：即使不熟悉 Scala 也非常易于阅读
- [论文：Profunctor Optics: Modular Data Accessors](https://web.archive.org/web/20220701102832/https://arxiv.org/ftp/arxiv/papers/1703/1703.10857.pdf)
- [Musli](https://github.com/udoprog/musli)：一个尝试采用不同方法实现类似结构的库，例如摒弃了 visitor

[^1]: [School of Haskell: A Little Lens Starter Tutorial](https://web.archive.org/web/20221128190041/https://www.schoolofhaskell.com/school/to-infinity-and-beyond/pick-of-the-week/a-little-lens-starter-tutorial)

[^2]: [维基百科：Concordance（词汇索引）](https://en.wikipedia.org/wiki/Concordance_(publishing))
