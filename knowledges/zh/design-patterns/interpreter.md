# 解释器（Interpreter）

## 描述

如果某个问题频繁出现，且求解过程需要冗长而重复的步骤，那么可以用一种简单的语言来表达该问题的实例，再由解释器对象通过解释用这种简单语言编写的语句来求解问题。

基本上，针对任意一类问题，我们都会定义：

- 一种[领域特定语言（domain specific language）](https://en.wikipedia.org/wiki/Domain-specific_language)，
- 该语言的文法（grammar），
- 一个用于求解问题实例的解释器。

## 动机

我们的目标是将简单的数学表达式转换为后缀表达式（即[逆波兰表示法](https://en.wikipedia.org/wiki/Reverse_Polish_notation)）。为简单起见，我们的表达式由十个数字 `0`, ..., `9` 和两个运算符 `+`、`-` 组成。例如，表达式 `2 + 4` 会被转换为 `2 4 +`。

## 该问题的上下文无关文法

我们的任务是将中缀表达式转换为后缀表达式。让我们为由 `0`, ..., `9`、`+` 和 `-` 构成的一组中缀表达式定义一个上下文无关文法，其中：

- 终结符：`0`, `...`, `9`, `+`, `-`
- 非终结符：`exp`, `term`
- 起始符号为 `exp`
- 产生式规则如下

```ignore
exp -> exp + term
exp -> exp - term
exp -> term
term -> 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```

**注意：** 根据我们对文法的具体用途，该文法还需要进一步变换。例如，我们可能需要消除左递归。更多细节请参阅[《编译原理》（Compilers: Principles,Techniques, and Tools）](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools)（又称“龙书”）。

## 解决方案

我们只需实现一个递归下降解析器。为简单起见，当表达式存在语法错误时（例如根据上述文法定义，`2-34` 或 `2+5-` 都是错误的），代码会直接 panic。

```rust
pub struct Interpreter<'a> {
    it: std::str::Chars<'a>,
}

impl<'a> Interpreter<'a> {
    pub fn new(infix: &'a str) -> Self {
        Self { it: infix.chars() }
    }

    fn next_char(&mut self) -> Option<char> {
        self.it.next()
    }

    pub fn interpret(&mut self, out: &mut String) {
        self.term(out);

        while let Some(op) = self.next_char() {
            if op == '+' || op == '-' {
                self.term(out);
                out.push(op);
            } else {
                panic!("Unexpected symbol '{op}'");
            }
        }
    }

    fn term(&mut self, out: &mut String) {
        match self.next_char() {
            Some(ch) if ch.is_digit(10) => out.push(ch),
            Some(ch) => panic!("Unexpected symbol '{ch}'"),
            None => panic!("Unexpected end of string"),
        }
    }
}

pub fn main() {
    let mut intr = Interpreter::new("2+3");
    let mut postfix = String::new();
    intr.interpret(&mut postfix);
    assert_eq!(postfix, "23+");

    intr = Interpreter::new("1-2+3-4");
    postfix.clear();
    intr.interpret(&mut postfix);
    assert_eq!(postfix, "12-3+4-");
}
```

## 讨论

人们可能会有一种误解，认为解释器设计模式就是为形式语言设计文法并实现这些文法的解析器。事实上，该模式的核心是以更具体的方式表达问题实例，并实现用于求解这些实例的函数、类或 struct。Rust 语言提供了 `macro_rules!`，允许我们定义专用语法以及将该语法展开为源代码的规则。

在下面的示例中，我们创建了一个简单的 `macro_rules!`，用于计算 `n` 维向量的[欧几里得长度](https://en.wikipedia.org/wiki/Euclidean_distance)。相比于将 `x,1,2` 打包进 `Vec` 再调用计算长度的函数，直接写 `norm!(x,1,2)` 不仅表达更直观，而且更高效。

```rust
macro_rules! norm {
    ($($element:expr),*) => {
        {
            let mut n = 0.0;
            $(
                n += ($element as f64)*($element as f64);
            )*
            n.sqrt()
        }
    };
}

fn main() {
    let x = -3f64;
    let y = 4f64;

    assert_eq!(3f64, norm!(x));
    assert_eq!(5f64, norm!(x, y));
    assert_eq!(0f64, norm!(0, 0, 0));
    assert_eq!(1f64, norm!(0.5, -0.5, 0.5, -0.5));
}
```

## 参见

- [解释器模式（Interpreter pattern）](https://en.wikipedia.org/wiki/Interpreter_pattern)
- [上下文无关文法（Context free grammar）](https://en.wikipedia.org/wiki/Context-free_grammar)
- [macro_rules!](https://doc.rust-lang.org/rust-by-example/macros.html)
