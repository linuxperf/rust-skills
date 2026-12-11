# 灵活性


<a id="c-intermediate"></a>
## 函数应暴露中间结果以避免重复计算（C-INTERMEDIATE）

许多回答特定问题的函数在执行过程中也会计算出有价值的关联数据。如果这些数据可能对调用方有用，应考虑在 API 中将其暴露出来。

### 标准库示例

- [`Vec::binary_search`] 既不返回表示是否找到该值的 `bool`，也不返回表示可能找到该值的索引的 `Option<usize>`。相反，它在找到时返回该值的索引，在未找到时也会返回应插入该值的索引位置。

- 如果输入字节不是有效的 UTF-8，[`String::from_utf8`] 可能会失败。在出错的情况下，它会返回一个中间结果，暴露出输入中有效 UTF-8 部分的字节偏移量，并将输入字节的所有权归还给调用方。

- [`HashMap::insert`] 返回一个 `Option<T>`，其中包含给定键原先对应的值（如果存在）。在用户希望取回旧值的场景下，由插入操作直接返回该值可以避免用户进行第二次哈希表查找。

[`Vec::binary_search`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.binary_search
[`String::from_utf8`]: https://doc.rust-lang.org/std/string/struct.String.html#method.from_utf8
[`HashMap::insert`]: https://doc.rust-lang.org/stable/std/collections/struct.HashMap.html#method.insert


<a id="c-caller-control"></a>
## 由调用方决定数据的复制与存放位置（C-CALLER-CONTROL）

如果函数需要某个参数的所有权，它应该直接获取该参数的所有权，而不是先借用再克隆它。

```rust
// Prefer this:
fn foo(b: Bar) {
    /* use b as owned, directly */
}

// Over this:
fn foo(b: &Bar) {
    let b = b.clone();
    /* use b as owned after cloning */
}
```

如果函数*不需要*某个参数的所有权，它应该接受该参数的共享借用或独占借用，而不是获取所有权后再将其丢弃。

```rust
// Prefer this:
fn foo(b: &Bar) {
    /* use b as borrowed */
}

// Over this:
fn foo(b: Bar) {
    /* use b as borrowed, it is implicitly dropped before function returns */
}
```

`Copy` trait 仅应在绝对必要时作为约束使用，而不应被用作表示“复制开销低廉”的信号。


<a id="c-generic"></a>
## 函数应使用泛型以最小化对参数的假设（C-GENERIC）

函数对其输入所做的假设越少，其适用范围就越广。

如果函数只需要遍历数据，优先使用

```rust
fn foo<I: IntoIterator<Item = i64>>(iter: I) { /* ... */ }
```

而不是以下任意一种写法：

```rust
fn foo(c: &[i64]) { /* ... */ }
fn foo(c: &Vec<i64>) { /* ... */ }
fn foo(c: &SomeOtherCollection<i64>) { /* ... */ }
```

更一般地说，应考虑使用泛型来精确表达函数对其参数所必须依赖的假设。

### 泛型的优点

* _可复用性_。泛型函数可以应用于开放式的任意类型集合，同时对这些类型必须提供的功能给出清晰的契约。

* _静态分发与优化_。每次使用泛型函数时，编译器都会针对实现该 trait 约束的具体类型进行特化（“单态化”），这意味着：（1）对 trait 方法的调用是对具体实现的静态直接调用；（2）编译器可以对这些调用进行内联及其他优化。

* _内联内存布局_。如果一个 `struct` 或 `enum` 类型对某个类型参数 `T` 是泛型的，那么类型 `T` 的值将会直接内联布局在该 `struct`/`enum` 中，无需任何间接寻址。

* _类型推断_。由于泛型函数的类型参数通常可以由编译器自动推断，因此在原本需要显式转换或其他方法调用的代码中，泛型函数有助于减少冗长代码。

* _精确的类型约束_。因为泛型为实现某个 trait 的具体类型赋予了一个_名称_，所以可以在需要或产生该确切类型的地方进行精确约束。例如，函数

  ```rust
  fn binary<T: Trait>(x: T, y: T) -> T
  ```

  保证了它所消费和产生的元素具有完全相同的类型 `T`；不能传入两个都实现了 `Trait` 但类型不同的参数来调用它。

### 泛型的缺点

* _代码体积_。特化泛型函数意味着函数体会被复制多份。需要在代码体积的增加与静态分发带来的性能收益之间进行权衡。

* _同构类型_。这是“精确类型”的另一面：如果 `T` 是一个类型参数，它只能代表_单一_的实际类型。因此，例如 `Vec<T>` 只能包含单一具体类型的元素（实际上，向量的底层表示正是为了将这些元素内联布局而特化的）。有时异构集合会很有用；请参阅 [trait 对象][C-OBJECT]。

* _签名冗长_。大量使用泛型可能会让函数签名变得更难阅读和理解。

[C-OBJECT]: #c-object

### 标准库示例

- [`std::fs::File::open`] 接受一个泛型类型为 `AsRef<Path>` 的参数。这使得打开文件时可以方便地传入字符串字面量 `"f.txt"`、[`Path`]、[`OsString`] 以及其他多种类型。

[`std::fs::File::open`]: https://doc.rust-lang.org/std/fs/struct.File.html#method.open
[`Path`]: https://doc.rust-lang.org/std/path/struct.Path.html
[`OsString`]: https://doc.rust-lang.org/std/ffi/struct.OsString.html


<a id="c-object"></a>
## 如果 trait 可能作为 trait 对象使用，则应保证其对象安全（C-OBJECT）

Trait 对象存在一些显著限制：通过 trait 对象调用的方法不能使用泛型，且除了接收者（receiver）位置外不能使用 `Self`。

在设计 trait 时，应尽早决定该 trait 是用作 trait 对象，还是用作泛型的 trait 约束。

如果一个 trait 旨在用作对象，它的方法应该接受并返回 trait 对象，而不是使用泛型。

可以使用 `where Self: Sized` 子句将特定方法排除在 trait 对象之外。下面的 trait 因为包含泛型方法，所以不是对象安全的。

```rust
trait MyTrait {
    fn object_safe(&self, i: i32);

    fn not_object_safe<T>(&self, t: T);
}
```

为泛型方法添加 `Self: Sized` 约束会将其从 trait 对象中排除，从而使该 trait 变为对象安全的。

```rust
trait MyTrait {
    fn object_safe(&self, i: i32);

    fn not_object_safe<T>(&self, t: T) where Self: Sized;
}
```

### Trait 对象的优点

* _异构性_。当你确实需要它时，它是不可或缺的。
* _代码体积_。与泛型不同，trait 对象不会生成特化（单态化）版本的代码，这可以大幅减小代码体积。

### Trait 对象的缺点

* _不支持泛型方法_。Trait 对象目前无法提供泛型方法。
* _动态分发与胖指针_。Trait 对象本质上涉及间接寻址和虚表（vtable）分发，这可能会带来一定的性能开销。
* _不能使用 `Self`_。除了方法接收者参数外，trait 对象上的方法不能使用 `Self` 类型。

### 标准库示例

- [`io::Read`] 和 [`io::Write`] 这两个 trait 经常作为 trait 对象使用。
- [`Iterator`] trait 有多个泛型方法被标记了 `where Self: Sized`，以保留将 `Iterator` 用作 trait 对象的能力。

[`io::Read`]: https://doc.rust-lang.org/std/io/trait.Read.html
[`io::Write`]: https://doc.rust-lang.org/std/io/trait.Write.html
[`Iterator`]: https://doc.rust-lang.org/std/iter/trait.Iterator.html
