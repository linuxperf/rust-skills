# Rust API 指南

这是一组关于如何为 Rust 编程语言设计和呈现 API 的建议。它们主要由 Rust 标准库团队撰写，基于构建 Rust 标准库以及 Rust 生态系统中其他 crate 的实践经验。

这些仅是指南，其中一些比另一些更具约束力；在部分情况下，它们仍较为模糊且处于持续完善中。Rust crate 作者应将其视为开发符合惯用法且具备良好互操作性的 Rust 库时的重要考量，并按需酌情采用。这些指南绝不应被视为 crate 作者必须遵守的强制要求，不过他们可能会发现，良好遵循这些指南的 crate 比未遵循的 crate 更容易融入现有的 crate 生态系统。

本书分为两部分：简明扼要的[检查清单][checklist]，汇总了所有单条指南，适合在 crate 评审时快速浏览；以及按主题划分的各章节，对每条指南进行了详细说明。

如果你有兴趣为 API 指南贡献力量，请查看 [contributing.md] 并加入我们的 [Gitter 频道][Gitter channel]。

[checklist]: checklist.html
[contributing.md]: https://github.com/rust-lang/api-guidelines/blob/master/CONTRIBUTING.md
[Gitter channel]: https://gitter.im/rust-impl-period/WG-libs-guidelines
