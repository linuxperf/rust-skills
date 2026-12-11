# Rust 中优雅的库 API - Pascal's Scribbles

Rust 中优雅的库 API - Pascal's Scribbles

章节

在选择编程语言时，是否存在接口美观、对用户友好的库是最重要的考量因素之一。下面是一些关于如何在 Rust 中编写拥有优雅 API 的库的建议。（其中许多要点同样适用于其他语言。）

你也可以观看我在 Rustfest 2017 上关于这一主题的演讲！

2017-04-27 更新：自从撰写本文以来，Rust Libs Team 的 @brson 发布了一份相当全面的《Rust API 指南》（Rust API Guidelines）文档，其中涵盖了本文的建议以及更多内容。

2020-06-01 更新：这篇文章距今已有好几年了！其中的大多数模式在今天的 Rust 中仍然有效且被广泛使用，但语言本身也发展了很多，催生了一些本文未讨论的新模式。我更新了部分语法和 crate 推荐，其余内容保持了 2016 年时的原貌。

## 什么让一个 API 变得优雅？

- 借助直观、自解释的方法名，使用该 API 的代码易于阅读。

- 可预测的方法名在使用 API 时也大有帮助，能减少查阅文档的需要。

- 所有内容都至少有一些文档和一个简短的代码示例。

API 的使用者只需编写很少的样板代码就能使用它，因为：

- 方法接受广泛的有效输入类型（在转换显而易见的情况下），并且

- 提供了快速完成“常规”任务的快捷方式。

- 巧妙地利用类型来防止逻辑错误，同时又不会过多妨碍你的编码。

- 返回的错误具有实用信息，且 panic 情况有清晰的文档说明。

## 技巧

### 一致的命名

有几份 Rust RFC 描述了标准库的命名规范。你应该遵循它们，让用户对你的库 API 感到熟悉。

- RFC 199 说明了应使用 mut、move 或 ref 作为后缀，以根据参数的可变性来区分方法。

RFC 344 定义了一些有趣的约定，例如：

- 如何在方法名中指代类型（例如，&mut [T] 变为 mut_slice，*mut T 变为 mut_ptr），

- 如何命名返回迭代器的方法，

- getter 方法应命名为 field_name，而 setter 方法应命名为 set_field_name，

- 以及如何命名 trait：“优先使用（及物）动词、名词，其次是形容词；避免使用语法后缀（如 able）”，同时也指出“如果 trait 存在一个占主导地位的核心方法，可以考虑为 trait 本身使用相同的名称”。

- RFC 430 描述了一些通用的大小写约定（简而言之：类型层面的内容使用 CamelCase，值层面的内容使用 snake_case）。

- RFC 445 建议为扩展 trait（extension trait）添加 Ext 后缀。

#### 更多方法命名约定

除了 RFC 199 和 RFC 344（见上文）定义的内容外，还有一些关于选择方法名的约定，它们似乎（尚未）体现在 RFC 中。这些约定主要记录在旧版 Rust 风格指南、@llogiq 的文章《Rustic Bits》以及 clippy 的 wrong_self_convention lint 中。以下是总结：

方法名 参数 备注 示例 new 无 self，通常 ≥ 1 构造函数，另见 Default Box::new, std::net::Ipv4Addr::new with_... 无 self，≥ 1 替代构造函数 Vec::with_capacity, regex::Regex::with_size_limit from_... 1 参见转换 trait String::from_utf8_lossy as_... &self 零开销转换，提供数据的视图 str::as_bytes, uuid::Uuid::as_bytes to_... &self 开销较大的转换 str::to_string, std::path::Path::to_str into_... self（消耗所有权） 开销可能较大的转换，参见转换 trait std::fs::File::into_raw_fd is_... &self（或无） 通常应返回 bool slice::is_empty, Result::is_ok, std::path::Path::is_file has_... &self（或无） 通常应返回 bool regex_syntax::Expr::has_bytes

关于 new：如果你的类型可以不带任何参数进行构造，你应该为它实现 Default，并用它来替代 new。一个例外是“容器”类型上的 new，如 Vec 或 HashMap，初始化一个空容器在语义上是合理的。

### 文档测试（Doc tests）

