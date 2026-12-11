# 基于对象的 API（Object-Based APIs）

## 描述

在 Rust 中设计向其他语言暴露的 API 时，有一些重要的设计原则与常规的 Rust API 设计恰恰相反：

1. 所有封装类型（Encapsulated types）都应由 Rust *拥有（owned）*、由用户*管理（managed）*，并且是*不透明的（opaque）*。
2. 所有事务数据类型（Transactional data types）都应由用户*拥有（owned）*，并且是*透明的（transparent）*。
3. 所有库行为都应表现为作用于封装类型的函数。
4. 所有库行为封装到类型中时，不应基于数据结构，而应基于*来源/生命周期（provenance/lifetime）*。

## 动机

Rust 内置了与其他语言交互的 FFI 支持。它允许 crate 作者通过不同的 ABI 提供与 C 兼容的 API（尽管具体 ABI 对本实践并不重要）。

设计良好的 Rust FFI 遵循 C API 的设计原则，同时尽可能少地妥协 Rust 内部的设计。任何对外暴露的 FFI API 都有三个目标：

1. 使其在目标语言中易于使用。
2. 尽可能避免 API 在 Rust 侧强加内部不安全性。
3. 将内存不安全性和 Rust `undefined behaviour`（未定义行为）的潜在风险降至最低。

超过一定边界后，Rust 代码必须信任外部语言的内存安全性。然而，Rust 侧的每一处 `unsafe` 代码都是引入 bug 或加剧 `undefined behaviour` 的潜在隐患。

例如，如果指针来源（pointer provenance）有误，可能会因无效内存访问导致段错误（segfault）。但如果它被 `unsafe` 代码进一步操作，就可能演变成彻底的堆破坏（heap corruption）。

基于对象的 API 设计可以让我们编写出具有良好内存安全特性的垫片（shim），并在安全代码与 `unsafe` 代码之间划出清晰的边界。

## 代码示例

