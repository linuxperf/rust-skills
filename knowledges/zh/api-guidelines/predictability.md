# 可预测性（Predictability）


<a id="c-smart-ptr"></a>
## 智能指针不添加固有方法（C-SMART-PTR）

例如，这就是 [`Box::into_raw`] 函数采用当前定义方式的原因。

[`Box::into_raw`]: https://doc.rust-lang.org/std/boxed/struct.Box.html#method.into_raw

```rust
impl<T> Box<T> where T: ?Sized {
    fn into_raw(b: Box<T>) -> *mut T { /* ... */ }
}

let boxed_str: Box<str> = /* ... */;
let ptr = Box::into_raw(boxed_str);
```

如果改为将其定义为固有方法，在调用点就会令人困惑：被调用的方法究竟是 `Box<T>` 上的方法，还是 `T` 上的方法。

```rust
impl<T> Box<T> where T: ?Sized {
    // Do not do this.
    fn into_raw(self) -> *mut T { /* ... */ }
}

let boxed_str: Box<str> = /* ... */;

// This is a method on str accessed through the smart pointer Deref impl.
boxed_str.chars()

// This is a method on Box<str>...?
boxed_str.into_raw()
```


<a id="c-conv-specific"></a>
## 转换方法定义在涉及的最具体类型上（C-CONV-SPECIFIC）

拿不准时，优先选择 `to_`/`as_`/`into_` 而不是 `from_`，因为前者使用起来更符合人体工程学（并且可以与其他方法链式调用）。

在许多两种类型之间的转换中，其中一种类型明显更“具体”：它提供了另一种类型所不具备的额外不变量或语义解释。例如，[`str`] 比 `&[u8]` 更具体，因为它是经过 UTF-8 编码的字节序列。

[`str`]: https://doc.rust-lang.org/std/primitive.str.html

转换方法应该定义在所涉及的更具体的类型上。因此，`str` 同时提供了 [`as_bytes`] 方法和 [`from_utf8`] 构造函数，用于与 `&[u8]` 值之间相互转换。除了直观之外，这一约定还能避免用无穷无尽的转换方法去污染像 `&[u8]` 这样的具体类型。

[`as_bytes`]: https://doc.rust-lang.org/std/primitive.str.html#method.as_bytes
[`from_utf8`]: https://doc.rust-lang.org/std/str/fn.from_utf8.html


<a id="c-method"></a>
## 具有明确接收者的函数应定义为方法（C-METHOD）

对于任何明显与特定类型相关联的操作，优先采用

```rust
impl Foo {
    pub fn frob(&self, w: widget) { /* ... */ }
}
```

而不是

```rust
pub fn frob(foo: &Foo, w: widget) { /* ... */ }
```

方法相比自由函数有诸多优势：

* 使用时无需导入或加路径限定：只要有一个对应类型的值即可。
* 调用时会自动执行自动借用（包括可变借用）。
* 便于回答“我对类型为 `T` 的值能做什么”（尤其是查看 rustdoc 时）。
* 提供 `self` 语法，更加简洁，且往往能更清晰地表达所有权区分。


<a id="c-no-out"></a>
## 函数不接受输出参数（C-NO-OUT）

当需要返回多个 `Bar` 值时，优先采用

```rust
fn foo() -> (Bar, Bar)
```

而不是

```rust
fn foo(output: &mut Bar) -> Bar
```

元组和 struct 等复合返回类型会被高效编译，且不需要堆分配。如果一个函数需要返回多个值，应该通过这类类型返回。

主要例外情况：有时函数的目的就是修改调用方已经拥有的数据，例如为了复用缓冲区：

```rust
fn read(&mut self, buf: &mut [u8]) -> io::Result<usize>
```


<a id="c-overload"></a>
## 运算符重载应符合直觉、不令人意外（C-OVERLOAD）

通过实现 [`std::ops`] 中的 trait，可以为类型提供具有内置语法的运算符（`*`、`|` 等）。这些运算符带有很强的语义预期：只有在操作确实与乘法相似（并且满足预期的数学性质，例如结合律）时才实现 `Mul`，其他 trait 亦然。

[`std::ops`]: https://doc.rust-lang.org/std/ops/index.html#traits


<a id="c-deref"></a>
## 只有智能指针才实现 `Deref` 和 `DerefMut`（C-DEREF）

编译器在许多场景下会隐式使用 `Deref` 相关 trait，并且它们会与方法解析产生交互。相关规则是专门为智能指针设计的，因此这些 trait 应该只用于该目的。

### 标准库示例

