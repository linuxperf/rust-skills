# 互操作性


<a id="c-common-traits"></a>
## 类型应积极实现常见 trait（C-COMMON-TRAITS）

Rust 的 trait 系统不允许*孤儿实现（orphans）*：大致来说，每个 `impl` 都必须位于定义该 trait 的 crate 中，或位于定义该实现类型的 crate 中。因此，定义新类型的 crate 应当积极实现所有适用的常见 trait。

为了理解原因，考虑以下情况：

* crate `std` 定义了 trait `Display`。
* crate `url` 定义了类型 `Url`，但没有实现 `Display`。
* crate `webapp` 同时导入了 `std` 和 `url`。

`webapp` 无法为 `Url` 添加 `Display` 实现，因为它既没有定义前者，也没有定义后者。（注意：newtype 模式可以提供一种高效但不方便的变通方案。）

来自 `std` 的最重要常见 trait 包括：

- [`Copy`](https://doc.rust-lang.org/std/marker/trait.Copy.html)
- [`Clone`](https://doc.rust-lang.org/std/clone/trait.Clone.html)
- [`Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html)
- [`PartialEq`](https://doc.rust-lang.org/std/cmp/trait.PartialEq.html)
- [`Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html)
- [`PartialOrd`](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html)
- [`Hash`](https://doc.rust-lang.org/std/hash/trait.Hash.html)
- [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html)
- [`Display`](https://doc.rust-lang.org/std/fmt/trait.Display.html)
- [`Default`](https://doc.rust-lang.org/std/default/trait.Default.html)

请注意，类型同时实现 `Default` 并提供一个无参的 `new` 构造函数是很常见且符合预期的。`new` 是 Rust 中的构造函数惯例，用户会期望它的存在；因此，如果基础构造函数不接受任何参数是合理的，就应该提供它，即使它在功能上与 `default` 完全相同。


<a id="c-conv-traits"></a>
## 类型转换使用标准 trait `From`、`AsRef`、`AsMut`（C-CONV-TRAITS）

在合理的情况下，应当实现以下转换 trait：

- [`From`](https://doc.rust-lang.org/std/convert/trait.From.html)
- [`TryFrom`](https://doc.rust-lang.org/std/convert/trait.TryFrom.html)
- [`AsRef`](https://doc.rust-lang.org/std/convert/trait.AsRef.html)
- [`AsMut`](https://doc.rust-lang.org/std/convert/trait.AsMut.html)

绝不应直接实现以下转换 trait：

- [`Into`](https://doc.rust-lang.org/std/convert/trait.Into.html)
- [`TryInto`](https://doc.rust-lang.org/std/convert/trait.TryInto.html)

这些 trait 基于 `From` 和 `TryFrom` 提供了泛型覆盖实现（blanket impl）。应当改为实现 `From` 和 `TryFrom`。

### 标准库示例

- `u32` 实现了 `From<u16>`，因为较小的整数总能转换为较大的整数。
- `u16` *没有*实现 `From<u32>`，因为如果整数过大，该转换可能无法进行。
- `u16` 实现了 `TryFrom<u32>`，如果整数过大而无法放入 `u16`，则返回错误。
- [`IpAddr`] 实现了 [`From<Ipv6Addr>`]，[`IpAddr`] 是一种可以同时表示 v4 和 v6 IP 地址的类型。

[`From<Ipv6Addr>`]: https://doc.rust-lang.org/std/net/struct.Ipv6Addr.html
[`IpAddr`]: https://doc.rust-lang.org/std/net/enum.IpAddr.html


<a id="c-collect"></a>
## 集合实现 `FromIterator` 和 `Extend`（C-COLLECT）

[`FromIterator`] 和 [`Extend`] 使集合能够方便地与以下迭代器方法配合使用：

[`FromIterator`]: https://doc.rust-lang.org/std/iter/trait.FromIterator.html
[`Extend`]: https://doc.rust-lang.org/std/iter/trait.Extend.html

- [`Iterator::collect`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.collect)
- [`Iterator::partition`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.partition)
- [`Iterator::unzip`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.unzip)

`FromIterator` 用于从迭代器中的元素创建一个新集合，而 `Extend` 用于将迭代器中的元素添加到现有集合中。

### 标准库示例

- [`Vec<T>`] 同时实现了 `FromIterator<T>` 和 `Extend<T>`。

[`Vec<T>`]: https://doc.rust-lang.org/std/vec/struct.Vec.html


<a id="c-serde"></a>
## 数据结构实现 Serde 的 `Serialize` 和 `Deserialize`（C-SERDE）

充当数据结构角色的类型应当实现 [`Serialize`] 和 [`Deserialize`]。

[`Serialize`]: https://docs.serde.rs/serde/trait.Serialize.html
[`Deserialize`]: https://docs.serde.rs/serde/trait.Deserialize.html

在明确属于数据结构的类型与明确不属于数据结构的类型之间存在一个连续谱，中间有灰色地带。[`LinkedHashMap`] 和 [`IpAddr`] 是数据结构：有人希望从 JSON 文件中读取 `LinkedHashMap` 或 `IpAddr`，或者通过 IPC 将其发送到另一个进程，这是完全合理的。[`LittleEndian`] 则不是数据结构：它是 `byteorder` crate 用于在编译期针对特定字节序进行优化的标记类型，实际上 `LittleEndian` 的实例在运行时永远不可能存在。以上都是界限清晰的例子；如有需要，可以在 #rust 或 #serde IRC 频道中讨论并评估更模糊的情况。

[`LinkedHashMap`]: https://docs.rs/linked-hash-map/0.4.2/linked_hash_map/struct.LinkedHashMap.html
[`IpAddr`]: https://doc.rust-lang.org/std/net/enum.IpAddr.html
[`LittleEndian`]: https://docs.rs/byteorder/1.0.0/byteorder/enum.LittleEndian.html

如果一个 crate 本身并不因其他原因依赖 Serde，它可能希望将 Serde 的实现置于一个 Cargo cfg 特性开关之后。这样，下游库只有在需要这些实现时才需要承担编译 Serde 的开销。

为了与其他基于 Serde 的库保持一致，该 Cargo cfg 的名称应当简单地命名为 `"serde"`。不要使用其他名称，例如 `"serde_impls"` 或 `"serde_serialization"`。

不使用 derive 时的标准实现如下所示：

```toml
[dependencies]
serde = { version = "1.0", optional = true }
```

```rust
pub struct T { /* ... */ }

#[cfg(feature = "serde")]
impl Serialize for T { /* ... */ }

#[cfg(feature = "serde")]
impl<'de> Deserialize<'de> for T { /* ... */ }
```

使用 derive 时如下所示：

```toml
[dependencies]
serde = { version = "1.0", optional = true, features = ["derive"] }
```

```rust
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct T { /* ... */ }
```


<a id="c-send-sync"></a>
## 类型在可能的情况下实现 `Send` 和 `Sync`（C-SEND-SYNC）

当编译器判定合适时，会自动实现 [`Send`] 和 [`Sync`]。

[`Send`]: https://doc.rust-lang.org/std/marker/trait.Send.html
[`Sync`]: https://doc.rust-lang.org/std/marker/trait.Sync.html

在操作裸指针（raw pointer）的类型中，务必警惕类型的 `Send` 和 `Sync` 状态是否准确反映了其线程安全特性。像下面这样的测试可以帮助捕获类型是否实现 `Send` 或 `Sync` 的意外回归。

```rust
#[test]
fn test_send() {
    fn assert_send<T: Send>() {}
    assert_send::<MyStrangeType>();
}

#[test]
fn test_sync() {
    fn assert_sync<T: Sync>() {}
    assert_sync::<MyStrangeType>();
}
```


<a id="c-good-err"></a>
## 错误类型应有意义且行为规范（C-GOOD-ERR）

错误类型是指你的 crate 中任何公共函数返回的 `Result<T, E>` 里所使用的类型 `E`。错误类型应当始终实现 [`std::error::Error`] trait，这是 [`error-chain`] 等错误处理库对不同错误类型进行抽象的机制，同时也允许该错误作为另一个错误的 [`source()`]。

[`std::error::Error`]: https://doc.rust-lang.org/std/error/trait.Error.html
[`error-chain`]: https://docs.rs/error-chain
[`source()`]: https://doc.rust-lang.org/std/error/trait.Error.html#method.source

此外，错误类型应当实现 [`Send`] 和 [`Sync`] trait。未实现 `Send` 的错误无法从通过 [`thread::spawn`] 运行的线程中返回。未实现 `Sync` 的错误无法使用 [`Arc`] 在线程间传递。这些都是多线程应用程序中基本错误处理的常见要求。

[`Send`]: https://doc.rust-lang.org/std/marker/trait.Send.html
[`Sync`]: https://doc.rust-lang.org/std/marker/trait.Sync.html
[`thread::spawn`]: https://doc.rust-lang.org/std/thread/fn.spawn.html
[`Arc`]: https://doc.rust-lang.org/std/sync/struct.Arc.html

`Send` 和 `Sync` 对于使用 [`std::io::Error::new`] 将自定义错误包装成 IO 错误也很重要，因为该函数要求 `Error + Send + Sync` 的 trait 约束。

[`std::io::Error::new`]: https://doc.rust-lang.org/std/io/struct.Error.html#method.new

在返回 Error trait 对象的函数中（例如 [`reqwest::Error::get_ref`]），需要特别注意本准则。通常 `Error + Send + Sync + 'static` 对调用者最为有用。加上 `'static` 可以使该 trait 对象能够与 [`Error::downcast_ref`] 一起使用。

[`reqwest::Error::get_ref`]: https://docs.rs/reqwest/0.7.2/reqwest/struct.Error.html#method.get_ref
[`Error::downcast_ref`]: https://doc.rust-lang.org/std/error/trait.Error.html#method.downcast_ref-2

永远不要使用 `()` 作为错误类型，即使该错误没有任何有用的附加信息需要携带。

- `()` 没有实现 `Error`，因此无法与 `error-chain` 等错误处理库一起使用。
- `()` 没有实现 `Display`，因此如果用户希望因该错误而中止，就不得不自己编写错误消息。
- 对于决定对错误调用 `unwrap()` 的用户来说，`()` 的 `Debug` 表示毫无帮助。
- 下游库为其错误类型实现 `From<()>` 在语义上毫无意义，因此作为错误类型的 `()` 无法与 `?` 运算符配合使用。

相反，应当定义一个特定于你的 crate 或单个函数的有意义的错误类型，并提供合适的 `Error` 和 `Display` 实现。如果该错误没有有用的信息需要携带，可以将其实现为单元结构体（unit struct）。

```rust
use std::error::Error;
use std::fmt::Display;

// Instead of this...
fn do_the_thing() -> Result<Wow, ()>

// Prefer this...
fn do_the_thing() -> Result<Wow, DoError>

#[derive(Debug)]
struct DoError;

impl Display for DoError { /* ... */ }
impl Error for DoError { /* ... */ }
```

错误类型的 `Display` 表示所给出的错误消息应当全部小写、不带末尾标点符号，并且通常要简洁明了。

不应当实现 [`Error::description()`]。该方法已被弃用，用户应当始终使用 `Display` 而不是 `description()` 来打印错误。

[`Error::description()`]: https://doc.rust-lang.org/std/error/trait.Error.html#tymethod.description

### 标准库示例

- 从字符串解析布尔值失败时会返回 [`ParseBoolError`]。

[`ParseBoolError`]: https://doc.rust-lang.org/std/str/struct.ParseBoolError.html

### 错误消息示例

- "unexpected end of file"
- "provided string was not \`true\` or \`false\`"
- "invalid IP address syntax"
- "second time provided was later than self"
- "invalid UTF-8 sequence of {} bytes from index {}"
- "environment variable was not valid unicode: {:?}"


<a id="c-num-fmt"></a>
## 二进制数值类型提供 `Hex`、`Octal`、`Binary` 格式化（C-NUM-FMT）

- [`std::fmt::UpperHex`](https://doc.rust-lang.org/std/fmt/trait.UpperHex.html)
- [`std::fmt::LowerHex`](https://doc.rust-lang.org/std/fmt/trait.LowerHex.html)
- [`std::fmt::Octal`](https://doc.rust-lang.org/std/fmt/trait.Octal.html)
- [`std::fmt::Binary`](https://doc.rust-lang.org/std/fmt/trait.Binary.html)

这些 trait 控制类型在 `{:X}`、`{:x}`、`{:o}` 和 `{:b}` 格式说明符下的表示形式。

对于任何你可能会对其执行位运算（如 `|` 或 `&`）的数值类型，都应实现这些 trait。这对位标志（bitflag）类型尤为适用。而像 `struct Nanoseconds(u64)` 这样的数量类型通常不需要实现它们。

<a id="c-rw-value"></a>
## 泛型读写函数按值接收 `R: Read` 和 `W: Write`（C-RW-VALUE）

标准库包含以下两个实现：

```rust
impl<'a, R: Read + ?Sized> Read for &'a mut R { /* ... */ }

impl<'a, W: Write + ?Sized> Write for &'a mut W { /* ... */ }
```

这意味着，任何按值接收泛型参数 `R: Read` 或 `W: Write` 的函数，在需要时都可以传入可变引用来调用。

在这类函数的文档中，请简短提醒用户可以传入可变引用。Rust 新手经常会在此处遇到困难：他们可能打开了一个文件，想从中读取多份数据，但读取单份数据的函数按值消费了 reader，于是他们不知所措。解决办法就是利用上述实现，传入 `&mut f` 而不是 `f` 作为 reader 参数。

### 示例

- [`flate2::read::GzDecoder::new`]
- [`flate2::write::GzEncoder::new`]
- [`serde_json::from_reader`]
- [`serde_json::to_writer`]

[`flate2::read::GzDecoder::new`]: https://docs.rs/flate2/0.2/flate2/read/struct.GzDecoder.html#method.new
[`flate2::write::GzEncoder::new`]: https://docs.rs/flate2/0.2/flate2/write/struct.GzEncoder.html#method.new
[`serde_json::from_reader`]: https://docs.serde.rs/serde_json/fn.from_reader.html
[`serde_json::to_writer`]: https://docs.serde.rs/serde_json/fn.to_writer.html
