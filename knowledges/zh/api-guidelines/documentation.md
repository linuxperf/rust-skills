# 文档


<a id="c-crate-doc"></a>
## Crate 级文档详尽且包含示例 (C-CRATE-DOC)

参见 [RFC 1687]。

[RFC 1687]: https://github.com/rust-lang/rfcs/pull/1687


<a id="c-example"></a>
## 所有项都有 rustdoc 示例 (C-EXAMPLE)

每个公开的模块、trait、struct、enum、函数、方法、宏以及类型定义都应该有一个演示其功能的示例。

这条指南应在合理范围内灵活运用。

指向另一个项上适用示例的链接可能就已经足够了。例如，如果恰好只有一个函数使用了某个特定类型，那么只在函数或类型其中之一上编写一个示例，并从另一处链接过去，可能是合适的做法。

示例的目的并不总是展示*如何使用*该项。可以预期读者已经了解如何调用函数、对 enum 进行匹配以及其他基础操作。相反，示例往往旨在展示*为什么有人会想要使用*该项。

```rust
// This would be a poor example of using clone(). It mechanically shows *how* to
// call clone(), but does nothing to show *why* somebody would want this.
fn main() {
    let hello = "hello";

    hello.clone();
}
```


<a id="c-question-mark"></a>
## 示例使用 `?`，而不是 `try!` 或 `unwrap` (C-QUESTION-MARK)

无论你是否愿意，用户常常会原封不动地复制示例代码。对错误调用 unwrap 应当是用户有意识做出的决定。

组织可能失败的示例代码的常见方式如下所示。以 `#` 开头的行在 `cargo test` 构建示例时会被编译，但不会出现在用户可见的 rustdoc 中。

