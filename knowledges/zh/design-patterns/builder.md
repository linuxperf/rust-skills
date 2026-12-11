# 建造者模式（Builder）

## 描述

通过调用构建器辅助对象来构造目标对象。

## 示例

```rust
#[derive(Debug, PartialEq)]
pub struct Foo {
    // Lots of complicated fields.
    bar: String,
}

impl Foo {
    // This method will help users to discover the builder
    pub fn builder() -> FooBuilder {
        FooBuilder::default()
    }
}

#[derive(Default)]
pub struct FooBuilder {
    // Probably lots of optional fields.
    bar: String,
}

impl FooBuilder {
    pub fn new(/* ... */) -> FooBuilder {
        // Set the minimally required fields of Foo.
        FooBuilder {
            bar: String::from("X"),
        }
    }

    pub fn name(mut self, bar: String) -> FooBuilder {
        // Set the name on the builder itself, and return the builder by value.
        self.bar = bar;
        self
    }

    // If we can get away with not consuming the Builder here, that is an
    // advantage. It means we can use the FooBuilder as a template for constructing
    // many Foos.
    pub fn build(self) -> Foo {
        // Create a Foo from the FooBuilder, applying all settings in FooBuilder
        // to Foo.
        Foo { bar: self.bar }
    }
}

#[test]
fn builder_test() {
    let foo = Foo {
        bar: String::from("Y"),
    };
    let foo_from_builder: Foo = FooBuilder::new().name(String::from("Y")).build();
    assert_eq!(foo, foo_from_builder);
}
```

## 动机

当原本需要定义大量构造函数，或者构造过程本身带有副作用时，此模式非常有用。

## 优点

将用于构建的方法与其他方法分离开来。

防止构造函数数量泛滥。

既适用于单行链式初始化，也适用于更复杂的构造过程。

向目标 `struct` 添加新字段时，可以更新构建器以保持客户端代码的向后兼容性。

## 缺点

相比直接创建结构体对象或使用简单的构造函数，实现更为复杂。

## 讨论

这种模式在 Rust 中比在许多其他语言中更常见（甚至常用于较简单的对象），因为 Rust 不支持函数重载和默认参数值。由于同一个名称只能对应一个方法，在 Rust 中提供多个构造函数不像在 C++、Java 或其他语言中那样方便。

该模式还经常用于构建器对象本身就有独立用途、而不仅仅是作为构建器的场景。例如，[`std::process::Command`](https://doc.rust-lang.org/std/process/struct.Command.html) 就是 [`Child`](https://doc.rust-lang.org/std/process/struct.Child.html)（进程）的构建器。在这类情况下，通常不会采用 `T` 和 `TBuilder` 的命名模式。

上面的示例按值接收并返回构建器。在实际开发中，按可变引用接收并返回构建器往往更符合人体工程学（也更高效）。借用检查器能让这种方式自然地运作。这种做法的优点在于，既可以写出如下风格的代码：

```rust,ignore
let mut fb = FooBuilder::new();
fb.a();
fb.b();
let f = fb.build();
```

也可以继续使用 `FooBuilder::new().a().b().build()` 这样的链式调用风格。

## 另请参阅

- [风格指南中的描述](https://web.archive.org/web/20210104103100/https://doc.rust-lang.org/1.12.0/style/ownership/builders.html)
- [derive_builder](https://crates.io/crates/derive_builder)，一个用于自动实现此模式以避免样板代码的 crate。
- 当构造更简单时，请参阅[构造函数模式](../../idioms/ctor.md)。
- [建造者模式（维基百科）](https://en.wikipedia.org/wiki/Builder_pattern)
- [复杂值的构造](https://web.archive.org/web/20210104103000/https://rust-lang.github.io/api-guidelines/type-safety.html#c-builder)
