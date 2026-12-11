# 将泛型作为类型类使用

## 描述

Rust 的类型系统在设计上更接近函数式语言（如 Haskell），而不是命令式语言（如 Java 和 C++）。因此，Rust 可以将许多编程问题转化为“静态类型”问题。这是选择函数式语言的最大优势之一，也是 Rust 许多编译期保证的关键所在。

这一理念的一个核心部分在于泛型类型的工作方式。例如，在 C++ 和 Java 中，泛型类型是面向编译器的元编程构造。C++ 中的 `vector<int>` 和 `vector<char>` 只是同一个 `vector` 类型样板代码（称为 `template`）填入两种不同类型后生成的两份副本。

在 Rust 中，泛型类型参数创建了函数式语言中所称的“类型类约束”（type class constraint），最终用户填入的每一个不同参数*实际上都会改变类型本身*。换句话说，`Vec<isize>` 和 `Vec<char>` *是两种不同的类型*，类型系统的所有部分都会将它们视为截然不同的类型。

这被称为**单态化（monomorphization）**，即从**多态（polymorphic）**代码中生成不同的类型。这种特殊行为要求 `impl` 块指定泛型参数。泛型类型的不同取值会产生不同的类型，而不同的类型可以拥有不同的 `impl` 块。

在面向对象语言中，类可以从父类继承行为。然而，Rust 的方式不仅允许为类型类的特定成员附加额外行为，还可以为它们定义完全不同的专属行为。

与之最接近的类比是 JavaScript 和 Python 中的运行时多态，在那些语言中，任何构造函数都可以随意向对象添加新成员。但与那些语言不同的是，Rust 中所有附加的方法在使用时都可以进行类型检查，因为它们的泛型是静态定义的。这使得它们在保持安全性的同时更加易用。

## 示例

假设你正在为一系列实验室机器设计一个存储服务器。由于涉及的软件环境，你需要支持两种不同的协议：BOOTP（用于 PXE 网络启动）和 NFS（用于远程挂载存储）。

你的目标是用 Rust 编写一个能够同时处理这两种协议的程序。它将拥有协议处理器，并监听这两种请求。随后，主应用逻辑将允许实验室管理员为实际文件配置存储与安全控制策略。

无论请求来自哪种协议，实验室机器发出的文件请求都包含相同的基本信息：一种认证方式，以及要获取的文件名。一种直接的实现方式可能如下所示：

```rust,ignore
enum AuthInfo {
    Nfs(crate::nfs::AuthInfo),
    Bootp(crate::bootp::AuthInfo),
}

struct FileDownloadRequest {
    file_name: PathBuf,
    authentication: AuthInfo,
}
```

这种设计或许勉强够用。但现在假设你需要支持添加*特定于协议*的元数据。例如，对于 NFS，你希望确定其挂载点（mount point），以便强制执行额外的安全规则。

当前 struct 的设计方式将协议的判断推迟到了运行时。这意味着任何仅适用于某一种协议而不适用于另一种协议的方法，都需要程序员执行运行时检查。

以下是获取 NFS 挂载点的实现方式：

```rust,ignore
struct FileDownloadRequest {
    file_name: PathBuf,
    authentication: AuthInfo,
    mount_point: Option<PathBuf>,
}

impl FileDownloadRequest {
    // ... other methods ...

    /// Gets an NFS mount point if this is an NFS request. Otherwise,
    /// return None.
    pub fn mount_point(&self) -> Option<&Path> {
        self.mount_point.as_ref()
    }
}
```

`mount_point()` 的每一个调用方都必须检查 `None` 并编写处理代码。即使他们明知某条代码路径上只会使用 NFS 请求，也不得不这样做！

如果混淆了不同的请求类型就能直接触发编译期错误，那将会理想得多。毕竟，用户代码的整个调用路径（包括他们所使用的库函数）其实都清楚一个请求究竟是 NFS 请求还是 BOOTP 请求。

在 Rust 中，这完全可以实现！解决方案是*添加一个泛型类型*来拆分 API。

具体实现如下所示：

```rust
use std::path::{Path, PathBuf};

mod nfs {
    #[derive(Clone)]
    pub(crate) struct AuthInfo(String); // NFS session management omitted
}

mod bootp {
    pub(crate) struct AuthInfo(); // no authentication in bootp
}

// Keep the module private to prevent outside users from inventing their own protocols.
mod proto_trait {
    use super::{bootp, nfs};
    use std::path::{Path, PathBuf};

    pub(crate) trait ProtoKind {
        type AuthInfo;
        fn auth_info(&self) -> Self::AuthInfo;
    }

    pub struct Nfs {
        auth: nfs::AuthInfo,
        mount_point: PathBuf,
    }

    impl Nfs {
        pub(crate) fn mount_point(&self) -> &Path {
            &self.mount_point
        }
    }

    impl ProtoKind for Nfs {
        type AuthInfo = nfs::AuthInfo;
        fn auth_info(&self) -> Self::AuthInfo {
            self.auth.clone()
        }
    }

    pub struct Bootp(); // no additional metadata

    impl ProtoKind for Bootp {
        type AuthInfo = bootp::AuthInfo;
        fn auth_info(&self) -> Self::AuthInfo {
            bootp::AuthInfo()
        }
    }
}

use proto_trait::ProtoKind; // keep internal to prevent impls
pub use proto_trait::{Bootp, Nfs}; // re-export so callers can see them

struct FileDownloadRequest<P: ProtoKind> {
    file_name: PathBuf,
    protocol: P,
}

// all common API parts go into a generic impl block
impl<P: ProtoKind> FileDownloadRequest<P> {
    fn file_path(&self) -> &Path {
        &self.file_name
    }

    fn auth_info(&self) -> P::AuthInfo {
        self.protocol.auth_info()
    }
}

// all protocol-specific impls go into their own block
impl FileDownloadRequest<Nfs> {
    fn mount_point(&self) -> &Path {
        self.protocol.mount_point()
    }
}

fn main() {
    // your code here
}
```