编写包含 API 使用示例的文档，即可免费获得自动化测试——一举两得。你可以在官方书籍的文档章节中了解更多相关内容。

```
/// Manipulate a number by magic
///
/// # Examples
///
/// ```rust
/// assert_eq!(min( 0,   14),    0);
/// assert_eq!(min( 0, -127), -127);
/// assert_eq!(min(42,  666),   42);
/// ```
fn min(lhs: i32, rhs: i32) -> i32 {
	if lhs < rhs { lhs } else { rhs }
}
```

要强制每个公开的 API 项都带有文档，请使用 #![deny(missing_docs)]。你可能还会对我关于 Rust 文档格式化约定的文章感兴趣。

### 不要让你的 API “字符串类型化（stringly typed）”

如果你来自静态类型之外的动态类型语言，可能会忍不住在各个地方使用带有特定值的字符串。

例如：你想让一个函数以某种颜色打印输入文本，于是使用了一个类型为 &str 的参数 color。这也意味着你期望用户从有限的几个颜色名称中写出一个（比如 ["red", "green", "blue", "light golden rod yellow"]）。

在 Rust 中你不应该这样做！如果你事先知道所有可能的变体，请使用 enum。这样一来，你不需要解析或模式匹配字符串——也不必处理可能出现的错误——而且可以确保 API 的使用者永远只能提供有效的输入1。

```
enum Color { Red, Green, Blue, LightGoldenRodYellow }

fn color_me(input: &str, color: Color) { /* ... */ }

fn main() {
    color_me("surprised", Color::Blue);
}
```

#### 充满常量的模块

或者，如果你想表达一个更复杂的值，可以定义一个新的 struct，然后定义一组包含常用值的常量。如果你把这些常量放在一个公开的模块中，用户就可以用类似于访问 enum 变体的语法来使用它们。

```
pub mod output_options {
    pub struct OutputOptions { /* ... */ }
    
    impl OutputOptions { fn new(/* ... */) -> OutputOptions { /* ... */ } }
    
    pub const DEFAULT: OutputOptions = OutputOptions { /* ... */ };
    pub const SLIM: OutputOptions = OutputOptions { /* ... */ };
    pub const PRETTY: OutputOptions = OutputOptions { /* ... */ };
}

fn output(f: &Foo, opts: OutputOptions) { /* ... */ }

fn main() {
    let foo = Foo::new();
    
    output(foo, output_options::PRETTY);
}
```

#### 使用 FromStr 真正解析字符串

仍然可能存在这样的情况：你的 API 使用者手上确实只有字符串，例如来自读取环境变量或获取用户输入——也就是说，他们并没有在自己的代码中手动硬编码（静态）字符串传给你的 API（这正是我们试图避免的）。在这种情况下，了解一下 FromStr trait 就很有意义了，它抽象了将字符串解析为 Rust 数据类型的概念。

如果你只是想把包含 enum 变体名称的字符串映射到对应的 enum 变体，可以改编这个宏（来自这条推文；也许已经有现成的 crate 实现这个功能）。

根据你的 API 设计，你也可以决定让用户自己处理字符串的解析。只要你提供了合适的类型和实现，这并不会困难（但仍需要写入文档）。

```
// Option A: You do the parsing
fn output_a(f: &Foo, color: &str) -> Result<Bar, ParseError> {
    // This shadows the `options` name with the parsed type
    let color: Color = options.parse()?;

    f.to_bar(&color)
}

// Option B: User does the parsing
fn output_b(f: &Foo, color: &Color) -> Bar {
    f.to_bar(color)
}

