# `#![deny(warnings)]`

## 描述

一位初衷良好的 crate 作者希望确保自己的代码在构建时没有任何警告，于是他们在 crate 根文件中添加了如下属性：

## 示例

```rust
#![deny(warnings)]

// All is well.
```

## 优点

写法简短，而且只要有任何问题就会立即中止构建。

## 缺点

禁止编译器在存在警告的情况下完成构建，意味着 crate 作者主动放弃了 Rust 引以为傲的稳定性保障。有时，新特性或旧的不良特性需要改变既有的做法，因此编译器会先引入 `warn` 级别的 lint，给予一定的宽限期，之后再将其升级为 `deny`。

例如，曾发现同一个类型可以拥有两个包含同名方法的 `impl`。这被认为是一个糟糕的设计，但为了实现平滑过渡，引入了 `overlapping-inherent-impls` lint，在未来版本将其变为硬性错误之前，先向遇到此情况的用户发出警告。

此外，有时某些 API 会被标记为弃用（deprecated），因此原本不会产生警告的用法也会开始发出警告。

所有这些因素叠加在一起，都会导致每当有所变动时构建就有可能中断。

此外，提供额外 lint 的 crate（例如 [rust-clippy]）在移除该属性之前也将无法使用。这一点可以通过 [--cap-lints] 来缓解。`--cap-lints=warn` 命令行参数会将所有 `deny` 级别的 lint 错误降级为警告。

## 替代方案

有两种方法可以解决这个问题：第一，将构建配置与代码解耦；第二，在代码中显式指定需要 deny 的 lint。

以下命令行会在构建时将所有警告设为 `deny`：

`RUSTFLAGS="-D warnings" cargo build`

任何开发者个人都可以这样做（或者在 Travis 等 CI 工具中配置，但请记住一旦有变动这可能会导致构建失败），而无需修改代码。

或者，我们也可以在代码中显式指定希望 `deny` 的 lint。以下是一份（希望）可以安全 deny 的警告类 lint 列表（截至 rustc 1.48.0）：

```rust,ignore
#![deny(
    bad_style,
    const_err,
    dead_code,
    improper_ctypes,
    non_shorthand_field_patterns,
    no_mangle_generic_items,
    overflowing_literals,
    path_statements,
    patterns_in_fns_without_body,
    private_in_public,
    unconditional_recursion,
    unused,
    unused_allocation,
    unused_comparisons,
    unused_parens,
    while_true
)]
```

此外，将以下默认为 `allow` 的 lint 设为 `deny` 也是个不错的主意：

```rust,ignore
#![deny(
    missing_debug_implementations,
    missing_docs,
    trivial_casts,
    trivial_numeric_casts,
    unused_extern_crates,
    unused_import_braces,
    unused_qualifications,
    unused_results
)]
```

有些人可能还希望把 `missing-copy-implementations` 加入列表。

请注意，我们特意没有添加 `deprecated` lint，因为未来几乎肯定会出现更多被弃用的 API。

## 另请参阅

- [所有 clippy lint 汇总](https://rust-lang.github.io/rust-clippy/master)
- [deprecate 属性][deprecate attribute]文档
- 运行 `rustc -W help` 查看当前系统上的 lint 列表，也可以运行 `rustc --help` 查看通用选项列表
- [rust-clippy] 是一组用于编写更优质 Rust 代码的 lint 集合

[rust-clippy]: https://github.com/rust-lang/rust-clippy
[deprecate attribute]: https://doc.rust-lang.org/reference/attributes.html#deprecation
[--cap-lints]: https://doc.rust-lang.org/rustc/lints/levels.html#capping-lints
