# 必要条件


<a id="c-stable"></a>
## 稳定 crate 的公共依赖必须也是稳定的（C-STABLE）

如果一个 crate 的所有公共依赖并非都是稳定的，那么该 crate 本身就不能标记为稳定（>=1.0.0）。

公共依赖是指当前 crate 在其公共 API 中使用了其中类型的那些 crate。

```rust
pub fn do_my_thing(arg: other_crate::TheirThing) { /* ... */ }
```

除非 `other_crate` 也是稳定的，否则包含此函数的 crate 就不能成为稳定版本。

务必小心，因为公共依赖可能会在意想不到的地方悄然渗入。

```rust
pub struct Error {
    private: ErrorImpl,
}

enum ErrorImpl {
    Io(io::Error),
    // Should be okay even if other_crate isn't
    // stable, because ErrorImpl is private.
    Dep(other_crate::Error),
}

// Oh no! This puts other_crate into the public API
// of the current crate.
impl From<other_crate::Error> for Error {
    fn from(err: other_crate::Error) -> Self {
        Error { private: ErrorImpl::Dep(err) }
    }
}
```


<a id="c-permissive"></a>
## Crate 及其依赖使用宽松许可证（C-PERMISSIVE）

Rust 项目产出的软件采用双许可证授权，可在 [MIT] 或 [Apache 2.0] 许可证中任选其一。对于希望与 Rust 生态保持最大兼容性的 crate，建议按照此处所述的方式采用相同的授权方案。下文也会介绍其他选项。

本 API 指南不对 Rust 的许可证做详细解释，但 [Rust FAQ] 中有少量说明。本指南关注的是与 Rust 的互操作性问题，并不全面涵盖所有许可证选项。

[MIT]: https://github.com/rust-lang/rust/blob/master/LICENSE-MIT
[Apache 2.0]: https://github.com/rust-lang/rust/blob/master/LICENSE-APACHE
[Rust FAQ]: https://github.com/dtolnay/rust-faq#why-a-dual-mitasl2-license

要将 Rust 许可证应用于你的项目，请在 `Cargo.toml` 中按如下方式定义 `license` 字段：

```toml
[package]
name = "..."
version = "..."
authors = ["..."]
license = "MIT OR Apache-2.0"
```

然后在仓库根目录中添加 `LICENSE-APACHE` 和 `LICENSE-MIT` 两个文件，包含对应许可证的正文（例如，你可以从 choosealicense.com 获取 [Apache-2.0](https://choosealicense.com/licenses/apache-2.0/) 和 [MIT](https://choosealicense.com/licenses/mit/) 的文本）。

并在 `README.md` 末尾附近添加如下内容：

```
## License

Licensed under either of

 * Apache License, Version 2.0
   ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
 * MIT license
   ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

## Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.
```

除了 MIT/Apache-2.0 双许可证之外，Rust crate 作者常用的另一种授权方式是使用单一宽松许可证，例如 MIT 或 BSD。这种许可方案也与 Rust 完全兼容，因为它只施加了与 Rust 的 MIT 许可证同等的最小限制。

对于希望与 Rust 保持完美许可证兼容性的 crate，不建议仅选择 Apache 许可证。虽然 Apache 许可证是一种宽松许可证，但它施加了超出 MIT 和 BSD 许可证的限制，在某些场景下可能会阻碍或阻止其使用，因此仅采用 Apache 许可证的软件无法在大多数 Rust 运行时栈可以应用的某些场景中使用。

一个 crate 所依赖的许可证会影响该 crate 本身的分发限制，因此采用宽松许可证的 crate 通常也应当只依赖采用宽松许可证的 crate。