fn main() {
    let foo = Foo::new();

    // Option A: You do the parsing, user needs to deal with API error
    output_a(foo, "Green").expect("Error :(");

    // Option B: User has correct type, no need to deal with error here
    output_b(foo, Color::Green);

    // Option B: User has string, needs to parse and deal with parse error
    output_b(foo, "Green".parse().except("Parse error!"));
}
```

### 错误处理

官方书籍中有一章非常棒的内容专门讲错误处理。

有一些 crate 可以减少编写良好错误处理所需的样板代码，例如 anyhow（动态错误类型，带有用于添加上下文注释和链式错误的方法）和 thiserror（让创建自定义错误类型变得轻松）。

### 公开的类型别名

如果你的内部代码反复使用带有相同类型参数的泛型类型，使用类型别名是很有意义的。如果你也将这些类型暴露给用户，那么你也应该将类型别名公开（并编写文档）。

一个常见的用例是 Result<T, E> 类型，其中错误类型（E）是固定的。例如，std::io::Result<T> 是 Result<T, std::io::Error> 的别名，std::fmt::Result 是 Result<(), std::fmt::Error> 的别名，而 serde_json::error::Result<T> 是 Result<T, serde_json::error::Error> 的别名。

### 使用转换 trait

不要使用 &String 或 &Vec<T> 作为输入参数，而是改用 &str 和 &[T]，这是一个很好的实践，因为它们允许传入更多类型。（基本上，任何可以解引用为（字符串）切片的类型都可以。）

我们可以在更抽象的层面上应用同样的思想：不要对输入参数使用具体类型，而是尝试使用带有精确约束的泛型。这样做的缺点是文档的可读性会降低，因为其中会充满带有复杂约束的泛型！

std::convert 为此提供了一些实用的工具：

- AsMut：低开销的可变引用到可变引用的转换。

- AsRef：低开销的引用到引用的转换。

- From：通过转换构造 Self。

- Into：消耗 self 的转换，开销可能较大也可能较小。

- TryFrom：尝试通过转换构造 Self。（截至 Rust 1.10 尚不稳定）

- TryInto：消耗 self 的尝试性转换，开销可能较大也可能较小。（截至 Rust 1.10 尚不稳定）

你可能也会喜欢这篇关于《Rust 中便捷且符合习惯的转换》（Convenient and idiomatic conversions in Rust）的文章。

#### Cow

如果你正在处理大量可能需要也可能不需要内存分配的数据，你还应该了解一下 Cow<'a, B>，它允许你在借用数据和拥有所有权的数据之间进行抽象。

#### 示例：std::convert::Into

fn foo(p: PathBuf) fn foo<P: Into<PathBuf>>(p: P) 用户需要自行将数据转换为 PathBuf 库可以代为调用 .into() 由用户进行内存分配 不太明显：库可能需要进行内存分配 用户需要关心什么是 PathBuf 以及如何获取它 用户只需传入 String、OsString 或 PathBuf 即可轻松使用

#### Into<Option<_>>

这个在 Rust 1.12 中合入的 Pull Request 为 Option<T> 添加了 impl<T> From<T>。虽然只有短短几行代码，但它让你可以编写不必每次都输入 Some(…) 的 API。

改进前：

```
// Easy for API author, easy to read documentation
fn foo(lorem: &str, ipsum: Option<i32>, dolor: Option<i32>, sit: Option<i32>) {
    println!("{}", lorem);
}

fn main() {
    foo("bar", None, None, None);               // That looks weird
    foo("bar", Some(42), None, None);           // Okay
    foo("bar", Some(42), Some(1337), Some(-1)); // Halp! Too… much… Some…!
}
```

改进后：

```
// A bit more typing for the API author.
// (Sadly, the parameters need to be specified individually – or Rust would
// infer the concrete type from the first parameter given. This reads not as
// nicely, and documentation might not look as pretty as before.)
fn foo<I, D, S>(lorem: &str, ipsum: I, dolor: D, sit: S) where
    I: Into<Option<i32>>,
    D: Into<Option<i32>>,
    S: Into<Option<i32>>,
{
    println!("{}", lorem);
}

