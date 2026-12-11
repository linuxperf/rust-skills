# 使用 `format!` 拼接字符串

## 描述

我们可以使用可变 `String` 上的 `push` 和 `push_str` 方法，或者使用它的 `+` 运算符来构建字符串。然而，使用 `format!` 通常更加方便，尤其是在字面量字符串和非字面量字符串混合拼接的场景下。

## 示例

```rust
fn say_hello(name: &str) -> String {
    // We could construct the result string manually.
    // let mut result = "Hello ".to_owned();
    // result.push_str(name);
    // result.push('!');
    // result

    // But using format! is better.
    format!("Hello {name}!")
}
```

## 优点

使用 `format!` 通常是拼接字符串最简洁且可读性最高的方式。

## 缺点

它通常不是拼接字符串效率最高的方式——对可变字符串连续执行一系列 `push` 操作通常性能最好（尤其是在已经提前预分配好预期容量的情况下）。
