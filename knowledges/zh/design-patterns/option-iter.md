# 迭代 `Option`

## 描述

`Option` 可以被视为一个包含零个或一个元素的容器。具体而言，它实现了 `IntoIterator` trait，因此可以用于需要此类类型的泛型代码中。

## 示例

由于 `Option` 实现了 `IntoIterator`，它可以作为参数传递给 [`.extend()`](https://doc.rust-lang.org/std/iter/trait.Extend.html#tymethod.extend)：

```rust
let turing = Some("Turing");
let mut logicians = vec!["Curry", "Kleene", "Markov"];

logicians.extend(turing);

// equivalent to
if let Some(turing_inner) = turing {
    logicians.push(turing_inner);
}
```

如果你需要将一个 `Option` 拼接到现有迭代器的末尾，可以将其传递给 [`.chain()`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.chain)：

```rust
let turing = Some("Turing");
let logicians = vec!["Curry", "Kleene", "Markov"];

for logician in logicians.iter().chain(turing.iter()) {
    println!("{logician} is a logician");
}
```

请注意，如果 `Option` 始终为 `Some`，那么更符合习惯的做法是对该元素改用 [`std::iter::once`](https://doc.rust-lang.org/std/iter/fn.once.html)。

此外，由于 `Option` 实现了 `IntoIterator`，也可以使用 `for` 循环对其进行迭代。这等价于使用 `if let Some(..)` 进行匹配，且在大多数情况下你应该优先使用后者。

## 另见

- [`std::iter::once`](https://doc.rust-lang.org/std/iter/fn.once.html) 是一个恰好产生一个元素的迭代器。它是 `Some(foo).into_iter()` 更具可读性的替代方案。

- [`Iterator::filter_map`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.filter_map) 是 [`Iterator::map`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.map) 的一个版本，专门用于返回 `Option` 的映射函数。

- [`ref_slice`](https://crates.io/crates/ref_slice) crate 提供了将 `Option` 转换为零元素或单元素切片的函数。

- [`Option<T>` 的文档](https://doc.rust-lang.org/std/option/enum.Option.html)