fn main() {
    foo("bar", None, None, None); // Still weird
    foo("bar", 42, None, None);   // Okay
    foo("bar", 42, 1337, -1);     // Wow, that's nice! Gimme more APIs like this!
}
```

#### 关于编译时间可能变长的说明

如果你有：

- 大量的类型参数（例如用于转换 trait）

- 用在一个复杂/庞大的函数上

- 且该函数被频繁调用

那么 rustc 将需要编译该函数的大量排列组合（它会对泛型函数进行单态化），从而导致编译时间变长。

bluss 在 Reddit 上提到，可以使用“去泛型化（de-generization）”来规避这个问题：你那（公开的）泛型函数只需调用另一个（私有的）非泛型函数，后者只会被编译一次。

bluss 给出的例子是 std::fs::OpenOptions::open 的实现（来自 Rust 1.12 的源码）以及 image crate 上的这个 Pull Request，该 PR 将它的 open 函数改成了这样：

```
pub fn open<P>(path: P) -> ImageResult<DynamicImage> where P: AsRef<Path> {
    // thin wrapper function to strip generics before calling open_impl
    open_impl(path.as_ref())
}
```

### 惰性（Laziness）

尽管 Rust 并不具备像 Haskell 所实现的表达式惰性求值那种意义上的“惰性”，但有几种技巧可以让你优雅地省去不必要的计算和内存分配。

#### 使用迭代器（Iterators）

标准库中最出色的结构之一就是 Iterator，它是一个允许类似生成器方式迭代值的 trait，你只需要实现一个 next 方法即可2。Rust 的迭代器是惰性的，也就是说你必须显式调用一个消费者才能开始遍历值。仅仅写下 "hello".chars().filter(char::is_whitespace) 不会做任何事情，直到你在它上面调用类似 .collect::<String>() 的方法。

##### 将迭代器作为参数

使用迭代器作为输入可能会让你的 API 稍微难以阅读（接受 T: Iterator<Item=Thingy> 对比 &[Thingy]），但可以让用户避免内存分配。

不过实际上，你可能并不想直接接受泛型的 Iterator：而是应该使用 IntoIterator。这样一来，用户可以传入任何能通过调用 .into_iter() 轻松转换为迭代器的类型。判断哪些类型实现了 IntoIterator 也非常容易——正如文档所说：

实现 IntoIterator 的一个好处是，你的类型可以直接配合 Rust 的 for 循环语法使用。

也就是说，任何用户能在 for 循环中使用的东西，也都可以传给你的函数。

##### 返回/实现迭代器

如果你想返回某种供用户当作迭代器使用的东西，最佳实践是定义一个实现了 Iterator 的新类型。一旦 impl Trait 稳定下来（参见跟踪 issue），这件事可能会变得更容易。你可以在 futures 教程中找到更多相关信息（因为返回 Future 和返回 Iterator 具有相似的特性）。

##### 类迭代器 trait

有一些库实现了类似 Iterator 的 trait，例如：

- futures::Stream：正如 futures 教程中所写，Iterator::next 返回 Option<Self::Item>，而 Stream::poll 则返回一个异步结果，包含 Option<Self::Item>（或一个错误）。

#### 接受闭包

如果一个开销可能较大的值（假设类型为 Value）并不是在控制流的所有分支中都会被用到，可以考虑接受一个返回该值的闭包（Fn() -> Value）。

如果你正在设计一个 trait，也可以提供两个功能相同的方法，其中一个直接接受值，另一个接受用于计算该值的闭包。这个模式在现实中的一个例子就是 Result 上的 unwrap_or 和 unwrap_or_else：

```
let res: Result<i32, &str> = Err("oh noes");
res.unwrap_or(42); // just returns `42`

