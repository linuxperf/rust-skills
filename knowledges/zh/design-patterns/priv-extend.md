# 使用 `#[non_exhaustive]` 与私有字段实现可扩展性

## 描述

在少数场景下，库作者可能希望在不破坏向后兼容性的前提下，向公开结构体添加新的公开字段，或向枚举添加新的变体。

Rust 为此问题提供了两种解决方案：

- 在 `struct`、`enum` 和 `enum` 变体上使用 `#[non_exhaustive]`。关于 `#[non_exhaustive]` 所有适用位置的详尽文档，请参阅[官方文档](https://doc.rust-lang.org/reference/attributes/type_system.html#the-non_exhaustive-attribute)。

- 可以向结构体添加一个私有字段，以防止它被直接实例化或完整模式匹配（参见“替代方案”）。

## 示例

```rust
mod a {
    // Public struct.
    #[non_exhaustive]
    pub struct S {
        pub foo: i32,
    }

    #[non_exhaustive]
    pub enum AdmitMoreVariants {
        VariantA,
        VariantB,
        #[non_exhaustive]
        VariantC {
            a: String,
        },
    }
}

fn print_matched_variants(s: a::S) {
    // Because S is `#[non_exhaustive]`, it cannot be named here and
    // we must use `..` in the pattern.
    let a::S { foo: _, .. } = s;

    let some_enum = a::AdmitMoreVariants::VariantA;
    match some_enum {
        a::AdmitMoreVariants::VariantA => println!("it's an A"),
        a::AdmitMoreVariants::VariantB => println!("it's a b"),

        // .. required because this variant is non-exhaustive as well
        a::AdmitMoreVariants::VariantC { a, .. } => println!("it's a c"),

        // The wildcard match is required because more variants may be
        // added in the future
        _ => println!("it's a new variant"),
    }
}
```

## 替代方案：为结构体使用`私有字段`

`#[non_exhaustive]` 仅跨 crate 边界生效。在同一个 crate 内部，可以使用私有字段的方法。

向结构体添加字段在很大程度上是向后兼容的变更。然而，如果调用方使用模式来解构结构体实例，他们可能会列出结构体中的所有字段，此时添加新字段就会破坏该模式。如果调用方只列出部分字段并在模式中使用 `..`，那么添加新字段就是向后兼容的。将结构体的至少一个字段设为私有会强制调用方使用后一种模式形式，从而确保结构体面向未来。

这种方法的缺点是，你可能需要向结构体添加一个原本并不需要的字段。你可以使用 `()` 类型以避免任何运行时开销，并在字段名前加上 `_` 以避免未使用字段的警告。

```rust
pub struct S {
    pub a: i32,
    // Because `b` is private, you cannot match on `S` without using `..` and `S`
    //  cannot be directly instantiated or matched against
    _b: (),
}
```

## 讨论

在 `struct` 上，使用 `#[non_exhaustive]` 允许以向后兼容的方式添加额外字段。即使所有字段都是公开的，它也会阻止调用方直接使用结构体字面量构造器。这可能会很有用，但也值得权衡：你是否*希望*调用方在新增字段时收到编译器错误，而不是在毫无察觉的情况下静默忽略它。

`#[non_exhaustive]` 也可以应用于枚举变体。带有 `#[non_exhaustive]` 的变体表现方式与 `#[non_exhaustive]` 结构体相同。

请审慎、克制地使用该特性：在添加字段或变体时递增主版本号往往是更好的选择。当你对某个可能与你的库不同步变化的外部资源进行建模时，`#[non_exhaustive]` 可能是合适的，但它并不是一个通用工具。

### 缺点

`#[non_exhaustive]` 会显著降低代码的人体工程学体验，尤其是在迫使调用方处理未知枚举变体时。只有当必须在**不**递增主版本号的情况下支持此类演进时，才应当使用它。

当对 `enum` 应用 `#[non_exhaustive]` 时，它会强制调用方处理通配符分支。如果在这种情况下没有合理的操作可执行，这可能会导致别扭的代码，以及仅在极其罕见情况下才会执行的代码路径。如果调用方在这种场景下选择调用 `panic!()`，那么原本在编译期暴露这个错误可能会更好。事实上，`#[non_exhaustive]` 迫使调用方去处理“其他某种情况”，而在这类场景下很少有真正合理的应对方式。

## 另请参阅

- [为枚举和结构体引入 #[non_exhaustive] 属性的 RFC](https://github.com/rust-lang/rfcs/blob/master/text/2008-non-exhaustive.md)