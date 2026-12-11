# 类型安全


<a id="c-newtype"></a>
## Newtype 提供静态区分（C-NEWTYPE）

Newtype 可以在静态层面区分底层类型的不同含义。

例如，一个 `f64` 值既可以用来表示英里数，也可以用来表示公里数。通过使用 newtype，我们可以明确记录其预期含义：

```rust
struct Miles(pub f64);
struct Kilometers(pub f64);

impl Miles {
    fn to_kilometers(self) -> Kilometers { /* ... */ }
}
impl Kilometers {
    fn to_miles(self) -> Miles { /* ... */ }
}
```

一旦将这两种类型分开，我们就可以在静态层面确保不会混淆它们。例如，函数

```rust
fn are_we_there_yet(distance_travelled: Miles) -> bool { /* ... */ }
```

不可能被意外传入一个 `Kilometers` 值。编译器会提醒我们进行转换，从而避免某些[灾难性 bug][catastrophic bugs]。

[catastrophic bugs]: http://en.wikipedia.org/wiki/Mars_Climate_Orbiter


<a id="c-custom-type"></a>
## 参数通过类型而非 `bool` 或 `Option` 传达含义（C-CUSTOM-TYPE）

优先使用

```rust
let w = Widget::new(Small, Round)
```

而不是

```rust
let w = Widget::new(true, false)
```

像 `bool`、`u8` 和 `Option` 这样的核心类型有许多可能的解释。

应使用专门设计的类型（无论是 enum、struct 还是元组）来传达含义和不变量。在上面的例子中，如果不去查阅参数名，很难一眼看出 `true` 和 `false` 表达了什么，而 `Small` 和 `Round` 则更具表意性。

使用自定义类型也便于日后扩展选项，例如新增一个 `ExtraLarge` 变体。

关于零成本地为已有类型包装出区分性名称的方法，请参阅 newtype 模式（[C-NEWTYPE]）。

[C-NEWTYPE]: #c-newtype


<a id="c-bitflag"></a>
## 表示一组标志的类型应使用 `bitflags` 而非枚举（C-BITFLAG）

Rust 支持显式指定判别值（discriminant）的 `enum` 类型：

```rust
enum Color {
    Red = 0xff0000,
    Green = 0x00ff00,
    Blue = 0x0000ff,
}
```

当 `enum` 类型需要序列化为整数值以兼容其他系统或语言时，自定义判别值非常有用。它们支持“类型安全”的 API：通过接收 `Color` 而非整数，函数可以确保获得格式良好的输入，即使之后仍会将这些输入当作整数来使用。

`enum` 允许 API 从多个选项中精确请求其中一项。但有时 API 的输入需要表示一组标志各自是否存在。在 C 代码中，这通常通过让每个标志对应一个特定的比特位来实现，从而用单个整数表示例如 32 个或 64 个标志。Rust 的 [`bitflags`] crate 为这种模式提供了类型安全的表示方式。

[`bitflags`]: https://github.com/bitflags/bitflags

```rust
use bitflags::bitflags;

bitflags! {
    struct Flags: u32 {
        const FLAG_A = 0b00000001;
        const FLAG_B = 0b00000010;
        const FLAG_C = 0b00000100;
    }
}

fn f(settings: Flags) {
    if settings.contains(Flags::FLAG_A) {
        println!("doing thing A");
    }
    if settings.contains(Flags::FLAG_B) {
        println!("doing thing B");
    }
    if settings.contains(Flags::FLAG_C) {
        println!("doing thing C");
    }
}

fn main() {
    f(Flags::FLAG_A | Flags::FLAG_C);
}
```


<a id="c-builder"></a>
## 构建器用于构造复杂的值（C-BUILDER）

某些数据结构构造起来很复杂，因为其构造过程需要：

* 大量输入参数
* 复合数据（例如切片）
* 可选配置数据
* 在多种变体之间进行选择

这很容易导致出现大量各自带有许多参数的不同构造函数。

如果 `T` 是这样的数据结构，可以考虑引入一个 `T` _构建器（builder）_：

1. 引入一个独立的数据类型 `TBuilder`，用于逐步配置 `T` 的值。在可能的情况下，选择一个更好的名称：例如 [`Command`] 是[子进程][child process]的构建器，[`Url`] 可以通过 [`ParseOptions`] 创建。
2. 构建器的构造函数应只接收构造 `T` 所_必需_的数据作为参数。
3. 构建器应提供一组便捷的配置方法，包括逐步设置复合输入（如切片）的方法。这些方法应返回 `self` 以支持链式调用。
4. 构建器应提供一个或多个“_终结（terminal）_”方法，用于实际构建 `T`。

