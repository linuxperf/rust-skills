# 命名规范


<a id="c-case"></a>
## 大小写风格遵循 RFC 430（C-CASE）

Rust 的基本命名约定在 [RFC 430] 中有所描述。

总体而言，Rust 倾向于对“类型级”构造（类型和 trait）使用 `UpperCamelCase`，对“值级”构造使用 `snake_case`。更具体地说：

| 项目 | 约定 |
| ---- | ---------- |
| Crate | [尚未明确](https://github.com/rust-lang/api-guidelines/issues/29) |
| 模块（Module） | `snake_case` |
| 类型（Type） | `UpperCamelCase` |
| Trait | `UpperCamelCase` |
| 枚举变体（Enum variant） | `UpperCamelCase` |
| 函数（Function） | `snake_case` |
| 方法（Method） | `snake_case` |
| 通用构造函数 | `new` 或 `with_more_details` |
| 转换构造函数 | `from_some_other_type` |
| 宏（Macro） | `snake_case!` |
| 局部变量 | `snake_case` |
| 静态变量（Static） | `SCREAMING_SNAKE_CASE` |
| 常量（Constant） | `SCREAMING_SNAKE_CASE` |
| 类型参数 | 简洁的 `UpperCamelCase`，通常为单个大写字母：`T` |
| 生命周期（Lifetime） | 简短的 `lowercase`，通常为单个字母：`'a`、`'de`、`'src` |
| Feature | [尚未明确](https://github.com/rust-lang/api-guidelines/issues/101)，但参见 [C-FEATURE] |

在 `UpperCamelCase` 中，首字母缩略词和复合词的缩写应视为一个单词：应使用 `Uuid` 而非 `UUID`，使用 `Usize` 而非 `USize`，使用 `Stdin` 而非 `StdIn`。在 `snake_case` 中，首字母缩略词和缩写全部小写：`is_xid_start`。

在 `snake_case` 或 `SCREAMING_SNAKE_CASE` 中，除非是最后一个“单词”，否则一个“单词”绝不应仅由单个字母组成。因此，应写为 `btree_map` 而非 `b_tree_map`，但应写为 `PI_2` 而非 `PI2`。

Crate 名称不应使用 `-rs` 或 `-rust` 作为后缀或前缀。每个 crate 都是用 Rust 写的！不断提醒用户这一点毫无意义。

[RFC 430]: https://github.com/rust-lang/rfcs/blob/master/text/0430-finalizing-naming-conventions.md
[C-FEATURE]: #c-feature

### 标准库中的示例

整个标准库都是示例。这条准则应该很容易遵守！


<a id="c-conv"></a>
## 临时转换方法遵循 `as_`、`to_`、`into_` 约定（C-CONV）

类型转换应以方法的形式提供，其名称前缀遵循以下规则：

| 前缀 | 开销 | 所有权 |
| ------ | ---- | --------- |
| `as_` | 零开销 | 借用 -\> 借用 |
| `to_` | 开销较大 | 借用 -\> 借用<br>借用 -\> 拥有（非 `Copy` 类型）<br>拥有 -\> 拥有（`Copy` 类型） |
| `into_` | 不定 | 拥有 -\> 拥有（非 `Copy` 类型） |

例如：

- [`str::as_bytes()`] 将 `str` 视为 UTF-8 字节切片的视图，这是零开销的。输入是借用的 `&str`，输出是借用的 `&[u8]`。
- [`Path::to_str`] 会对操作系统路径的字节执行开销较大的 UTF-8 检查。输入和输出都是借用的。将其命名为 `as_str` 是不正确的，因为该方法在运行时存在不可忽略的开销。
- [`str::to_lowercase()`] 生成符合 Unicode 规范的 `str` 小写等价形式，这涉及遍历字符串中的字符并可能需要分配内存。输入是借用的 `&str`，输出是拥有的 `String`。
- [`f64::to_radians()`] 将浮点数从角度转换为弧度。输入是 `f64`。由于 `f64` 的复制开销极低，没有必要传入引用 `&f64`。而将该方法命名为 `into_radians` 会造成误导，因为输入并未被消耗。
- [`String::into_bytes()`] 提取 `String` 底层的 `Vec<u8>`，这是零开销的。它获取 `String` 的所有权并返回拥有的 `Vec<u8>`。
- [`BufReader::into_inner()`] 获取带缓冲读取器的所有权并提取底层的读取器，这是零开销的。缓冲区中的数据会被丢弃。
- [`BufWriter::into_inner()`] 获取带缓冲写入器的所有权并提取底层的写入器，这可能需要对缓冲数据进行一次潜在开销较大的刷新（flush）。

[`str::as_bytes()`]: https://doc.rust-lang.org/std/primitive.str.html#method.as_bytes
[`Path::to_str`]: https://doc.rust-lang.org/std/path/struct.Path.html#method.to_str
[`str::to_lowercase()`]: https://doc.rust-lang.org/std/primitive.str.html#method.to_lowercase
[`f64::to_radians()`]: https://doc.rust-lang.org/std/primitive.f64.html#method.to_radians
[`String::into_bytes()`]: https://doc.rust-lang.org/std/string/struct.String.html#method.into_bytes
[`BufReader::into_inner()`]: https://doc.rust-lang.org/std/io/struct.BufReader.html#method.into_inner
[`BufWriter::into_inner()`]: https://doc.rust-lang.org/std/io/struct.BufWriter.html#method.into_inner

以 `as_` 和 `into_` 为前缀的转换通常会*降低抽象层级*，要么暴露底层表示的视图（`as`），要么将数据解构为其底层表示（`into`）。相反，以 `to_` 为前缀的转换通常保持在相同的抽象层级，但会执行一定的工作，将数据从一种表示转换为另一种表示。

当一个类型包装了单个值以赋予其更高层级的语义时，应通过 `into_inner()` 方法提供对被包装值的访问。这适用于提供缓冲功能的包装器（如 [`BufReader`]）、编解码器（如 [`GzDecoder`]）、原子访问（如 [`AtomicBool`]）或任何具有类似语义的类型。

[`BufReader`]: https://doc.rust-lang.org/std/io/struct.BufReader.html#method.into_inner
[`GzDecoder`]: https://docs.rs/flate2/0.2.19/flate2/read/struct.GzDecoder.html#method.into_inner
[`AtomicBool`]: https://doc.rust-lang.org/std/sync/atomic/struct.AtomicBool.html#method.into_inner

如果转换方法名称中的 `mut` 限定词是返回类型的一部分，则它应当按照在类型中出现的顺序排列。例如，[`Vec::as_mut_slice`] 返回一个可变切片（`mut slice`），名副其实。这种命名优于 `as_slice_mut`。

[`Vec::as_mut_slice`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.as_mut_slice

```rust
// Return type is a mut slice.
fn as_mut_slice(&mut self) -> &mut [T];
```

##### 标准库中的更多示例

- [`Result::as_ref`](https://doc.rust-lang.org/std/result/enum.Result.html#method.as_ref)
- [`RefCell::as_ptr`](https://doc.rust-lang.org/std/cell/struct.RefCell.html#method.as_ptr)
- [`slice::to_vec`](https://doc.rust-lang.org/std/primitive.slice.html#method.to_vec)
- [`Option::into_iter`](https://doc.rust-lang.org/std/option/enum.Option.html#method.into_iter)


<a id="c-getter"></a>
## Getter 名称遵循 Rust 约定（C-GETTER）

除少数例外情况外，Rust 代码中的 getter 不使用 `get_` 前缀。

```rust
pub struct S {
    first: First,
    second: Second,
}

impl S {
    // Not get_first.
    pub fn first(&self) -> &First {
        &self.first
    }

    // Not get_first_mut, get_mut_first, or mut_first.
    pub fn first_mut(&mut self) -> &mut First {
        &mut self.first
    }
}
```

仅当存在唯一且显而易见的、可以合理通过 getter 获取的内容时，才使用 `get` 命名。例如，[`Cell::get`] 用于访问 `Cell` 中的内容。

[`Cell::get`]: https://doc.rust-lang.org/std/cell/struct.Cell.html#method.get

对于需要执行运行时校验（如边界检查）的 getter，可以考虑添加不安全的 `_unchecked` 变体。它们通常具有以下签名：

```rust
fn get(&self, index: K) -> Option<&V>;
fn get_mut(&mut self, index: K) -> Option<&mut V>;
unsafe fn get_unchecked(&self, index: K) -> &V;
unsafe fn get_unchecked_mut(&mut self, index: K) -> &mut V;
```

Getter 与转换方法（[C-CONV](#c-conv)）之间的区别可能比较微妙，并不总是界限分明。例如，[`TempDir::path`] 可以理解为获取临时目录文件系统路径的 getter，而 [`TempDir::into_path`] 则是一个转换方法，它将删除临时目录的责任移交给调用者。既然 `path` 是 getter，将其命名为 `get_path` 或 `as_path` 就是不正确的。

[`TempDir::path`]: https://docs.rs/tempdir/0.3.5/tempdir/struct.TempDir.html#method.path
[`TempDir::into_path`]: https://docs.rs/tempdir/0.3.5/tempdir/struct.TempDir.html#method.into_path

### 标准库中的示例

- [`std::io::Cursor::get_mut`](https://doc.rust-lang.org/std/io/struct.Cursor.html#method.get_mut)
- [`std::pin::Pin::get_mut`](https://doc.rust-lang.org/std/pin/struct.Pin.html#method.get_mut)
- [`std::sync::PoisonError::get_mut`](https://doc.rust-lang.org/std/sync/struct.PoisonError.html#method.get_mut)
- [`std::sync::atomic::AtomicBool::get_mut`](https://doc.rust-lang.org/std/sync/atomic/struct.AtomicBool.html#method.get_mut)
- [`std::collections::hash_map::OccupiedEntry::get_mut`](https://doc.rust-lang.org/std/collections/hash_map/struct.OccupiedEntry.html#method.get_mut)
- [`<[T]>::get_unchecked`](https://doc.rust-lang.org/std/primitive.slice.html#method.get_unchecked)


<a id="c-iter"></a>
## 集合上产生迭代器的方法遵循 `iter`、`iter_mut`、`into_iter` 约定（C-ITER）

依据 [RFC 199]。

对于元素类型为 `U` 的容器，迭代器方法应命名为：

```rust
fn iter(&self) -> Iter             // Iter implements Iterator<Item = &U>
fn iter_mut(&mut self) -> IterMut  // IterMut implements Iterator<Item = &mut U>
fn into_iter(self) -> IntoIter     // IntoIter implements Iterator<Item = U>
```

这条准则适用于概念上属于同质集合的数据结构。举个反例，`str` 类型是保证为有效 UTF-8 的字节切片。这在概念上比同质集合更加细致，因此它并没有提供 `iter`/`iter_mut`/`into_iter` 这一组迭代器方法，而是提供了 [`str::bytes`] 用于按字节迭代，以及 [`str::chars`] 用于按字符迭代。

[`str::bytes`]: https://doc.rust-lang.org/std/primitive.str.html#method.bytes
[`str::chars`]: https://doc.rust-lang.org/std/primitive.str.html#method.chars

这条准则仅适用于方法，不适用于自由函数。例如，`url` crate 中的 [`percent_encode`] 函数返回一个遍历百分号编码字符串片段的迭代器。在这种情况下，使用 `iter`/`iter_mut`/`into_iter` 约定并不会带来任何清晰度上的提升。

[`percent_encode`]: https://docs.rs/url/1.4.0/url/percent_encoding/fn.percent_encode.html
[RFC 199]: https://github.com/rust-lang/rfcs/blob/master/text/0199-ownership-variants.md

### 标准库中的示例

- [`Vec::iter`](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.iter)
- [`Vec::iter_mut`](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.iter_mut)
- [`Vec::into_iter`](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.into_iter)
- [`BTreeMap::iter`](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html#method.iter)
- [`BTreeMap::iter_mut`](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html#method.iter_mut)


<a id="c-iter-ty"></a>
## 迭代器类型名称与产生它们的方法匹配（C-ITER-TY）

名为 `into_iter()` 的方法应当返回名为 `IntoIter` 的类型，其他返回迭代器的方法同理。

这条准则主要适用于方法，但对自由函数通常也同样合理。例如，`url` crate 中的 [`percent_encode`] 函数返回的迭代器类型名为 [`PercentEncode`][PercentEncode-type]。

[PercentEncode-type]: https://docs.rs/url/1.4.0/url/percent_encoding/struct.PercentEncode.html

当这些类型名称带有其所属模块前缀时最为清晰，例如 [`vec::IntoIter`]。

[`vec::IntoIter`]: https://doc.rust-lang.org/std/vec/struct.IntoIter.html

### 标准库中的示例

* [`Vec::iter`] 返回 [`Iter`][slice::Iter]
* [`Vec::iter_mut`] 返回 [`IterMut`][slice::IterMut]
* [`Vec::into_iter`] 返回 [`IntoIter`][vec::IntoIter]
* [`BTreeMap::keys`] 返回 [`Keys`][btree_map::Keys]
* [`BTreeMap::values`] 返回 [`Values`][btree_map::Values]

[`Vec::iter`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.iter
[slice::Iter]: https://doc.rust-lang.org/std/slice/struct.Iter.html
[`Vec::iter_mut`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.iter_mut
[slice::IterMut]: https://doc.rust-lang.org/std/slice/struct.IterMut.html
[`Vec::into_iter`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.into_iter
[vec::IntoIter]: https://doc.rust-lang.org/std/vec/struct.IntoIter.html
[`BTreeMap::keys`]: https://doc.rust-lang.org/std/collections/struct.BTreeMap.html#method.keys
[btree_map::Keys]: https://doc.rust-lang.org/std/collections/btree_map/struct.Keys.html
[`BTreeMap::values`]: https://doc.rust-lang.org/std/collections/struct.BTreeMap.html#method.values
[btree_map::Values]: https://doc.rust-lang.org/std/collections/btree_map/struct.Values.html


<a id="c-feature"></a>
## Feature 名称不包含无意义的占位词（C-FEATURE）

不要在 [Cargo feature] 的名称中包含毫无意义的词，例如 `use-abc` 或 `with-abc`。直接将该 feature 命名为 `abc` 即可。

[Cargo feature]: http://doc.crates.io/manifest.html#the-features-section

这种情况最常见于对 Rust 标准库具有可选依赖的 crate。标准且正确的做法是：

```toml
# In Cargo.toml

[features]
default = ["std"]
std = []
```

```rust
// In lib.rs
#![no_std]

#[cfg(feature = "std")]
extern crate std;
```

不要将这个 feature 命名为 `use-std`、`with-std` 或任何除 `std` 之外的创意名称。这种命名约定与 Cargo 为可选依赖推断出的隐式 feature 名称保持一致。考虑一个对 Serde 和 Rust 标准库都有可选依赖的 crate `x`：

```toml
[package]
name = "x"
version = "0.1.0"

[features]
std = ["serde/std"]

[dependencies]
serde = { version = "1.0", optional = true }
```

当我们依赖 `x` 时，可以通过 `features = ["serde"]` 启用可选的 Serde 依赖。同样地，我们可以通过 `features = ["std"]` 启用可选的标准库依赖。Cargo 为该可选依赖推断出的隐式 feature 名称是 `serde`，而不是 `use-serde` 或 `with-serde`，因此我们希望显式 feature 也保持一致的命名风格。

此外需要注意，Cargo 要求 feature 是可叠加的（additive），因此像 `no-abc` 这样采用否定命名的 feature 几乎从来都不是正确的做法。


<a id="c-word-order"></a>
## 名称使用一致的词序（C-WORD-ORDER）

以下是标准库中的一些错误类型：

- [`JoinPathsError`](https://doc.rust-lang.org/std/env/struct.JoinPathsError.html)
- [`ParseBoolError`](https://doc.rust-lang.org/std/str/struct.ParseBoolError.html)
- [`ParseCharError`](https://doc.rust-lang.org/std/char/struct.ParseCharError.html)
- [`ParseFloatError`](https://doc.rust-lang.org/std/num/struct.ParseFloatError.html)
- [`ParseIntError`](https://doc.rust-lang.org/std/num/struct.ParseIntError.html)
- [`RecvTimeoutError`](https://doc.rust-lang.org/std/sync/mpsc/enum.RecvTimeoutError.html)
- [`StripPrefixError`](https://doc.rust-lang.org/std/path/struct.StripPrefixError.html)

这些名称都采用了“动词-宾语-Error”的词序。如果我们要添加一个表示地址解析失败的错误类型，为保持一致性，应当按“动词-宾语-Error”的词序将其命名为 `ParseAddrError`，而不是 `AddrParseError`。

具体选择哪一种词序并不重要，但要注意在 crate 内部保持一致，并与标准库中的类似功能保持一致。
