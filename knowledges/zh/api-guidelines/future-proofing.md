# 面向未来（Future proofing）


<a id="c-sealed"></a>
## 封闭 trait（Sealed trait）防止下游实现（C-SEALED）

有些 trait 只打算在定义它们的 crate 内部实现。在这种情况下，我们可以使用封闭 trait（sealed trait）模式，保留以非破坏性方式修改该 trait 的能力。

```rust
/// This trait is sealed and cannot be implemented for types outside this crate.
pub trait TheTrait: private::Sealed {
    // Zero or more methods that the user is allowed to call.
    fn ...();

    // Zero or more private methods, not allowed for user to call.
    #[doc(hidden)]
    fn ...();
}

// Implement for some types.
impl TheTrait for usize {
    /* ... */
}

mod private {
    pub trait Sealed {}

    // Implement for those same types, but no others.
    impl Sealed for usize {}
}
```

下游 crate 无法命名这个空的私有超 trait `Sealed`，因此我们可以确保 `Sealed`（以及随之而来的 `TheTrait`）的实现只存在于当前 crate 中。这样我们就可以在非破坏性版本中自由地向 `TheTrait` 添加方法，尽管对于未封闭的 trait 而言这通常属于破坏性变更。此外，我们还可以自由修改未公开文档化的方法的签名。

请注意，在封闭 trait 中移除公开方法或更改公开方法的签名仍然是破坏性变更。

为了避免用户因尝试实现该 trait 而受挫，应当在 rustdoc 中注明该 trait 是封闭的，不应在当前 crate 之外实现。

### 示例

