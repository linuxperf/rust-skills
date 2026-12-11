# 优先使用小巧的 crate

## 描述

优先使用专注做好一件事的小巧 crate。

Cargo 和 crates.io 让引入第三方库变得非常容易，远比 C 或 C++ 等语言轻松得多。此外，由于 crates.io 上的包在发布后无法被修改或删除，当前能够正常构建的项目在未来也应该能继续正常构建。我们应当充分利用这套工具链，使用更小、粒度更细的依赖。

## 优点

- 小巧的 crate 更容易理解，并有助于编写更模块化的代码。
- crate 便于在项目之间复用代码。例如，`url` crate 最初是作为 Servo 浏览器引擎的一部分开发的，但后来在项目之外也得到了广泛使用。
- 由于 Rust 的编译单元是 crate，将项目拆分为多个 crate 可以让更多代码并行编译。

## 缺点

- 当项目同时依赖同一个 crate 的多个冲突版本时，可能会导致“依赖地狱（dependency hell）”。例如，`url` crate 同时存在 1.0 和 0.5 版本。由于 `url:1.0` 中的 `Url` 与 `url:0.5` 中的 `Url` 是不同的类型，使用 `url:0.5` 的 HTTP 客户端将无法接受来自使用 `url:1.0` 的网页爬虫的 `Url` 值。
- crates.io 上的包未经人工筛选审核。某个 crate 可能编写质量不佳、文档毫无帮助，甚至本身就是恶意的。
- 两个小 crate 的优化程度可能不如一个大 crate，因为编译器默认不会执行链接时优化（LTO）。

## 示例

[`url`](https://crates.io/crates/url) crate 提供了处理 URL 的工具。

[`num_cpus`](https://crates.io/crates/num_cpus) crate 提供了查询机器 CPU 数量的函数。

[`ref_slice`](https://crates.io/crates/ref_slice) crate 提供了将 `&T` 转换为 `&[T]` 的函数。（历史示例）

## 参见

- [crates.io：Rust 社区 crate 托管平台](https://crates.io/)