[`Command`]: https://doc.rust-lang.org/std/process/struct.Command.html
[child process]: https://doc.rust-lang.org/std/process/struct.Child.html
[`Url`]: https://docs.rs/url/1.4.0/url/struct.Url.html
[`ParseOptions`]: https://docs.rs/url/1.4.0/url/struct.ParseOptions.html

当构建 `T` 涉及副作用（例如派生任务或启动进程）时，构建器模式尤其适用。

在 Rust 中，构建器模式有两种变体，区别在于对所有权的处理方式，如下所述。

### 非消费型构建器（推荐）

在某些情况下，构造最终的 `T` 不需要消费构建器本身。下面这个 [`std::process::Command`] 的简化版本就是一个例子：

[`std::process::Command`]: https://doc.rust-lang.org/std/process/struct.Command.html

```rust
// NOTE: the actual Command API does not use owned Strings;
// this is a simplified version.

pub struct Command {
    program: String,
    args: Vec<String>,
    cwd: Option<String>,
    // etc
}

impl Command {
    pub fn new(program: String) -> Command {
        Command {
            program: program,
            args: Vec::new(),
            cwd: None,
        }
    }

    /// Add an argument to pass to the program.
    pub fn arg(&mut self, arg: String) -> &mut Command {
        self.args.push(arg);
        self
    }

    /// Add multiple arguments to pass to the program.
    pub fn args(&mut self, args: &[String]) -> &mut Command {
        self.args.extend_from_slice(args);
        self
    }

    /// Set the working directory for the child process.
    pub fn current_dir(&mut self, dir: String) -> &mut Command {
        self.cwd = Some(dir);
        self
    }

    /// Executes the command as a child process, which is returned.
    pub fn spawn(&self) -> io::Result<Child> {
        /* ... */
    }
}
```

请注意，实际使用构建器配置来启动进程的 `spawn` 方法是通过共享引用接收构建器的。之所以可以这样做，是因为启动进程并不需要获取配置数据的所有权。

由于终结方法 `spawn` 只需要一个引用，因此各个配置方法接收并返回 `self` 的可变借用。

#### 优势

通过全程使用借用，`Command` 可以很方便地同时支持单行构造和更复杂的构造：

```rust
// One-liners
Command::new("/bin/cat").arg("file.txt").spawn();

// Complex configuration
let mut cmd = Command::new("/bin/ls");
if size_sorted {
    cmd.arg("-S");
}
cmd.arg(".");
cmd.spawn();
```

### 消费型构建器

有时构建器在构造最终类型 `T` 时必须转移所有权，这意味着终结方法必须接收 `self` 而非 `&self`。

```rust
impl TaskBuilder {
    /// Name the task-to-be.
    pub fn named(mut self, name: String) -> TaskBuilder {
        self.name = Some(name);
        self
    }

    /// Redirect task-local stdout.
    pub fn stdout(mut self, stdout: Box<io::Write + Send>) -> TaskBuilder {
        self.stdout = Some(stdout);
        self
    }

    /// Creates and executes a new child task.
    pub fn spawn<F>(self, f: F) where F: FnOnce() + Send {
        /* ... */
    }
}
```

在这里，`stdout` 配置涉及传入一个 `io::Write` 的所有权，在构造时（即在 `spawn` 中）必须将其转移给任务。

当构建器的终结方法需要所有权时，存在一个基本的权衡：

* 如果其他构建器方法接收并返回可变借用，复杂配置场景会很好用，但单行链式配置将无法实现。

* 如果其他构建器方法接收并返回拥有所有权的 `self`，单行配置依然很好用，但复杂配置会变得不够方便。

本着“让简单的事保持简单，让困难的事成为可能”的原则，消费型构建器的所有构建器方法都应该接收并返回拥有所有权的 `self`。此时调用方代码的使用方式如下：

```rust
// One-liners
TaskBuilder::new("my_task").spawn(|| { /* ... */ });

// Complex configuration
let mut task = TaskBuilder::new();
task = task.named("my_task_2"); // must re-assign to retain ownership
if reroute {
    task = task.stdout(mywriter);
}
task.spawn(|| { /* ... */ });
```

单行写法依然可行，因为所有权会依次穿过每个构建器方法，直到最终被 `spawn` 消费。不过复杂配置会更繁琐：每一步都需要重新赋值给构建器变量。