- [`serde_json::value::Index`](https://docs.serde.rs/serde_json/value/trait.Index.html)
- [`byteorder::ByteOrder`](https://docs.rs/byteorder/1.1.0/byteorder/trait.ByteOrder.html)


<a id="c-struct-private"></a>
## 结构体使用私有字段（C-STRUCT-PRIVATE）

将字段设为公开是一项很强的承诺：它固定了类型的内部表示选择，_并且_ 使该类型无法对字段内容进行任何验证或维护任何不变量，因为调用方可以随意修改它。

公开字段最适合 C 风格的 `struct` 类型：复合的、被动的数据结构。否则，请考虑改为提供 getter/setter 方法并隐藏字段。


<a id="c-newtype-hide"></a>
## 使用 Newtype 封装实现细节（C-NEWTYPE-HIDE）

newtype 可以用于隐藏内部表示细节，同时向调用方做出精确的承诺。

例如，考虑一个返回复合迭代器类型的函数 `my_transform`。

```rust
use std::iter::{Enumerate, Skip};

pub fn my_transform<I: Iterator>(input: I) -> Enumerate<Skip<I>> {
    input.skip(3).enumerate()
}
```

我们希望向调用方隐藏这个具体类型，使调用方看到的返回类型大致为 `Iterator<Item = (usize, T)>`。我们可以使用 newtype 模式来实现这一点：

```rust
use std::iter::{Enumerate, Skip};

pub struct MyTransformResult<I>(Enumerate<Skip<I>>);

impl<I: Iterator> Iterator for MyTransformResult<I> {
    type Item = (usize, I::Item);

    fn next(&mut self) -> Option<Self::Item> {
        self.0.next()
    }
}

pub fn my_transform<I: Iterator>(input: I) -> MyTransformResult<I> {
    MyTransformResult(input.skip(3).enumerate())
}
```

除了简化签名之外，这种 newtype 用法还让我们可以向调用方做出更少的承诺。调用方不知道结果迭代器是_如何_构造或表示的，这意味着将来可以在不破坏调用方代码的情况下更改其内部表示。

Rust 1.26 还引入了 [`impl Trait`][] 特性，它比 newtype 模式更简洁，但也带来了一些额外的权衡，即使用 `impl Trait` 时你能表达的内容会受到限制。例如，返回一个实现了 `Debug`、`Clone` 或其他迭代器扩展 trait 某种组合的迭代器可能会比较棘手。总而言之，`impl Trait` 作为返回类型非常适合内部 API，甚至可能也适用于某些公开 API，但未必适用于所有情况。更多详情请参阅 Edition Guide 中的[“使用 `impl Trait` 轻松返回复杂类型”][impl-trait-2]一节。

[`impl Trait`]: https://github.com/rust-lang/rfcs/blob/master/text/1522-conservative-impl-trait.md
[impl-trait-2]: https://rust-lang.github.io/edition-guide/rust-2018/trait-system/impl-trait-for-returning-complex-types-with-ease.html

```rust
pub fn my_transform<I: Iterator>(input: I) -> impl Iterator<Item = (usize, I::Item)> {
    input.skip(3).enumerate()
}
```


<a id="c-struct-bounds"></a>
## 数据结构不重复声明可派生（derive）的 trait 约束（C-STRUCT-BOUNDS）

泛型数据结构不应使用可派生（derive）或本身不增加语义价值的 trait 约束。`derive` 属性中的每个 trait 都会展开为一个独立的 `impl` 块，该 `impl` 块仅适用于实现了该 trait 的泛型参数。

```rust
// Prefer this:
#[derive(Clone, Debug, PartialEq)]
struct Good<T> { /* ... */ }

// Over this:
#[derive(Clone, Debug, PartialEq)]
struct Bad<T: Clone + Debug + PartialEq> { /* ... */ }
```

在 `Bad` 上将已派生的 trait 重复作为约束是没有必要的，而且会带来向后兼容性隐患。为了说明这一点，考虑为上面示例中的结构体额外派生 `PartialOrd`：

```rust
// Non-breaking change:
#[derive(Clone, Debug, PartialEq, PartialOrd)]
struct Good<T> { /* ... */ }

// Breaking change:
#[derive(Clone, Debug, PartialEq, PartialOrd)]
struct Bad<T: Clone + Debug + PartialEq + PartialOrd> { /* ... */ }
```

一般来说，向数据结构添加 trait 约束属于破坏性变更，因为该数据结构的每个使用者都必须开始满足这个额外的约束。而使用 `derive` 属性派生更多标准库 trait 则不是破坏性变更。

以下 trait 绝不应作为数据结构的 trait 约束：

- `Clone`
- `PartialEq`
- `PartialOrd`
- `Debug`
- `Display`
- `Default`
- `Error`
- `Serialize`
- `Deserialize`
- `DeserializeOwned`

对于其他不可派生且结构体定义本身并不严格需要的 trait 约束（例如 `Read` 或 `Write`），存在一个灰色地带。它们可能会在类型定义中更清楚地传达类型的预期行为，但也会限制未来的可扩展性。在数据结构上包含具有语义价值的 trait 约束，其问题仍小于将可派生的 trait 作为约束。

### 例外情况

在以下三种例外情况下，结构体上必须带有 trait 约束：

1. 数据结构引用了该 trait 上的关联类型（associated type）。
1. 该约束是 `?Sized`。
1. 数据结构具有需要 trait 约束的 `Drop` 实现。Rust 目前要求 `Drop` 实现上的所有 trait 约束也都必须出现在数据结构定义上。

### 标准库示例

- [`std::borrow::Cow`] 引用了 `Borrow` trait 上的关联类型。
- [`std::boxed::Box`] 取消了隐式的 `Sized` 约束。
- [`std::io::BufWriter`] 在其 `Drop` 实现中需要 trait 约束。

[`std::borrow::Cow`]: https://doc.rust-lang.org/std/borrow/enum.Cow.html
[`std::boxed::Box`]: https://doc.rust-lang.org/std/boxed/struct.Box.html
[`std::io::BufWriter`]: https://doc.rust-lang.org/std/io/struct.BufWriter.html