POSIX 标准定义了访问文件数据库的 API，称为 [DBM](https://web.archive.org/web/20210105035602/https://www.mankier.com/0p/ndbm.h)。它是“基于对象（object-based）”的 API 的绝佳范例。

以下是 C 语言中的定义，对于接触过 FFI 的开发者来说应该不难读懂。下方的说明将帮助解释其中容易忽略的细节。

```C
struct DBM;
typedef struct { void *dptr, size_t dsize } datum;

int     dbm_clearerr(DBM *);
void    dbm_close(DBM *);
int     dbm_delete(DBM *, datum);
int     dbm_error(DBM *);
datum   dbm_fetch(DBM *, datum);
datum   dbm_firstkey(DBM *);
datum   dbm_nextkey(DBM *);
DBM    *dbm_open(const char *, int, mode_t);
int     dbm_store(DBM *, datum, datum, int);
```

该 API 定义了两个类型：`DBM` 和 `datum`。

`DBM` 类型就是上文所说的“封装”类型。它用于保存内部状态，并作为库行为的入口点。

它对用户是完全不透明的：用户无法自行创建 `DBM`，因为他们不知道它的大小或内存布局。相反，用户必须调用 `dbm_open`，而该函数只会返回*指向它的一个指针*。

这意味着从 Rust 的意义上讲，所有 `DBM` 都由库“拥有”。大小未知的内部状态存放在由库而非用户控制的内存中。用户只能通过 `open` 和 `close` 管理其生命周期，并通过其他函数对其执行操作。

`datum` 类型就是上文所说的“事务”类型。它用于促进库与其用户之间的信息交换。

该数据库用于存储“非结构化数据”，没有预先定义的长度或含义。因此，`datum` 是 Rust 切片（slice）在 C 中的等价物：一段字节序列及其字节数量。主要区别在于它不包含类型信息，这正是 `void` 所表达的含义。

请记住，这个头文件是从库的视角编写的。用户可能正在使用某种已知大小的类型，但库并不关心这些；按照 C 的类型转换规则，任何指针背后的类型都可以转换为 `void`。

如前所述，这个类型对用户是*透明的*，同时也是由用户*拥有的*。由于它内部包含一个指针，这带来了一些微妙的影响。问题在于：谁拥有该指针所指向的内存？

从最佳内存安全性的角度来看，答案是“用户”。但在诸如检索值（fetch）的场景下，用户不知道如何正确分配这块内存（因为他们不知道值的长度）。在这种情况下，库代码应当使用用户也能访问的堆——例如 C 标准库的 `malloc` 和 `free`——然后按照 Rust 的语义*转移所有权*。

这些听起来可能有些抽象，但这正是指针在 C 中的含义。它与 Rust 中的含义相同：“用户定义的生命周期”。库的用户需要阅读文档才能正确使用它。话虽如此，有些设计决策在用户用错时带来的后果较轻，而有些则较重。本最佳实践的核心正是将这些风险降到最低，而关键在于*转移所有透明类型的所有权*。

## 优点

这种设计将用户必须遵守的内存安全保证精简到了很少的几条：

1. 不要用非 `dbm_open` 返回的指针调用任何函数（避免无效访问或内存破坏）。
2. 不要在关闭（close）之后对指针调用任何函数（避免释放后使用，即 use after free）。
3. 任何 `datum` 中的 `dptr` 必须为 `NULL`，或者指向长度与声明相符的有效内存切片。

此外，它还避免了大量指针来源（pointer provenance）问题。为了理解原因，让我们深入探讨另一种常见方案：键的迭代（key iteration）。

Rust 以其迭代器而闻名。实现迭代器时，程序员通常会创建一个独立的、生命周期受限于其所有者的类型，并为其实现 `Iterator` trait。

在 Rust 中，为 `DBM` 实现迭代的方式如下：

```rust,ignore
struct Dbm { ... }

impl Dbm {
    /* ... */
    pub fn keys<'it>(&'it self) -> DbmKeysIter<'it> { ... }
    /* ... */
}

struct DbmKeysIter<'it> {
    owner: &'it Dbm,
}

impl<'it> Iterator for DbmKeysIter<'it> { ... }
```

得益于 Rust 的保证，这种写法简洁、地道且安全。然而，来看看如果直接将其直译为 FFI API 会是什么样子：

```rust,ignore
#[no_mangle]
pub extern "C" fn dbm_iter_new(owner: *const Dbm) -> *mut DbmKeysIter {
    // THIS API IS A BAD IDEA! For real applications, use object-based design instead.
}
#[no_mangle]
pub extern "C" fn dbm_iter_next(
    iter: *mut DbmKeysIter,
    key_out: *const datum
) -> libc::c_int {
    // THIS API IS A BAD IDEA! For real applications, use object-based design instead.
}
#[no_mangle]
pub extern "C" fn dbm_iter_del(*mut DbmKeysIter) {
    // THIS API IS A BAD IDEA! For real applications, use object-based design instead.
}
```

这个 API 丢失了一条关键信息：迭代器的生命周期不能超过拥有它的 `Dbm` 对象的生命周期。库的用户可能会以某种方式使迭代器活得比它所迭代的数据更长，从而导致读取未初始化内存。

下面这个用 C 编写的例子包含一个 bug，随后会进行解释：

```C
int count_key_sizes(DBM *db) {
    // DO NOT USE THIS FUNCTION. IT HAS A SUBTLE BUT SERIOUS BUG!
    datum key;
    int len = 0;

    if (!dbm_iter_new(db)) {
        dbm_close(db);
        return -1;
    }

    int l;
    while ((l = dbm_iter_next(owner, &key)) >= 0) { // an error is indicated by -1
        free(key.dptr);
        len += key.dsize;
        if (l == 0) { // end of the iterator
            dbm_close(owner);
        }
    }
    if l >= 0 {
        return -1;
    } else {
        return len;
    }
}
```

这是一个经典的 bug。当迭代器返回迭代结束标记时，会发生以下情况：

1. 循环条件将 `l` 设为 0，由于 `0 >= 0`，程序进入循环体。
2. 长度累加，这里加了 0。
3. `if` 语句为真，因此关闭了数据库。此处本应有一个 `break` 语句。
4. 循环条件再次执行，导致对已关闭的对象调用了 `next`。

这个 bug 最糟糕的地方在于什么？如果 Rust 侧实现得很谨慎，这段代码在绝大多数时候竟然能“正常工作”！只要 `Dbm` 对象占用的内存没有被立刻复用，内部检查几乎肯定会失败，导致迭代器返回 `-1` 表示错误。但偶尔，它会触发段错误，甚至更糟——造成毫无头绪的内存破坏！

Rust 对此无能为力。从 Rust 的角度来看，它把这些对象放到了堆上，返回了指向它们的指针，并交出了生命周期的控制权。C 代码只能自觉“守规矩”。

程序员必须阅读并理解 API 文档。虽然有些人认为这在 C 中是家常便饭，但良好的 API 设计可以缓解这种风险。POSIX 的 `DBM` API 正是通过*将迭代器的所有权合并到其父对象中*来做到这一点的：

```C
datum   dbm_firstkey(DBM *);
datum   dbm_nextkey(DBM *);
```

这样一来，所有的生命周期都被绑定在了一起，从而防止了这类不安全行为的发生。

## 缺点

然而，这种设计选择也存在一些缺点，同样需要权衡考虑。

首先，API 本身的表达能力会变弱。在 POSIX DBM 中，每个对象只有一个迭代器，每次调用都会改变它的状态。尽管它是安全的，但相比几乎任何语言中的迭代器，这种方式的限制都要大得多。对于其他生命周期层级关系不那么清晰的相关对象而言，这种限制带来的代价可能超过了安全性收益。

其次，根据 API 各部分之间的关系，可能需要投入大量的设计精力。许多相对简单的设计要点都有与之对应的其他模式：

- [包装类型合并（Wrapper Type Consolidation）](./wrappers.md)将多个 Rust 类型组合成一个不透明的“对象”

- [FFI 错误传递（FFI Error Passing）](../../idioms/ffi/errors.md)解释了如何使用整数错误码和哨兵返回值（例如 `NULL` 指针）进行错误处理

- [接收外部字符串（Accepting Foreign Strings）](../../idioms/ffi/accepting-strings.md)允许以最少的 `unsafe` 代码接收字符串，并且比[向 FFI 传递字符串（Passing Strings to FFI）](../../idioms/ffi/passing-strings.md)更容易写对

不过，并非所有 API 都能采用这种方式设计。最终还需要开发者根据自己的受众做出最佳判断。
