# 栈上动态分发（On-Stack Dynamic Dispatch）

## 描述

我们可以对多个值进行动态分发，不过为此需要声明多个变量来绑定不同类型的对象。为了按需延长生命周期，我们可以使用延迟条件初始化，如下所示：

## 示例

```rust
use std::io;
use std::fs;

# fn main() -> Result<(), Box<dyn std::error::Error>> {
# let arg = "-";

// We need to describe the type to get dynamic dispatch.
let readable: &mut dyn io::Read = if arg == "-" {
    &mut io::stdin()
} else {
    &mut fs::File::open(arg)?
};

// Read from `readable` here.

# Ok(())
# }
```

## 动机

Rust 默认对代码进行单态化（monomorphise）。这意味着编译器会为每种使用的类型生成一份代码副本并分别优化。虽然这能让热路径上的代码运行得非常快，但也会在对性能不敏感的地方造成代码膨胀，从而增加编译时间和缓存占用。

幸运的是，Rust 允许我们使用动态分发，只是需要显式声明。

## 优点

我们不需要在堆上分配任何内存，不需要初始化后续不会用到的值，也不需要将后续整段代码单态化以同时支持 `File` 和 `Stdin`。

## 缺点

在 Rust 1.79.0 之前，这段代码需要两个带有延迟初始化的 `let` 绑定，与基于 `Box` 的版本相比显得更为繁琐：

```rust,ignore
// We still need to ascribe the type for dynamic dispatch.
let readable: Box<dyn io::Read> = if arg == "-" {
    Box::new(io::stdin())
} else {
    Box::new(fs::File::open(arg)?)
};
// Read from `readable` here.
```

幸运的是，这个缺点现在已经不复存在了。太棒了！

## 讨论

自 Rust 1.79.0 起，编译器会自动将 `&` 或 `&mut` 中临时值的生命周期在函数作用域内尽可能延长。

这意味着我们可以直接在这里使用 `&mut` 值，而不必担心要先把内容放进某个 `let` 绑定中（在该改进之前，为了实现延迟初始化必须这样做）。

每个值依然有自己的存放位置（即使只是临时位置），编译器知晓每个值的大小，并且每个被借用的值的生命周期都长于从它借出的所有引用。

## 另请参阅

- [析构函数中的收尾清理](dtor-finally.md)和 [RAII 守卫](../patterns/behavioural/RAII.md)同样能受益于对生命周期的精细控制。
- 对于按条件填充的（可变）引用 `Option<&T>`，可以直接初始化一个 `Option<T>`，然后调用其 [`.as_ref()`] 方法来获取可选引用。

[`.as_ref()`]: https://doc.rust-lang.org/std/option/enum.Option.html#method.as_ref
