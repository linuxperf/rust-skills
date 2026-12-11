# 设计模式

[设计模式](https://en.wikipedia.org/wiki/Software_design_pattern)是“在软件设计的特定上下文中，针对常见问题的通用可复用解决方案”。设计模式是描述一门编程语言文化的绝佳方式。设计模式高度依赖于具体语言——在一门语言中是模式的东西，在另一门语言中可能因为具备某种语言特性而不再需要，也可能因为缺少某种特性而无法表达。

如果过度使用，设计模式会给程序增加不必要的复杂性。不过，它们仍然是分享一门编程语言中高级知识的绝佳途径。

## Rust 中的设计模式

Rust 拥有许多独特的特性。这些特性能够消除整类问题，为我们带来巨大收益。其中一些也构成了 Rust *独有*的设计模式。

## YAGNI

YAGNI 是 `You Aren't Going to Need It`（你不会需要它）的缩写。这是在编写代码时应当遵循的一项重要软件设计原则。

> 我写过的最好的代码，就是我从未写过的代码。

如果我们将 YAGNI 应用于设计模式，就会发现 Rust 的特性允许我们舍弃许多传统模式。例如，在 Rust 中不需要[策略模式](https://en.wikipedia.org/wiki/Strategy_pattern)，因为我们可以直接使用 [trait](https://doc.rust-lang.org/book/traits.html)。
