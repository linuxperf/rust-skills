# 使用 `mem::{take(_), replace(_)}` 在修改枚举时保留自有值

## 描述

假设我们有一个 `&mut MyEnum`，它（至少）包含两个变体：`A { name: String, x: u8 }` 和 `B { name: String }`。现在我们希望在 `x` 为零时将 `MyEnum::A` 变更为 `B`，同时保持 `MyEnum::B` 不变。

我们可以在不克隆 `name` 的情况下完成这一操作。

## 示例

```rust
use std::mem;

enum MyEnum {
    A { name: String, x: u8 },
    B { name: String },
}

fn a_to_b(e: &mut MyEnum) {
    if let MyEnum::A { name, x: 0 } = e {
        // This takes out our `name` and puts in an empty String instead
        // (note that empty strings don't allocate).
        // Then, construct the new enum variant (which will
        // be assigned to `*e`).
        *e = MyEnum::B {
            name: mem::take(name),
        }
    }
}
```

这种方法同样适用于包含更多变体的枚举：

```rust
use std::mem;

enum MultiVariateEnum {
    A { name: String },
    B { name: String },
    C,
    D,
}

fn swizzle(e: &mut MultiVariateEnum) {
    use MultiVariateEnum::*;
    *e = match e {
        // Ownership rules do not allow taking `name` by value, but we cannot
        // take the value out of a mutable reference, unless we replace it:
        A { name } => B {
            name: mem::take(name),
        },
        B { name } => A {
            name: mem::take(name),
        },
        C => D,
        D => C,
    }
}
```

## 动机

在使用枚举时，我们有时希望原地修改一个枚举值，例如将其转换为另一个变体。为了满足借用检查器的要求，这通常分两个阶段完成：第一阶段观察现有值并检查其内部字段以决定下一步操作；第二阶段则根据条件修改该值（如上例所示）。

借用检查器不允许我们直接将 `name` 从枚举中移出（因为原位置上必须留有*某个有效值*）。当然，我们可以对 `name` 调用 `.clone()` 并将克隆值放入 `MyEnum::B` 中，但这属于[为满足借用检查器而克隆](../anti_patterns/borrow_clone.md)这一反模式。无论如何，我们只需通过可变借用修改 `e`，就可以避免这次额外的内存分配。

`mem::take` 允许我们把值换出来，用其默认值填补原位置，并返回原先的值。对于 `String` 来说，默认值是一个空的 `String`，它不需要进行堆内存分配。这样一来，我们就以*拥有所有权的值*的形式拿到了原来的 `name`，然后可以将其包装进另一个枚举变体中。

**注意：**`mem::replace` 与此非常相似，但它允许我们显式指定要替换进去的值。与上述 `mem::take` 等价的写法是 `mem::replace(name, String::new())`。

不过请注意，如果我们操作的是 `Option` 并且想将其值替换为 `None`，那么 `Option` 自身的 `take()` 方法提供了更简洁且更符合 Rust 习惯的替代方案。

## 优点

完全没有内存分配！而且在做这件事时，你可能会感觉自己像印第安纳·琼斯一样。

## 缺点

这种写法会显得有点冗长。如果反复写错，可能会让你对借用检查器感到抓狂。编译器有时可能无法优化掉双重写入，从而导致性能略低于在非安全语言中的做法。

此外，你要取出的类型必须实现 [`Default` trait](./default.md)。不过，如果你处理的类型没有实现 `Default`，可以改用 `mem::replace`。

## 讨论

这个模式只在 Rust 中才有意义。在带垃圾回收（GC）的语言中，默认就是获取值的引用（由 GC 负责追踪引用）；而在 C 等其他底层语言中，只需直接对指针取别名，事后再修正即可。

然而在 Rust 中，我们必须多做一点工作。一个自有值只能有一个所有者，因此要将它取出来，就必须往原处放回别的东西——就像印第安纳·琼斯用沙袋替换圣像一样。

## 参见

这种模式在特定场景下消除了[为满足借用检查器而克隆](../anti_patterns/borrow_clone.md)这一反模式。