let res: Result<i32, &str> = Err("oh noes");
res.unwrap_or_else(|msg| msg.len() as i32); // will call the closure
```

#### 惰性技巧

- lazy_static!：一个让你能够轻松在首次使用时计算并缓存值的 crate。

- 让 Deref 完成所有工作：编写一个包装类型并为其实现 Deref，在其中包含实际计算值的逻辑。lazy crate 实现了一个宏来为你完成这项工作（不过它需要不稳定特性）。

### 便利性 trait

以下是一些你应该尽量实现的 trait，以让用户使用你的类型时更加轻松且一致：

- 实现或派生“常规”的 trait，如 Debug、Hash、PartialEq、PartialOrd、Eq、Ord

- 实现或派生 Default，而不是编写无参数的 new 方法

- 如果你发现自己在某个类型上实现了一个方法，用来将该类型的部分数据作为 Iterator 返回，那么你也应该考虑为该类型实现 IntoIterator。（这仅在只有一种显而易见的方式遍历类型数据时适用。另见上文关于迭代器的章节。）

- 如果你的自定义数据类型在概念上与 std 中的某个基础数据类型 T 类似，可以考虑实现 Deref<Target=T>。但请不要滥用——Deref 并不是用来模拟继承的！

- 与其编写一个接受字符串并创建数据类型新实例的构造方法，不如实现 FromStr。

### 用于输入参数的自定义 trait

在 Rust 中实现某种“函数重载”的方式，是为某个输入参数使用泛型 trait T，并为你希望函数接受的所有类型实现 T。

#### 示例：str::find

str::find<P: Pattern>(p: P) 接受一个 Pattern，而 Pattern 为 char、str、FnMut(char) -> bool 等类型实现了该 trait。

```
"Lorem ipsum".find('L');
"Lorem ipsum".find("ipsum");
"Lorem ipsum".find(char::is_whitespace);
```

### 扩展 trait（Extension traits）

使用标准库中定义的类型和 trait 是一个很好的实践，因为它们为广大 Rust 程序员所熟知、经过充分测试且文档完善。尽管 Rust 标准库倾向于提供带有语义含义的类型3，但这些类型上已实现的方法可能不足以满足你的 API 需求。幸运的是，Rust 的“孤儿规则（orphan rules）”允许你为一个（泛型）类型实现某个 trait，只要它们两者中至少有一个是在当前 crate 中定义的。

#### 装饰 Result

正如 Florian 在《Decorating Results》一文中所写，你可以利用这一点编写并实现 trait，从而为 Result 等内置类型提供你自己的方法。例如：

```
pub trait GrandResultExt {
    fn party(self) -> Self;
}

impl GrandResultExt for Result<String, Box<Error>> {
    fn party(self) -> Result<String, Box<Error>> {
        if self.is_ok() {
          println!("Wooohoo! 🎉");
        }
        self
    }
}

// User's code
fn main() {
    let fortune = library_function()
        .method_returning_result()
        .party()
        .unwrap_or("Out of luck.".to_string());
}
```

Florian 在 lazers 中的实际代码也使用了同样的模式来装饰 BoxFuture（来自 futures crate），以使代码更具可读性（已精简）：

```
let my_database = client
    .find_database("might_not_exist")
    .or_create();
```

#### 扩展其他 trait

到目前为止，我们通过定义并实现自己的 trait 来扩展某个类型上可用的方法。你也可以定义扩展其他 trait 的 trait（trait MyTrait: BufRead + Debug {}）。这方面最著名的例子是 itertools crate，它为 std 的 Iterator 添加了一长串方法。

顺便一提：RFC 445 建议为扩展 trait 添加 Ext 后缀。

### 构建器模式（Builder pattern）

通过将多个较小的方法链式调用在一起，你可以让复杂的 API 调用变得更加简单。这种模式与会话类型（见下文）配合得非常好。derive_builder crate 可用于为自定义 struct 自动生成（较简单的）构建器。

#### 示例：std::fs::OpenOptions

```
use std::fs::OpenOptions;
let file = OpenOptions::new().read(true).write(true).open("foo.txt");
```

### 会话类型（Session types）

你可以在类型系统中编码状态机。

- 每个状态都是一个不同的类型。

- 每个状态类型实现不同的方法。

- 某些方法会消耗一个状态类型（通过获取其所有权），并返回一个不同的状态类型。

这在 Rust 中效果极佳，因为你的方法可以将数据移动到新类型中，此后你就再也无法访问旧状态了。

下面是一个关于寄送包裹的示例（类型标注并非必需，此处仅为了清晰起见而添加）：

```
let package: OpenPackage = Package::new();
let package: OpenPackage = package.insert([stuff, padding, padding]);

let package: ClosedPackage = package.seal_up();

// let package: OpenPackage = package.insert([more_stuff]);
//~^ ERROR: No method named `insert` on `ClosedPackage`

