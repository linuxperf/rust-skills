# `Deref` 多态

## 描述

滥用 `Deref` trait 来模拟 struct 之间的继承，从而复用方法。

## 示例

有时我们希望模拟 Java 等面向对象语言中常见的如下模式：

```java
class Foo {
    void m() { ... }
}

class Bar extends Foo {}

public static void main(String[] args) {
    Bar b = new Bar();
    b.m();
}
```

我们可以使用 `Deref` 多态反模式来实现这一点：

```rust
use std::ops::Deref;

struct Foo {}

impl Foo {
    fn m(&self) {
        //..
    }
}

struct Bar {
    f: Foo,
}

impl Deref for Bar {
    type Target = Foo;
    fn deref(&self) -> &Foo {
        &self.f
    }
}

fn main() {
    let b = Bar { f: Foo {} };
    b.m();
}
```

Rust 中没有 struct 继承。相反，我们使用组合并在 `Bar` 中包含一个 `Foo` 实例（由于该字段是一个值，它是内联存储的，因此如果存在字段，它们在内存中的布局会与 Java 版本相同——大概如此，如果你需要确切保证，应该使用 `#[repr(C)]`）。

为了使方法调用能够工作，我们为 `Bar` 实现 `Deref`，并将 `Foo` 作为目标类型（返回内嵌的 `Foo` 字段）。这意味着当我们对 `Bar` 解引用（例如使用 `*`）时，会得到一个 `Foo`。这相当奇怪：解引用通常是从指向 `T` 的引用得到 `T`，而在这里我们面对的是两个不相关的类型。然而，由于点运算符（`.`）会执行隐式解引用，这意味着方法调用在查找 `Bar` 上的方法的同时，也会查找 `Foo` 上的方法。

## 优点

你可以省去一点样板代码，例如：

```rust,ignore
impl Bar {
    fn m(&self) {
        self.f.m()
    }
}
```

## 缺点

最重要的一点是，这是一种令人意外的写法——未来阅读这段代码的程序员不会预料到会发生这种行为。这是因为我们在滥用 `Deref` trait，而不是按其设计意图（以及文档说明等）来使用它。同时也是因为这里的机制完全是隐式的。

这种模式并不会像 Java 或 C++ 中的继承那样在 `Foo` 和 `Bar` 之间引入子类型关系。此外，`Foo` 所实现的 trait 不会自动为 `Bar` 实现，因此这种模式与 trait 约束检查以及泛型编程配合得很差。

使用这种模式在 `self` 的语义上与大多数面向对象语言存在细微差别。在面向对象语言中，`self` 通常保持为指向子类的引用；而在这种模式下，它将是定义该方法的那个“类”。

最后，这种模式仅支持单继承，并且没有接口、基于类的私有性或其他与继承相关的特性概念。因此，对于习惯了 Java 继承等的程序员来说，它会带来令人困惑的细微差异。

## 讨论

目前没有单一的完美替代方案。根据具体情况，使用 trait 重新实现，或者手动编写门面（facade）方法将调用分发给 `Foo`，可能会更好。我们确实打算在 Rust 中添加类似这种用途的继承机制，但在进入稳定版 Rust 之前可能还需要一段时间。更多详情请参阅这些[博客](http://aturon.github.io/blog/2015/09/18/reuse/)[文章](http://smallcultfollowing.com/babysteps/blog/2015/10/08/virtual-structs-part-4-extended-enums-and-thin-traits/)以及这个 [RFC issue](https://github.com/rust-lang/rfcs/issues/349)。

`Deref` trait 是为实现自定义指针类型而设计的。其意图是将指向 `T` 的指针转换为 `T`，而不是在不同类型之间进行转换。遗憾的是，这一点没有（而且可能也无法）在 trait 定义层面加以强制约束。

Rust 试图在显式机制和隐式机制之间取得审慎的平衡，更倾向于类型之间的显式转换。点运算符中的自动解引用是一个人体工程学强烈倾向于隐式机制的例子，但其意图仅限于消除间接层级，而不是在任意类型之间进行转换。

## 另见

- [集合即智能指针惯用法](../idioms/deref.md)。
- 用于减少样板代码的委托 crate，例如 [delegate](https://crates.io/crates/delegate) 或 [ambassador](https://crates.io/crates/ambassador)
- [`Deref` trait 文档](https://doc.rust-lang.org/std/ops/trait.Deref.html)。