采用这种方式后，如果用户不小心用错了类型：

```rust,ignore
fn main() {
    let mut socket = crate::bootp::listen()?;
    while let Some(request) = socket.next_request()? {
        match request.mount_point().as_ref() {
            "/secure" => socket.send("Access denied"),
            _ => {} // continue on...
        }
        // Rest of the code here
    }
}
```

他们就会遇到编译错误。类型 `FileDownloadRequest<Bootp>` 并没有实现 `mount_point()`，只有 `FileDownloadRequest<Nfs>` 类型才实现了该方法。而 `FileDownloadRequest<Nfs>` 当然是由 NFS 模块而非 BOOTP 模块创建的！

## 优点

首先，它允许对多个状态共有的字段进行去重。通过将非共享字段泛化，公共部分只需实现一次。

其次，它使 `impl` 块更易于阅读，因为它们按状态进行了划分。所有状态共有的方法在一个块中编写一次，而某个状态独有的方法则位于单独的块中。

这两点都意味着代码行数更少，且组织结构更清晰。

## 缺点

由于编译器目前实现单态化的方式，这种模式会增大二进制文件的体积。希望未来的编译器实现能够对此加以改进。

## 替代方案

- 如果一个类型看起来需要“拆分 API”是由于对象构造或部分初始化引起的，请考虑改用[建造者模式（Builder Pattern）](../patterns/creational/builder.md)。

- 如果类型之间的 API 并没有变化，只是行为不同，那么更适合使用[策略模式（Strategy Pattern）](../patterns/behavioural/strategy.md)。

## 另见

这一模式在标准库中随处可见：

- `Vec<u8>` 可以从 String 转换而来，而其他类型的 `Vec<T>` 则不行。[^1]
- 迭代器可以转换为二叉堆，但前提是其元素类型实现了 `Ord` trait。[^2]
- `to_string` 方法仅针对 `str` 类型的 `Cow` 进行了特化。[^3]

多个流行 crate 也使用该模式来提供 API 灵活性：

- 用于嵌入式设备的 `embedded-hal` 生态系统广泛采用了这一模式。例如，它可以在编译期静态验证用于控制嵌入式引脚的设备寄存器配置。当一个引脚被置入某种模式时，它会返回一个 `Pin<MODE>` struct，其泛型参数决定了在该模式下可用的函数，而这些函数并不直接定义在 `Pin` 本身上。[^4]

- `hyper` HTTP 客户端库使用该模式为不同的可插拔请求暴露丰富的 API。使用不同连接器（connector）的客户端具有不同的方法和不同的 trait 实现，而核心方法集则适用于任意连接器。[^5]

- “类型状态（type state）”模式——即对象根据内部状态或不变量获得或失去某些 API——在 Rust 中基于相同的基本概念实现，只是采用了略有差异的技巧。[^6]

[^1]: 参见：
    [impl From\<CString\> for Vec\<u8\>](https://doc.rust-lang.org/1.59.0/src/std/ffi/c_str.rs.html#803-811)

[^2]: 参见：
    [impl\<T: Ord\> FromIterator\<T\> for BinaryHeap\<T\>](https://web.archive.org/web/20201030132806/https://doc.rust-lang.org/stable/src/alloc/collections/binary_heap.rs.html#1330-1335)

[^3]: 参见：
    [impl\<'\_\> ToString for Cow\<'\_, str>](https://doc.rust-lang.org/stable/src/alloc/string.rs.html#2235-2240)

[^4]: 示例：
    [https://docs.rs/stm32f30x-hal/0.1.0/stm32f30x_hal/gpio/gpioa/struct.PA0.html](https://docs.rs/stm32f30x-hal/0.1.0/stm32f30x_hal/gpio/gpioa/struct.PA0.html)

[^5]: 参见：
    [https://docs.rs/hyper/0.14.5/hyper/client/struct.Client.html](https://docs.rs/hyper/0.14.5/hyper/client/struct.Client.html)

[^6]: 参见：
    [类型状态模式的理由（The Case for the Type State Pattern）](https://web.archive.org/web/20210325065112/https://www.novatec-gmbh.de/en/blog/the-case-for-the-typestate-pattern-the-typestate-pattern-itself/)
    与
    [Rusty Typestate 系列（详尽的专题论文）](https://web.archive.org/web/20210328164854/https://rustype.github.io/notes/notes/rust-typestate-series/rust-typestate-index)
