# 策略模式（又称 Policy 模式）

## 描述

[策略设计模式（Strategy design pattern）](https://en.wikipedia.org/wiki/Strategy_pattern)是一种能够实现关注点分离的技术。它还可以通过[依赖倒置（Dependency Inversion）](https://en.wikipedia.org/wiki/Dependency_inversion_principle)来解耦软件模块。

策略模式背后的基本思想是：对于解决特定问题的某个算法，我们仅在抽象层面上定义算法的骨架，而将算法的具体实现分离到不同的部分中。

这样一来，使用该算法的客户端可以选择某一种具体实现，而通用的算法流程保持不变。换句话说，抽象规范不依赖于派生类的具体实现，相反，具体实现必须遵循抽象规范。这就是我们称之为“依赖倒置”的原因。

## 动机

假设我们正在开发一个每月生成报告的项目。我们需要以不同的格式（策略）生成报告，例如 `JSON` 或 `Plain Text` 格式。但需求会随时间变化，我们无法预知未来会有什么样的要求。例如，我们可能需要以一种全新的格式生成报告，或者仅仅修改某种现有格式。

## 示例

在这个示例中，我们的不变部分（即抽象）是 `Formatter` 和 `Report`，而 `Text` 和 `Json` 则是我们的策略结构体。这些策略必须实现 `Formatter` trait。

```rust
use std::collections::HashMap;

type Data = HashMap<String, u32>;

trait Formatter {
    fn format(&self, data: &Data, buf: &mut String);
}

struct Report;

impl Report {
    // Write should be used but we kept it as String to ignore error handling
    fn generate<T: Formatter>(g: T, s: &mut String) {
        // backend operations...
        let mut data = HashMap::new();
        data.insert("one".to_string(), 1);
        data.insert("two".to_string(), 2);
        // generate report
        g.format(&data, s);
    }
}

struct Text;
impl Formatter for Text {
    fn format(&self, data: &Data, buf: &mut String) {
        for (k, v) in data {
            let entry = format!("{k} {v}\n");
            buf.push_str(&entry);
        }
    }
}

struct Json;
impl Formatter for Json {
    fn format(&self, data: &Data, buf: &mut String) {
        buf.push('[');
        for (k, v) in data.into_iter() {
            let entry = format!(r#"{{"{}":"{}"}}"#, k, v);
            buf.push_str(&entry);
            buf.push(',');
        }
        if !data.is_empty() {
            buf.pop(); // remove extra , at the end
        }
        buf.push(']');
    }
}

fn main() {
    let mut s = String::from("");
    Report::generate(Text, &mut s);
    assert!(s.contains("one 1"));
    assert!(s.contains("two 2"));

    s.clear(); // reuse the same buffer
    Report::generate(Json, &mut s);
    assert!(s.contains(r#"{"one":"1"}"#));
    assert!(s.contains(r#"{"two":"2"}"#));
}
```

## 优点

主要优点是关注点分离。例如，在此例中 `Report` 完全不需要了解 `Json` 和 `Text` 的具体实现，而输出实现也不必关心数据是如何预处理、存储和获取的。它们唯一需要知道的只是要实现的特定 trait 及其用于定义具体结果处理算法的方法，即 `Formatter` 和 `format(...)`。

## 缺点

每种策略都至少需要实现一个模块，因此模块数量会随着策略数量的增加而增加。如果有许多策略可供选择，用户还必须了解不同策略之间的差异。

## 讨论

在上面的示例中，所有策略都实现在同一个文件中。提供不同策略的方式包括：

- 全部放在同一个文件中（如本例所示，类似于按模块拆分）
- 拆分为不同的模块，例如 `formatter::json` 模块、`formatter::text` 模块
- 使用编译器特性标志（feature flags），例如 `json` feature、`text` feature
- 拆分为不同的 crate，例如 `json` crate、`text` crate

Serde crate 是 `Strategy` 模式在实践中的一个很好的例子。Serde 允许通过手动为我们的类型实现 `Serialize` 和 `Deserialize` trait 来[完全自定义](https://serde.rs/custom-serialization.html)序列化行为。例如，我们可以轻松地将 `serde_json` 替换为 `serde_cbor`，因为它们暴露了相似的方法。这一设计也让辅助 crate `serde_transcode` 更加实用和符合人体工程学。

不过，在 Rust 中设计这种模式并不一定非要使用 trait。

下面这个小示例演示了如何使用 Rust 的闭包（`closures`）来实现策略模式的思想：

```rust
struct Adder;
impl Adder {
    pub fn add<F>(x: u8, y: u8, f: F) -> u8
    where
        F: Fn(u8, u8) -> u8,
    {
        f(x, y)
    }
}

fn main() {
    let arith_adder = |x, y| x + y;
    let bool_adder = |x, y| {
        if x == 1 || y == 1 {
            1
        } else {
            0
        }
    };
    let custom_adder = |x, y| 2 * x + y;

    assert_eq!(9, Adder::add(4, 5, arith_adder));
    assert_eq!(0, Adder::add(0, 0, bool_adder));
    assert_eq!(5, Adder::add(1, 3, custom_adder));
}
```

事实上，Rust 在 `Option` 的 `map` 方法中就已经运用了这一思想：

```rust
fn main() {
    let val = Some("Rust");

    let len_strategy = |s: &str| s.len();
    assert_eq!(4, val.map(len_strategy).unwrap());

    let first_byte_strategy = |s: &str| s.bytes().next().unwrap();
    assert_eq!(82, val.map(first_byte_strategy).unwrap());
}
```

## 参见

- [策略模式（Strategy Pattern）](https://en.wikipedia.org/wiki/Strategy_pattern)
- [依赖注入（Dependency Injection）](https://en.wikipedia.org/wiki/Dependency_injection)
- [基于策略的设计（Policy Based Design）](https://en.wikipedia.org/wiki/Modern_C++_Design#Policy-based_design)
- [使用策略模式在 Rust 中为航天应用实现 TCP 服务器（Implementing a TCP server for Space Applications in Rust using the Strategy Pattern）](https://web.archive.org/web/20231003171500/https://robamu.github.io/posts/rust-strategy-pattern/)
