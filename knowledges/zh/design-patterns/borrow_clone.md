# 为了通过借用检查器而使用克隆

## 描述

借用检查器通过确保以下两条规则之一成立来防止 Rust 用户编写不安全的代码：要么只存在一个可变引用，要么可以存在多个引用但它们全都是不可变引用。如果编写的代码不满足这些条件，而开发者通过克隆（clone）变量来消除编译器错误，就会出现这种反模式。

## 示例

```rust
// define any variable
let mut x = 5;

// Borrow `x` -- but clone it first
let y = &mut (x.clone());

// without the x.clone() two lines prior, this line would fail on compile as
// x has been borrowed
// thanks to x.clone(), x was never borrowed, and this line will run.
println!("{x}");

// perform some action on the borrow to prevent rust from optimizing this
//out of existence
*y += 1;
```

## 动机

对于初学者来说，使用这种模式来解决令人困惑的借用检查器问题尤其具有诱惑力。然而，这会带来严重的后果。调用 `.clone()` 会创建数据的一份副本。两者之间的任何修改都不会同步——就好像存在两个完全独立的变量一样。

不过也有特例——`Rc<T>` 就是为了智能地处理克隆而设计的。它在内部只管理一份数据。对 `Rc` 调用 `.clone()` 会生成一个新的 `Rc` 实例，它与源 `Rc` 指向同一份数据，同时增加引用计数。`Rc` 的线程安全版本 `Arc` 也是如此。

总的来说，克隆应当是有意为之的，并且要充分理解其后果。如果使用克隆只是为了让借用检查器的报错消失，那很可能是落入了这种反模式。

尽管 `.clone()` 往往意味着不良模式，但在某些情况下，**编写低效的代码也是可以接受的**，例如：

- 开发者刚刚开始学习所有权机制
- 代码对运行速度或内存占用没有严格限制（例如黑客松项目或原型开发）
- 满足借用检查器的要求非常复杂，而你更看重代码可读性而非性能

如果怀疑代码中存在不必要的克隆，在判断该克隆是否必要之前，应当充分理解 [Rust 程序设计语言（The Rust Book）中关于所有权的章节](https://doc.rust-lang.org/book/ownership.html)。

此外，请务必在项目中经常运行 `cargo clippy`，它能够检测出某些不需要调用 `.clone()` 的情况。

## 另见

- [使用 `mem::{take(_), replace(_)}` 在修改 enum 时保留拥有所有权的值](../idioms/mem-replace.md)
- [`Rc<T>` 文档（可智能处理 .clone()）](http://doc.rust-lang.org/std/rc/)
- [`Arc<T>` 文档（线程安全的引用计数指针）](https://doc.rust-lang.org/std/sync/struct.Arc.html)
- [Rust 中的所有权技巧](https://web.archive.org/web/20210120233744/https://xion.io/post/code/rust-borrowchk-tricks.html)
