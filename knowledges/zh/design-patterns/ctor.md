# 构造函数

## 描述

Rust 在语言层面上并没有构造函数这一语法结构。取而代之的惯例是使用[关联函数][associated function] `new` 来创建对象：

````rust
/// Time in seconds.
///
/// # Example
///
/// ```
/// let s = Second::new(42);
/// assert_eq!(42, s.value());
/// ```
pub struct Second {
    value: u64,
}

impl Second {
    // Constructs a new instance of [`Second`].
    // Note this is an associated function - no self.
    pub fn new(value: u64) -> Self {
        Self { value }
    }

    /// Returns the value in seconds.
    pub fn value(&self) -> u64 {
        self.value
    }
}
````

## 默认构造函数

Rust 通过 [`Default`][std-default] trait 支持默认构造函数：

````rust
/// Time in seconds.
///
/// # Example
///
/// ```
/// let s = Second::default();
/// assert_eq!(0, s.value());
/// ```
pub struct Second {
    value: u64,
}

impl Second {
    /// Returns the value in seconds.
    pub fn value(&self) -> u64 {
        self.value
    }
}

impl Default for Second {
    fn default() -> Self {
        Self { value: 0 }
    }
}
````

如果所有字段的类型都实现了 `Default`（就像 `Second` 这样），也可以直接派生（derive）`Default`：

````rust
/// Time in seconds.
///
/// # Example
///
/// ```
/// let s = Second::default();
/// assert_eq!(0, s.value());
/// ```
#[derive(Default)]
pub struct Second {
    value: u64,
}

impl Second {
    /// Returns the value in seconds.
    pub fn value(&self) -> u64 {
        self.value
    }
}
````

**注意：** 让类型同时实现 `Default` 和无参的 `new` 构造函数是非常常见且符合预期的做法。`new` 是 Rust 中的构造函数惯例，用户会期望它存在；因此，如果基本构造函数不接收任何参数是合理的，就应该提供它，即使它在功能上与 `default` 完全一致。

**提示：** 实现或派生 `Default` 的优势在于，你的类型现在可以用在任何需要 `Default` 实现的地方，其中最突出的就是[标准库中的各种 `*or_default` 函数][std-or-default]。

## 另见

- [Default 惯用法](default.md)，对 `Default` trait 有更深入的介绍。

- [建造者模式](../patterns/creational/builder.md)，用于存在多种配置选项时的对象构造。

- [API Guidelines/C-COMMON-TRAITS][API Guidelines/C-COMMON-TRAITS]，关于同时实现 `Default` 和 `new` 的指南。

[associated function]: https://doc.rust-lang.org/stable/book/ch05-03-method-syntax.html#associated-functions
[std-default]: https://doc.rust-lang.org/stable/std/default/trait.Default.html
[std-or-default]: https://doc.rust-lang.org/stable/std/?search=or_default
[API Guidelines/C-COMMON-TRAITS]: https://rust-lang.github.io/api-guidelines/interoperability.html#types-eagerly-implement-common-traits-c-common-traits