- [`Box<T>`](https://doc.rust-lang.org/std/boxed/struct.Box.html)
- [`String`](https://doc.rust-lang.org/std/string/struct.String.html) 是指向 [`str`](https://doc.rust-lang.org/std/primitive.str.html) 的智能指针
- [`Rc<T>`](https://doc.rust-lang.org/std/rc/struct.Rc.html)
- [`Arc<T>`](https://doc.rust-lang.org/std/sync/struct.Arc.html)
- [`Cow<'a, T>`](https://doc.rust-lang.org/std/borrow/enum.Cow.html)


<a id="c-ctor"></a>
## 构造函数是静态固有方法（C-CTOR）

在 Rust 中，“构造函数”只是一种约定。围绕构造函数的命名有多种惯例，它们之间的差别往往比较微妙。

构造函数最基本的形式是一个不带参数的 `new` 方法。

```rust
impl<T> Example<T> {
    pub fn new() -> Example<T> { /* ... */ }
}
```

构造函数是其所构造类型上的静态（无 `self` 参数）固有方法。结合完整导入类型名的实践，这一约定能让构造调用既信息明确又简洁：

```rust
use example::Example;

// Construct a new Example.
let ex = Example::new();
```

实例化类型的主要方法通常应该命名为 `new`。有时它不带参数，如上面的例子所示；有时它会带参数，比如 [`Box::new`]，它接受要放入 `Box` 中的值。

某些类型的构造函数——最典型的是 I/O 资源类型——使用各具特色的命名约定，例如 [`File::open`]、[`Mmap::open`]、[`TcpStream::connect`] 和 [`UdpSocket::bind`]。在这些情况下，应根据具体领域选择合适的名称。

构造一个类型往往有多种方式。在这些情况下，次要构造函数通常会加上 `_with_foo` 后缀，例如 [`Mmap::open_with_offset`]。不过，如果你的类型有大量构造选项，建议改用构建器模式（[C-BUILDER]）。

有些构造函数是“转换构造函数”，即从另一种类型的已有值创建新类型的方法。它们通常以 `from_` 开头，例如 [`std::io::Error::from_raw_os_error`]。同时也要注意非常相似的 `From` trait（[C-CONV-TRAITS]）。以 `from_` 为前缀的转换构造函数与 `From<T>` 实现之间有三点区别：

- `from_` 构造函数可以是 `unsafe` 的，而 `From` 实现不能。例如 [`Box::from_raw`]。
- `from_` 构造函数可以接受额外参数来消除源数据含义的歧义，例如 [`u64::from_str_radix`]。
- 只有当源数据类型本身足以确定输出数据类型的编码方式时，才适合使用 `From` 实现。当输入只是一堆比特位（如 [`u64::from_be`] 或 [`String::from_utf8`]）时，转换构造函数的名称能够标明它们的含义。

[`Box::from_raw`]: https://doc.rust-lang.org/std/boxed/struct.Box.html#method.from_raw
[`u64::from_str_radix`]: https://doc.rust-lang.org/std/primitive.u64.html#method.from_str_radix
[`u64::from_be`]: https://doc.rust-lang.org/std/primitive.u64.html#method.from_be
[`String::from_utf8`]: https://doc.rust-lang.org/std/string/struct.String.html#method.from_utf8

请注意，一个类型同时实现 `Default` 并提供 `new` 构造函数是很常见且符合预期的。对于同时具备两者的类型，它们的行为应该一致。其中任意一个都可以基于另一个来实现。

[C-BUILDER]: type-safety.html#c-builder
[C-CONV-TRAITS]: interoperability.html#c-conv-traits

### 标准库示例

- [`std::io::Error::new`] 是用于创建 I/O 错误的常用构造函数。
- [`std::io::Error::from_raw_os_error`] 是基于从操作系统接收到的错误码的转换构造函数。
- [`Box::new`] 创建一个新的容器类型，接受单个参数。
- [`File::open`] 打开一个文件资源。
- [`Mmap::open_with_offset`] 带额外选项地打开一个内存映射文件。

[`File::open`]: https://doc.rust-lang.org/stable/std/fs/struct.File.html#method.open
[`Mmap::open`]: https://docs.rs/memmap/0.5.2/memmap/struct.Mmap.html#method.open
[`Mmap::open_with_offset`]: https://docs.rs/memmap/0.5.2/memmap/struct.Mmap.html#method.open_with_offset
[`TcpStream::connect`]: https://doc.rust-lang.org/stable/std/net/struct.TcpStream.html#method.connect
[`UdpSocket::bind`]: https://doc.rust-lang.org/stable/std/net/struct.UdpSocket.html#method.bind
[`std::io::Error::new`]: https://doc.rust-lang.org/std/io/struct.Error.html#method.new
[`std::io::Error::from_raw_os_error`]: https://doc.rust-lang.org/std/io/struct.Error.html#method.from_raw_os_error
[`Box::new`]: https://doc.rust-lang.org/stable/std/boxed/struct.Box.html#method.new