```
/// ```rust
/// # use std::error::Error;
/// #
/// # fn main() -> Result<(), Box<dyn Error>> {
/// your;
/// example?;
/// code;
/// #
/// #     Ok(())
/// # }
/// ```
```


<a id="c-failure"></a>
## 函数文档包含错误、panic 和安全性说明 (C-FAILURE)

错误条件应当在“Errors”小节中说明。这也适用于 trait 方法——允许或预期会返回错误的 trait 方法应当在文档中包含“Errors”小节。

例如在标准库中，[`std::io::Read::read`] trait 方法的某些实现可能会返回错误。

[`std::io::Read::read`]: https://doc.rust-lang.org/std/io/trait.Read.html#tymethod.read

```
/// Pull some bytes from this source into the specified buffer, returning
/// how many bytes were read.
///
/// ... lots more info ...
///
/// # Errors
///
/// If this function encounters any form of I/O or other error, an error
/// variant will be returned. If an error is returned then it must be
/// guaranteed that no bytes were read.
```

panic 条件应当在“Panics”小节中说明。这也适用于 trait 方法——允许或预期会 panic 的 trait 方法应当在文档中包含“Panics”小节。

在标准库中，[`Vec::insert`] 方法可能会 panic。

[`Vec::insert`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.insert

```
/// Inserts an element at position `index` within the vector, shifting all
/// elements after it to the right.
///
/// # Panics
///
/// Panics if `index` is out of bounds.
```

没有必要记录所有能想到的 panic 情况，尤其是当 panic 发生在调用者提供的逻辑中时。例如，在下面的代码中记录 `Display` 的 panic 就显得过于繁琐了。但如果有疑问，宁可多记录一些 panic 情况。

```rust
/// # Panics
///
/// This function panics if `T`'s implementation of `Display` panics.
pub fn print<T: Display>(t: T) {
    println!("{}", t.to_string());
}
```

`unsafe` 函数应当在文档中包含“Safety”小节，说明调用者为了正确使用该函数而必须维护的所有不变量。

不安全的 [`std::ptr::read`] 对调用者有如下要求。

[`std::ptr::read`]: https://doc.rust-lang.org/std/ptr/fn.read.html

```
/// Reads the value from `src` without moving it. This leaves the
/// memory in `src` unchanged.
///
/// # Safety
///
/// Beyond accepting a raw pointer, this is unsafe because it semantically
/// moves the value out of `src` without preventing further usage of `src`.
/// If `T` is not `Copy`, then care must be taken to ensure that the value at
/// `src` is not used before the data is overwritten again (e.g. with `write`,
/// `zero_memory`, or `copy_memory`). Note that `*src = foo` counts as a use
/// because it will attempt to drop the value previously at `*src`.
///
/// The pointer must be aligned; use `read_unaligned` if that is not the case.
```


<a id="c-link"></a>
## 正文包含指向相关内容的超链接 (C-LINK)

常规链接可以使用常见的 Markdown 语法 `[text](url)` 内联添加。指向其他类型的链接可以通过将其标记为 ``[`text`]``，然后在文档字符串末尾新起一行使用 ``[`text`]: <target>`` 添加链接目标来实现，其中 `<target>` 的格式如下所述。

指向同一类型中方法的链接目标通常如下所示：

```md
[`serialize_struct`]: #method.serialize_struct
```

指向其他类型的链接目标通常如下所示：

```md
[`Deserialize`]: trait.Deserialize.html
```

链接目标也可以指向父模块或子模块：

```md
[`Value`]: ../enum.Value.html
[`DeserializeOwned`]: de/trait.DeserializeOwned.html
```

这条指南由 RFC 1574 在 [“Link all the things”]["Link all the things"] 标题下正式推荐。

["Link all the things"]: https://github.com/rust-lang/rfcs/blob/master/text/1574-more-api-documentation-conventions.md#link-all-the-things


<a id="c-metadata"></a>
## Cargo.toml 包含所有常见元数据 (C-METADATA)

`Cargo.toml` 的 `[package]` 部分应包含以下字段：

- `authors`
- `description`
- `license`
- `repository`
- `keywords`
- `categories`

此外，还有两个可选的元数据字段：

- `documentation`
- `homepage`

默认情况下，*crates.io* 会链接到 [*docs.rs*] 上该 crate 的文档。只有当文档托管在 *docs.rs* 以外的其他地方时（例如，因为该 crate 链接了一个在 *docs.rs* 构建环境中不可用的共享库），才需要设置 `documentation` 元数据。

[*docs.rs*]: https://docs.rs

只有当该 crate 除了源代码仓库或 API 文档之外还拥有独立网站时，才应设置 `homepage` 元数据。不要让 `homepage` 与 `documentation` 或 `repository` 的值重复。例如，serde 将 `homepage` 设置为 *https://serde.rs*，这是一个专门的网站。

<a id="c-relnotes"></a>
## 发布说明记录所有重要变更 (C-RELNOTES)

crate 的用户可以通过阅读发布说明（release notes）来了解每个已发布版本的变更摘要。发布说明的链接或发布说明本身，应当包含在 crate 级文档和/或 `Cargo.toml` 中链接的仓库里。

破坏性变更（如 [RFC 1105] 所定义）应当在发布说明中明确标出。

如果使用 Git 跟踪 crate 的源代码，发布到 *crates.io* 的每个版本都应该有一个对应的 tag 来标识发布的提交。对于非 Git 的版本控制工具，也应采用类似的流程。

```bash
# Tag the current commit
GIT_COMMITTER_DATE=$(git log -n1 --pretty=%aD) git tag -a -m "Release 0.3.0" 0.3.0
git push --tags
```

建议使用附注标签（annotated tags），因为只要存在任何附注标签，某些 Git 命令就会忽略轻量标签（unannotated tags）。

[RFC 1105]: https://github.com/rust-lang/rfcs/blob/master/text/1105-api-evolution.md

### 示例

- [Serde 1.0.0 发布说明](https://github.com/serde-rs/serde/releases/tag/v1.0.0)
- [Serde 0.9.8 发布说明](https://github.com/serde-rs/serde/releases/tag/v0.9.8)
- [Serde 0.9.0 发布说明](https://github.com/serde-rs/serde/releases/tag/v0.9.0)
- [Diesel 变更日志](https://github.com/diesel-rs/diesel/blob/master/CHANGELOG.md)


<a id="c-hidden"></a>
## Rustdoc 不展示无用的实现细节 (C-HIDDEN)

Rustdoc 应当包含用户充分使用该 crate 所需的一切信息，仅此而已。在正文中解释相关的实现细节是可以的，但它们不应该作为正式条目出现在文档中。

尤其要审慎选择哪些 impl 在 rustdoc 中可见——保留所有用户充分使用该 crate 所必需的 impl，但不展示多余的。在下面的代码中，`PublicError` 的 rustdoc 默认会显示 `From<PrivateError>` 这个 impl。我们选择用 `#[doc(hidden)]` 将其隐藏，因为用户的代码中永远不会出现 `PrivateError`，所以这个 impl 对他们来说毫无意义。

```rust
// This error type is returned to users.
pub struct PublicError { /* ... */ }

// This error type is returned by some private helper functions.
struct PrivateError { /* ... */ }

// Enable use of `?` operator.
#[doc(hidden)]
impl From<PrivateError> for PublicError {
    fn from(err: PrivateError) -> PublicError {
        /* ... */
    }
}
```

[`pub(crate)`] 是另一个将实现细节从公开 API 中移除的绝佳工具。它允许项在自身模块之外使用，但不能在同一个 crate 之外使用。

[`pub(crate)`]: https://github.com/rust-lang/rfcs/blob/master/text/1422-pub-restricted.md