let package: DeliveryTracking = package.send(address, postage);
```

/u/ssokolow 在 /r/rust 的这个帖子中给出了一个很好的现实案例：

Hyper 使用这种方式在编译期确保不可能出现我们在 PHP 网站上时常看到的诸如“在请求/响应体开始发送之后试图设置 HTTP 头部”之类的情况。（编译器能够捕获这种错误，因为处于该状态的连接上根本没有“设置头部”的方法，而且旧引用的失效机制让编译器可以确信当前引用的必然是正确的状态。）

hyper::server 的文档对这一实现方式进行了更详细的说明。另一个有趣的思路可以在 lazers-replicator crate 中找到：它使用 std::convert::From 在状态之间进行转换。

更多信息：

- 文章《Beyond Memory Safety With Types》描述了如何使用这种技术为 IMAP 协议实现美观且类型安全的接口。

- Thomas Bracht Laumann Jespersen、Philip Munksgaard 和 Ken Friis Larsen 撰写的论文《Session types for Rust》（PDF，2015）。DOI。

- Andrew Hobden 的文章《Pretty State Machine Patterns in Rust》展示了在 Rust 类型系统中实现状态机的几种方式：用单个 enum 表示所有状态、显式 struct、对状态 struct 泛型的基 struct，以及使用 Into 进行状态转换。

### 善用生命周期（Lifetimes）

在静态类型语言中设计 API 时，为 API 指定类型和 trait 约束至关重要，而且如前所述，这有助于用户避免逻辑错误。Rust 的类型系统还能编码另一个维度：你还可以描述数据的生命周期（并对生命周期编写约束）。

这可以让你（作为开发者）更加放心地对外提供借用资源（而不是计算开销更大的拥有所有权的数据）。在可能的情况下尽量使用数据引用绝对是 Rust 中的良好实践，因为高性能和“零分配”库正是这门语言的卖点之一。

不过，你应该尽量为此编写良好的文档，因为理解生命周期和处理引用对库的使用者来说可能具有挑战性，尤其是对 Rust 新手而言。

出于某种原因（可能是为了简洁），很多生命周期都被命名为 'a、'b 或其他类似毫无意义的名字。但如果你知道引用所依附的资源是什么，你或许可以起一个更好的名字。例如，如果你将一个文件读入内存并在处理指向该内存的引用，可以把这些生命周期命名为 'file。或者，如果你正在处理一个 TCP 请求并解析其数据，可以把它的生命周期命名为 'req。

#### 将清理代码放入 drop

Rust 的所有权规则不仅适用于内存：如果你的数据类型代表一个外部资源（例如 TCP 连接），你可以使用 Drop trait 在其离开作用域时关闭/释放/清理该资源。你可以像在其他语言中使用终结器（finalizers，或 try … catch … finally）一样使用它。

现实中的例子包括：

- 引用计数类型 Rc 和 Arc 使用 Drop 来减少其引用计数（并在计数归零时释放内部数据）。

- MutexGuard 使用 Drop 来释放它在 Mutex 上持有的锁。

- diesel crate 实现 Drop 来关闭数据库连接（例如在 SQLite 中）。

## 案例研究

一些在 API 中运用了精妙技巧的 Rust 库：

- hyper：会话类型（见上文）

- diesel：将 SQL 查询编码为类型，使用带有复杂关联类型的 trait

- futures：高度抽象且文档完善的 crate

## 其他设计模式

我在这里试图涵盖的是接口的设计模式，即暴露给用户的 API。虽然我认为其中某些模式只适用于编写库，但许多模式同样适用于编写通用的应用程序代码。

你可以在《Rust 设计模式》（Rust Design Patterns）仓库中找到关于这一主题的更多信息。

在其他强类型语言中有一句口号叫“让非法状态无法表示（making illegal states unrepresentable）”。虽然我最初是在和别人聊 Haskell 时听到这句话的，但它也是 F# for fun and profit 这篇文章的标题，同时也是 Richard Feldman 在 elm-conf 2016 上所做演讲的标题。 ↩︎

从这个角度看，Rust 的 Iterator 与 Java 中的 Iterator 接口或 Python 中的迭代协议（以及许多其他语言中的类似机制）非常相似。 ↩︎

例如，std 有一个 Result 类型（带有 Ok 和 Err 变体），它应该被用来处理错误，而不是使用一个不隐含这种语义的 Either 类型（带有 Left 和 Right 变体）。 ↩︎

来源：https://deterministic.space/elegant-apis-in-rust.html
