# 将类型整合到包装器中

## 描述

这种模式旨在优雅地处理多个相关类型，同时尽可能缩小内存不安全的暴露面。

Rust 别名规则的基石之一是生命周期。这确保了类型之间的许多访问模式都可以是内存安全的，其中也包括避免数据竞争的安全保障。

然而，当 Rust 类型导出到其他语言时，它们通常会被转换为指针。在 Rust 中，指针意味着“由用户来管理所指对象的生命周期”。避免内存不安全成为用户的责任。

因此，这需要对用户代码有一定程度的信任，尤其是针对 Rust 无能为力的释放后使用（use-after-free）问题。不过，某些 API 设计会给用其他语言编写的代码带来比其他设计更重的负担。

风险最低的 API 是“整合包装器（consolidated wrapper）”：将与某个对象的所有可能交互都折叠进一个“包装器类型”中，同时保持 Rust API 的简洁。

## 代码示例

为了理解这一点，我们来看一个经典的待导出 API 示例：遍历集合。

该 API 如下所示：

1. 使用 `first_key` 初始化迭代器。
2. 每次调用 `next_key` 会推进迭代器。
3. 如果迭代器已经到达末尾，调用 `next_key` 将不执行任何操作。
4. 如前所述，迭代器被“包装进”了集合中（这与原生 Rust API 不同）。

如果迭代器能够高效地实现 `nth()`，那么就可以让迭代器在每次函数调用时临时创建：

```rust,ignore
struct MySetWrapper {
    myset: MySet,
    iter_next: usize,
}

impl MySetWrapper {
    pub fn first_key(&mut self) -> Option<&Key> {
        self.iter_next = 0;
        self.next_key()
    }
    pub fn next_key(&mut self) -> Option<&Key> {
        if let Some(next) = self.myset.keys().nth(self.iter_next) {
            self.iter_next += 1;
            Some(next)
        } else {
            None
        }
    }
}
```

这样一来，包装器非常简洁，且不包含任何 `unsafe` 代码。

## 优点

这让 API 使用起来更加安全，避免了跨类型的生命周期问题。关于它所带来的优点和规避的陷阱，另请参阅[基于对象的 API](./export.md)。

## 缺点

通常情况下，包装类型相当困难，有时在 Rust API 上做出一些妥协会让事情变得更容易。

例如，考虑一个无法高效实现 `nth()` 的迭代器。在这种情况下，绝对值得加入专门的逻辑，使对象在内部处理迭代，或者高效地支持一种仅由外部函数 API（Foreign Function API）使用的不同访问模式。

### 尝试包装迭代器（并失败）

要想在 API 中正确包装任意类型的迭代器，包装器需要做与 C 语言版本相同的事情：擦除迭代器的生命周期，并手动管理它。

不用多说，这*极其*困难。

下面仅展示其中*一个*陷阱。

`MySetWrapper` 的第一版可能看起来像这样：

```rust,ignore
struct MySetWrapper {
    myset: MySet,
    iter_next: usize,
    // created from a transmuted Box<KeysIter + 'self>
    iterator: Option<NonNull<KeysIter<'static>>>,
}
```

用 `transmute` 来延长生命周期，再用指针将其隐藏，这本来就已经很丑陋了。但更糟糕的是：*任何其他操作都可能导致 Rust 的 `undefined behaviour`（未定义行为）*。

考虑这样一种情况：在迭代期间，包装器中的 `MySet` 可能会被其他函数修改，例如向正在遍历的键存入一个新值。该 API 并不禁止这种做法，事实上一些类似的 C 库甚至预期用户会这样做。

`myset_store` 的一个简单实现如下：

```rust,ignore
pub mod unsafe_module {

    // other module content

    pub fn myset_store(myset: *mut MySetWrapper, key: datum, value: datum) -> libc::c_int {
        // DO NOT USE THIS CODE. IT IS UNSAFE TO DEMONSTRATE A PROBLEM.

        let myset: &mut MySet = unsafe {
            // SAFETY: whoops, UB occurs in here!
            &mut (*myset).myset
        };

        /* ...check and cast key and value data... */

        match myset.store(casted_key, casted_value) {
            Ok(_) => 0,
            Err(e) => e.into(),
        }
    }
}
```

如果在调用该函数时迭代器已经存在，我们就违反了 Rust 的别名规则之一。按照 Rust 的规则，这个代码块中的可变引用必须拥有对该对象的*独占*访问权。只要迭代器存在，它就不是独占的，因此就会产生 `undefined behaviour`！[^1]

为了避免这种情况，我们必须有办法确保该可变引用确实是独占的。这基本上意味着在迭代器存在时先清除它的共享引用，之后再重新构造它。在大多数情况下，这样做仍然不如 C 语言版本高效。

有人可能会问：C 语言怎么能做得更高效？答案是它在“作弊”。问题根源在于 Rust 的别名规则，而 C 语言对指针干脆无视这些规则。作为代价，我们在手册中经常会看到代码在某些或所有情况下被声明为“非线程安全（not thread safe）”。事实上，[GNU C 库](https://manpages.debian.org/buster/manpages/attributes.7.en.html)甚至有一整套专门描述并发行为的术语表！

Rust 宁愿始终确保一切都是内存安全的，这既是为了安全性，也是为了获得 C 代码无法实现的编译器优化。无法使用某些捷径，就是 Rust 程序员需要付出的代价。

[^1]: 针对可能一头雾水的 C 程序员说明一下：迭代器不需要在这段代码执行*期间*被读取就会触发 UB。独占性规则还会启用编译器优化，这些优化可能导致迭代器的共享引用观察到不一致的状态（例如栈溢出回写或为了效率重排指令）。这些观察可能发生在创建可变引用*之后的任何时刻*。
