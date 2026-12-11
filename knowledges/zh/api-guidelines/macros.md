# 宏（Macros）


<a id="c-evocative"></a>
## 输入语法应呼应输出语法（C-EVOCATIVE）

Rust 宏几乎允许你设计任意形式的输入语法。应尽量借鉴现有的 Rust 语法，使输入语法对用户而言自然熟悉，并与其余代码保持协调一致。要特别注意关键字和标点符号的选择与位置。

一个很好的指导原则是：使用与宏输出结果相似的语法，尤其是关键字和标点符号。

例如，如果你的宏会使用输入中给定的名称声明一个结构体，请在名称前加上关键字 `struct`，以向读者表明正在用给定名称声明一个结构体。

```rust
// Prefer this...
bitflags! {
    struct S: u32 { /* ... */ }
}

// ...over no keyword...
bitflags! {
    S: u32 { /* ... */ }
}

// ...or some ad-hoc word.
bitflags! {
    flags S: u32 { /* ... */ }
}
```

另一个例子是分号与逗号的取舍。Rust 中的常量后面跟的是分号，因此如果你的宏声明了一组常量，即使其余语法与标准 Rust 略有不同，这些常量后面也应该使用分号。

```rust
// Ordinary constants use semicolons.
const A: u32 = 0b000001;
const B: u32 = 0b000010;

// So prefer this...
bitflags! {
    struct S: u32 {
        const C = 0b000100;
        const D = 0b001000;
    }
}

// ...over this.
bitflags! {
    struct S: u32 {
        const E = 0b010000,
        const F = 0b100000,
    }
}
```

宏的形态千差万别，这些具体示例未必直接适用，但请思考如何将同样的原则应用到你的具体场景中。


<a id="c-macro-attr"></a>
## 项宏（Item macro）应与属性良好组合（C-MACRO-ATTR）

生成多个输出项（item）的宏应当支持为其中任意一个项添加属性。一个常见用例是将单个项置于 `cfg` 条件编译之后。

```rust
bitflags! {
    struct Flags: u8 {
        #[cfg(windows)]
        const ControlCenter = 0b001;
        #[cfg(unix)]
        const Terminal = 0b010;
    }
}
```

输出 `struct` 或 `enum` 的宏应当支持属性，以便输出结果可以配合 `derive` 使用。

```rust
bitflags! {
    #[derive(Default, Serialize)]
    struct Flags: u8 {
        const ControlCenter = 0b001;
        const Terminal = 0b010;
    }
}
```


<a id="c-anywhere"></a>
## 项宏在任何允许出现项的位置都能正常工作（C-ANYWHERE）

Rust 允许项（item）出现在模块级作用域，或更小的作用域（如函数内部）。项宏应当像普通项一样，在所有这些位置都能同等良好地工作。测试套件至少应包含在模块作用域和函数作用域中调用该宏的测试。

```rust
#[cfg(test)]
mod tests {
    test_your_macro_in_a!(module);

    #[test]
    fn anywhere() {
        test_your_macro_in_a!(function);
    }
}
```

下面是一个简单的反面示例：这个宏在模块作用域中运行良好，但在函数作用域中会失败。

```rust
macro_rules! broken {
    ($m:ident :: $t:ident) => {
        pub struct $t;
        pub mod $m {
            pub use super::$t;
        }
    }
}

broken!(m::T); // okay, expands to T and m::T

fn g() {
    broken!(m::U); // fails to compile, super::U refers to the containing module not g
}
```


<a id="c-macro-vis"></a>
## 项宏应支持可见性修饰符（C-MACRO-VIS）

对于宏生成的项的可见性，应遵循 Rust 语法：默认为私有，指定 `pub` 时为公开。

```rust
bitflags! {
    struct PrivateFlags: u8 {
        const A = 0b0001;
        const B = 0b0010;
    }
}

bitflags! {
    pub struct PublicFlags: u8 {
        const C = 0b0100;
        const D = 0b1000;
    }
}
```


<a id="c-macro-ty"></a>
## 类型片段（Type fragment）应具有灵活性（C-MACRO-TY）

如果你的宏在输入中接受类似 `$t:ty` 的类型片段，它应当能够与以下所有形式配合使用：

- 基本类型：`u8`、`&str`
- 相对路径：`m::Data`
- 绝对路径：`::base::Data`
- 向上相对路径：`super::Data`
- 泛型：`Vec<String>`

下面是一个简单的反面示例：这个宏可以很好地处理基本类型和绝对路径，但无法处理相对路径。

```rust
macro_rules! broken {
    ($m:ident => $t:ty) => {
        pub mod $m {
            pub struct Wrapper($t);
        }
    }
}

broken!(a => u8); // okay

broken!(b => ::std::marker::PhantomData<()>); // okay

struct S;
broken!(c => S); // fails to compile
```