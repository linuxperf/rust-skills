# `Default` Trait

## 描述

Rust 中的许多类型都有[构造函数][constructor]。然而，构造函数是*特定于*具体类型的；Rust 无法对“所有具有 `new()` 方法的类型”进行抽象。为了解决这个问题，设计了 [`Default`] trait，它可以与容器和其他泛型类型一起使用（例如参见 [`Option::unwrap_or_default()`]）。值得一提的是，许多容器在适用时已经实现了该 trait。

不仅像 `Cow`、`Box` 或 `Arc` 这样的单元素容器为内部实现 `Default` 的类型实现了 `Default`，如果一个 struct 的所有字段都实现了 `Default`，还可以自动使用 `#[derive(Default)]`，因此实现 `Default` 的类型越多，它就越有用。

另一方面，构造函数可以接收多个参数，而 `default()` 方法不能接收参数。一个类型甚至可以有多个不同名称的构造函数，但每个类型只能有一个 `Default` 实现。

## 示例

```rust
use std::{path::PathBuf, time::Duration};

// note that we can simply auto-derive Default here.
#[derive(Default, Debug, PartialEq)]
struct MyConfiguration {
    // Option defaults to None
    output: Option<PathBuf>,
    // Vecs default to empty vector
    search_path: Vec<PathBuf>,
    // Duration defaults to zero time
    timeout: Duration,
    // bool defaults to false
    check: bool,
}

impl MyConfiguration {
    // add setters here
}

fn main() {
    // construct a new instance with default values
    let mut conf = MyConfiguration::default();
    // do something with conf here
    conf.check = true;
    println!("conf = {conf:#?}");

    // partial initialization with default values, creates the same instance
    let conf1 = MyConfiguration {
        check: true,
        ..Default::default()
    };
    assert_eq!(conf, conf1);
}
```

## 另请参阅

- [构造函数][constructor]惯用法是另一种生成实例的方式，这些实例可以是也可以不是“默认值”
- [`Default`] 文档（向下滚动可查看实现者列表）
- [`Option::unwrap_or_default()`]
- [`derive(new)`]

[constructor]: ctor.md
[`Default`]: https://doc.rust-lang.org/stable/std/default/trait.Default.html
[`Option::unwrap_or_default()`]: https://doc.rust-lang.org/stable/std/option/enum.Option.html#method.unwrap_or_default
[`derive(new)`]: https://crates.io/crates/derive-new/
