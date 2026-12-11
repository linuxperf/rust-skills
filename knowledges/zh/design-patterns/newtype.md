# 新类型（Newtype）

如果在某些场景下，我们希望某个类型的行为与另一个类型相似，或者希望在编译期强制约束某些行为，而仅使用类型别名（type alias）又远远不够，该怎么办？

例如，出于安全考虑（如密码），我们希望为 `String` 创建一个自定义的 `Display` 实现。

针对这类场景，我们可以使用 `Newtype` 模式来提供**类型安全**和**封装**。

## 描述

使用仅包含单个字段的元组 struct，为某个类型创建一个不透明的包装器。这会创建一个全新的类型，而不是指向原有类型的别名（`type` 项）。

## 示例

```rust
use std::fmt::Display;

// Create Newtype Password to override the Display trait for String
struct Password(String);

impl Display for Password {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "****************")
    }
}

fn main() {
    let unsecured_password: String = "ThisIsMyPassword".to_string();
    let secured_password: Password = Password(unsecured_password.clone());
    println!("unsecured_password: {unsecured_password}");
    println!("secured_password: {secured_password}");
}
```

```shell
unsecured_password: ThisIsMyPassword
secured_password: ****************
```

## 动机

使用 newtype 的主要动机是抽象。它允许你在类型之间共享实现细节，同时精确地控制对外接口。通过使用 newtype 而不是将底层实现类型作为 API 的一部分直接暴露出去，你可以在保持向后兼容的前提下更改底层实现。

newtype 还可用于区分单位，例如包装 `f64` 以得到可区分的 `Miles` 和 `Kilometres`。

## 优点

被包装类型与包装类型在类型上并不兼容（与使用 `type` 不同），因此 newtype 的使用者永远不会“混淆”这两者。

newtype 是一种零成本抽象——没有任何运行时开销。

可见性系统确保了使用者无法直接访问被包装类型（前提是字段为私有，而默认就是私有的）。

## 缺点

newtype 的缺点（尤其是与类型别名相比）在于没有专门的语言特性支持。这意味着可能会产生*大量*样板代码：对于想要暴露的每一个底层类型方法，你都需要编写一个“透传（pass through）”方法；对于希望包装类型同时实现的每一个 trait，你也需要手动编写对应的 impl。

## 讨论

newtype 在 Rust 代码中非常常见。抽象和表示单位是最常见的用途，但也可以出于其他原因使用它：

- 限制功能（减少暴露的函数或实现的 trait），
- 让原本具有复制语义（copy semantics）的类型具备移动语义（move semantics），
- 通过提供更具体的类型来进行抽象，从而隐藏内部类型，例如：

```rust,ignore
pub struct Foo(Bar<T1, T2>);
```

在这里，`Bar` 可能是某个公开的泛型类型，而 `T1` 和 `T2` 是某些内部类型。模块的使用者不应该知道我们是通过 `Bar` 来实现 `Foo` 的，而我们真正隐藏的是类型 `T1` 和 `T2`，以及它们与 `Bar` 的配合方式。

## 参见

- [《The Rust Programming Language》中的高级类型](https://doc.rust-lang.org/book/ch19-04-advanced-types.html?highlight=newtype#using-the-newtype-pattern-for-type-safety-and-abstraction)
- [Haskell 中的 Newtype](https://wiki.haskell.org/Newtype)
- [类型别名](https://doc.rust-lang.org/stable/book/ch19-04-advanced-types.html#creating-type-synonyms-with-type-aliases)
- [derive_more](https://crates.io/crates/derive_more)，一个用于在 newtype 上派生许多内置 trait 的 crate。
- [Rust 中的 Newtype 模式（The Newtype Pattern In Rust）](https://web.archive.org/web/20230519162111/https://www.worthe-it.co.za/blog/2020-10-31-newtype-pattern-in-rust.html)
