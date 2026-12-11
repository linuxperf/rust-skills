# 简介

## 参与贡献

如果你有兴趣为本书做出贡献，请查看[贡献指南](https://github.com/rust-unofficial/patterns/blob/master/CONTRIBUTING.md)。

## 新闻动态

- **2025-12-14**：新增模式：
  [使用自定义 trait 避免复杂的类型约束](./patterns/structural/trait-for-bounds.md)
- **2024-03-17**：现在你可以下载 [PDF 格式的本书](https://rust-unofficial.github.io/patterns/rust-design-patterns.pdf)了。

## 设计模式

在软件开发中，无论处于何种环境，我们常常会遇到彼此相似的问题。尽管实现细节对于解决手头的任务至关重要，但我们可以从这些具体特性中抽离出来，找到具有普适性的常见实践。

设计模式是针对工程中反复出现的问题所总结出的一套可复用且经过验证的解决方案。它们使我们的软件更加模块化、易于维护且更具扩展性。此外，这些模式还为开发者提供了一套通用语言，使其成为团队协作解决问题时高效沟通的绝佳工具。

请牢记：每种模式都有其自身的权衡。关键在于关注你为什么选择某个特定模式，而不仅仅是如何实现它。[^1]

## Rust 中的设计模式

Rust 并非面向对象语言，它将函数式编程元素、强大的类型系统以及借用检查器等特性融为一体，使其独具特色。正因如此，Rust 的设计模式与其他传统面向对象编程语言有所不同。这正是我们决定编写本书的原因。希望你阅读愉快！本书分为三个主要章节：

- [惯用法（Idioms）](./idioms/index.md)：编写代码时应遵循的指导原则。它们是社区的共识规范，只有在有充分理由时才应打破它们。
- [设计模式（Design patterns）](./patterns/index.md)：解决编码中常见问题的方法。
- [反模式（Anti-patterns）](./anti_patterns/index.md)：同样是解决编码中常见问题的方法。但与设计模式为我们带来益处不同，反模式会制造更多问题。

[^1]: <https://www.infoq.com/podcasts/software-architecture-hard-parts/>
    ([存档](https://web.archive.org/web/20240124025806/https://www.infoq.com/podcasts/software-architecture-hard-parts/))
