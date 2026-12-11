# 使用借用类型作为函数参数

## 描述

在决定函数参数的类型时，使用解引用强制转换（deref coercion）的目标类型可以提升代码的灵活性。这样一来，函数就能接受更多种输入类型。

这并不仅限于可切片类型或胖指针类型。事实上，你应该始终优先使用**借用类型**，而不是**对拥有所有权的类型进行借用**。例如，优先使用 `&str` 而非 `&String`，使用 `&[T]` 而非 `&Vec<T>`，或使用 `&T` 而非 `&Box<T>`。

当拥有所有权的类型本身已经包含一层间接寻址时，使用借用类型可以避免多余的间接层。例如，`String` 本身有一层间接寻址，因此 `&String` 就会有两层间接寻址。我们可以改用 `&str` 来避免这种情况，让 `&String` 在调用函数时自动强制转换为 `&str`。

## 示例

在本示例中，我们将展示使用 `&String` 与使用 `&str` 作为函数参数之间的一些差异，但同样的思路也完全适用于 `&Vec<T>` 与 `&[T]`，以及 `&Box<T>` 与 `&T`。

假设我们要判断一个单词是否包含三个连续的元音字母。我们不需要拥有该字符串的所有权就能完成判断，因此只需接收一个引用。

代码可能如下所示：

```rust
fn three_vowels(word: &String) -> bool {
    let mut vowel_count = 0;
    for c in word.chars() {
        match c {
            'a' | 'e' | 'i' | 'o' | 'u' => {
                vowel_count += 1;
                if vowel_count >= 3 {
                    return true;
                }
            }
            _ => vowel_count = 0,
        }
    }
    false
}

fn main() {
    let ferris = "Ferris".to_string();
    let curious = "Curious".to_string();
    println!("{}: {}", ferris, three_vowels(&ferris));
    println!("{}: {}", curious, three_vowels(&curious));

    // This works fine, but the following two lines would fail:
    // println!("Ferris: {}", three_vowels("Ferris"));
    // println!("Curious: {}", three_vowels("Curious"));
}
```

这段代码可以正常运行，因为我们传入的参数是 `&String` 类型。但如果去掉最后两行的注释，示例就会编译失败。这是因为 `&str` 类型不会强制转换为 `&String` 类型。我们只需修改参数的类型即可解决这个问题。

例如，如果我们将函数声明修改为：

```rust, ignore
fn three_vowels(word: &str) -> bool {
```

那么两种调用方式都能通过编译并打印出相同的输出：

```bash
Ferris: false
Curious: true
```

但别急，事情还没完！背后还有更多值得关注的地方。你可能会对自己说：这没什么关系，反正我永远不会把 `&'static str` 当作输入（就像上面使用 `"Ferris"` 那样）。然而，即使忽略这种特殊情况，你仍然会发现使用 `&str` 比使用 `&String` 灵活得多。

现在来看另一个例子：假设别人给了我们一个句子，我们想要判断句子中是否有任何单词包含三个连续的元音字母。我们理应复用已经定义好的函数，只需将句子中的每个单词依次传入即可。

示例如下所示：

```rust
fn three_vowels(word: &str) -> bool {
    let mut vowel_count = 0;
    for c in word.chars() {
        match c {
            'a' | 'e' | 'i' | 'o' | 'u' => {
                vowel_count += 1;
                if vowel_count >= 3 {
                    return true;
                }
            }
            _ => vowel_count = 0,
        }
    }
    false
}

fn main() {
    let sentence_string =
        "Once upon a time, there was a friendly curious crab named Ferris".to_string();
    for word in sentence_string.split(' ') {
        if three_vowels(word) {
            println!("{word} has three consecutive vowels!");
        }
    }
}
```

使用参数类型为 `&str` 的函数运行该示例，将会输出：

```bash
curious has three consecutive vowels!
```

然而，如果函数声明的参数类型是 `&String`，这个示例就无法运行。因为字符串切片是 `&str` 而不是 `&String`，将其转换为 `&String` 需要进行内存分配，这无法隐式完成；相反，从 `String` 转换为 `&str` 既开销低廉又是隐式进行的。

## 另见

- [Rust 语言参考手册：类型强制转换](https://doc.rust-lang.org/reference/type-coercions.html)
- 有关如何处理 `String` 和 `&str` 的更多讨论，请参阅 Herman J. Radtke III 撰写的[这篇系列博客（2015）](https://web.archive.org/web/20201112023149/https://hermanradtke.com/2015/05/03/string-vs-str-in-rust-functions.html)
- [Steve Klabnik 的博文《我应该何时使用 String 与 &str？》](https://archive.ph/LBpD0)
