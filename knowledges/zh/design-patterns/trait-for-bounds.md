# 使用自定义 trait 避免复杂的类型约束

## 描述

Trait 约束有时会变得相当笨重，尤其是当其中涉及某个 `Fn` trait[^fn-traits] 且对输出类型有特定要求时。在这种情况下，引入一个新的 trait 可以帮助减少冗长代码、消除部分类型参数，从而提升表达力。这样的 trait 可以配上一个泛型 `impl`，覆盖所有满足原始约束的类型。

## 示例

假设我们正在构建某种监控或信息采集系统。该系统从不同来源获取各种类型的值，并可能从中推导出某种用于指示问题的状态。例如，空闲内存总量应当高于某个阈值，而 ID 为 `0` 的用户应当始终名为 `"root"`。

出于管理需要，我们可能在顶层希望使用类型擦除（type erasure）。但同时，我们还需要针对特定类型的数据源提供特定（且可由用户配置）的评估逻辑（例如针对数值类型的阈值和范围）。而且由于这些值的来源多种多样，我们可能会选择以闭包的形式提供数据源，调用闭包即可返回一个值。又因为我们很可能是从操作系统获取这些值的，所以我们很可能面临可能失败的操作。

因此，我们可能会定下如下类型和 trait 来处理具体的值：

```rust
use std::fmt::Display;

struct Value<G: FnMut() -> Result<T, Error>, S: Fn(&T) -> Status, T: Display> {
    value: Option<T>,
    getter: G,
    status: S,
}

impl<G: FnMut() -> Result<T, Error>, S: Fn(&T) -> Status, T: Display> Value<G, S, T> {
    pub fn update(&mut self) -> Result<(), Error> {
        (self.getter)().map(|v| self.value = Some(v))
    }

    pub fn value(&self) -> Option<&T> {
        self.value.as_ref()
    }

    pub fn status(&self) -> Option<Status> {
        self.value().map(&self.status)
    }
}

// ...

enum Status {
    // ...
}

struct Error {
    // ...
}
```

采用这些类型时，我们至少需要在好几处重复书写 `G` 的 trait 约束。代码的可读性会随之下降，部分原因在于 getter 返回的是一个 `Result`。为“getter”引入一个专门的约束，可以获得更具表达力的约束，并消除其中一个类型参数：

```rust
# use std::fmt::Display;
trait Getter {
    type Output: Display;

    fn get_value(&mut self) -> Result<Self::Output, Error>;
}

impl<F: FnMut() -> Result<T, Error>, T: Display> Getter for F {
    type Output = T;

    fn get_value(&mut self) -> Result<Self::Output, Error> {
        self()
    }
}

struct Value<G: Getter, S: Fn(&G::Output) -> Status> {
    value: Option<G::Output>,
    getter: G,
    status: S,
}

// ...
# enum Status {}
# struct Error;
```

## 优点

引入新的 trait 有助于简化类型约束，尤其是通过消除类型参数。为新 trait 起一个好名字也会让约束更具表达力。作为一个抽象，新 trait 本身也带来了更多可能性，包括：

- 可以为额外的专用类型实现这个新 trait（例如表示某种标识的类型），同时还可以实现 `Default` 等其他有用的 trait；
- 可以提供额外的方法，只要它们能够为所有相关类型实现。

## 缺点

引入像 trait 这样的新项意味着我们需要为它找到合适的名称和放置位置。这也意味着原始功能的用户需要多了解一个项[^read-docs]。根据呈现方式的不同，用户可能无法一眼看出在上面的示例中可以直接将一个简单的闭包用作 `Getter`。

[^fn-traits]: 即 `Fn`、`FnOnce` 和 `FnMut`

[^read-docs]: 也就是说他们可能需要阅读更多文档
