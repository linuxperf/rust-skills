# Rust API 指南检查清单

<!-- Read CONTRIBUTING.md before writing new guidelines -->

- **命名（Naming）** *（crate 遵循 Rust 命名约定）*
  - [ ] 大小写符合 RFC 430 规范 ([C-CASE])
  - [ ] 特定转换遵循 `as_`、`to_`、`into_` 约定 ([C-CONV])
  - [ ] Getter 名称遵循 Rust 约定 ([C-GETTER])
  - [ ] 集合上生成迭代器的方法遵循 `iter`、`iter_mut`、`into_iter` ([C-ITER])
  - [ ] 迭代器类型名与生成它们的方法名匹配 ([C-ITER-TY])
  - [ ] Feature 名称不包含占位词 ([C-FEATURE])
  - [ ] 命名使用一致的词序 ([C-WORD-ORDER])
- **互操作性（Interoperability）** *（crate 与其他库功能良好协作）*
  - [ ] 类型积极实现常见 trait ([C-COMMON-TRAITS])
    - `Copy`、`Clone`、`Eq`、`PartialEq`、`Ord`、`PartialOrd`、`Hash`、`Debug`、`Display`、`Default`
  - [ ] 转换使用标准 trait `From`、`AsRef`、`AsMut` ([C-CONV-TRAITS])
  - [ ] 集合实现 `FromIterator` 和 `Extend` ([C-COLLECT])
  - [ ] 数据结构实现 Serde 的 `Serialize`、`Deserialize` ([C-SERDE])
  - [ ] 类型在可能的情况下实现 `Send` 和 `Sync` ([C-SEND-SYNC])
  - [ ] 错误类型有意义且行为良好 ([C-GOOD-ERR])
  - [ ] 二进制数字类型提供 `Hex`、`Octal`、`Binary` 格式化 ([C-NUM-FMT])
  - [ ] 泛型 reader/writer 函数按值接收 `R: Read` 和 `W: Write` ([C-RW-VALUE])
- **宏（Macros）** *（crate 提供行为良好的宏）*
  - [ ] 输入语法能够直观体现输出 ([C-EVOCATIVE])
  - [ ] 宏能与属性（attributes）良好组合 ([C-MACRO-ATTR])
  - [ ] 项宏（item macros）在任何允许出现项的地方都能工作 ([C-ANYWHERE])
  - [ ] 项宏支持可见性限定符 ([C-MACRO-VIS])
  - [ ] 类型片段（type fragments）具有灵活性 ([C-MACRO-TY])
- **文档（Documentation）** *（crate 拥有详尽的文档）*
  - [ ] Crate 级文档详尽且包含示例 ([C-CRATE-DOC])
  - [ ] 所有项都带有 rustdoc 示例 ([C-EXAMPLE])
  - [ ] 示例使用 `?`，而非 `try!` 或 `unwrap` ([C-QUESTION-MARK])
  - [ ] 函数文档包含错误、panic 和安全性说明 ([C-FAILURE])
  - [ ] 文档正文包含指向相关内容的超链接 ([C-LINK])
  - [ ] Cargo.toml 包含所有常见元数据 ([C-METADATA])
    - authors、description、license、homepage、documentation、repository、keywords、categories
  - [ ] 发布说明记录了所有重要变更 ([C-RELNOTES])
  - [ ] Rustdoc 不展示无益的实现细节 ([C-HIDDEN])
- **可预测性（Predictability）** *（crate 使代码易读且名副其实）*
  - [ ] 智能指针不添加固有方法（inherent methods） ([C-SMART-PTR])
  - [ ] 转换方法位于涉及的最具体类型上 ([C-CONV-SPECIFIC])
  - [ ] 具有明确接收者的函数应设计为方法 ([C-METHOD])
  - [ ] 函数不使用输出参数（out-parameters） ([C-NO-OUT])
  - [ ] 运算符重载符合直觉、不令人意外 ([C-OVERLOAD])
  - [ ] 只有智能指针实现 `Deref` 和 `DerefMut` ([C-DEREF])
  - [ ] 构造函数是静态的固有方法 ([C-CTOR])
- **灵活性（Flexibility）** *（crate 支持多样化的实际使用场景）*
  - [ ] 函数暴露中间结果以避免重复计算 ([C-INTERMEDIATE])
  - [ ] 由调用方决定在何处复制和存放数据 ([C-CALLER-CONTROL])
  - [ ] 函数通过使用泛型来尽量减少对参数的假设 ([C-GENERIC])
  - [ ] 如果 trait 可能作为 trait 对象使用，则应保证其对象安全 ([C-OBJECT])
- **类型安全（Type safety）** *（crate 充分利用类型系统）*
  - [ ] Newtype 提供静态区分 ([C-NEWTYPE])
  - [ ] 参数通过类型而非 `bool` 或 `Option` 来传达含义 ([C-CUSTOM-TYPE])
  - [ ] 表示标志位集合的类型使用 `bitflags`，而非 enum ([C-BITFLAG])
  - [ ] 使用 Builder 构建复杂的值 ([C-BUILDER])
- **可靠性（Dependability）** *（crate 不容易出错）*
  - [ ] 函数验证其参数 ([C-VALIDATE])
  - [ ] 析构函数绝不失败 ([C-DTOR-FAIL])
  - [ ] 可能阻塞的析构函数提供替代方案 ([C-DTOR-BLOCK])
- **可调试性（Debuggability）** *（crate 便于调试）*
  - [ ] 所有公开类型实现 `Debug` ([C-DEBUG])
  - [ ] `Debug` 表示永不为空 ([C-DEBUG-NONEMPTY])
- **面向未来（Future proofing）** *（crate 可以在不破坏用户代码的情况下自由演进）*
  - [ ] 密封 trait（sealed traits）防止下游实现 ([C-SEALED])
  - [ ] 结构体使用私有字段 ([C-STRUCT-PRIVATE])
  - [ ] Newtype 封装实现细节 ([C-NEWTYPE-HIDE])
  - [ ] 数据结构不重复添加派生 trait 的约束 ([C-STRUCT-BOUNDS])
- **必要条件（Necessities）** *（对在意它们的人而言，这些至关重要）*
  - [ ] 稳定 crate 的公开依赖也必须是稳定的 ([C-STABLE])
  - [ ] Crate 及其依赖采用宽松的开源许可证 ([C-PERMISSIVE])


[C-CASE]: naming.html#c-case
[C-CONV]: naming.html#c-conv
[C-GETTER]: naming.html#c-getter
[C-ITER]: naming.html#c-iter
[C-ITER-TY]: naming.html#c-iter-ty
[C-FEATURE]: naming.html#c-feature
[C-WORD-ORDER]: naming.html#c-word-order

[C-COMMON-TRAITS]: interoperability.html#c-common-traits
[C-CONV-TRAITS]: interoperability.html#c-conv-traits
[C-COLLECT]: interoperability.html#c-collect
[C-SERDE]: interoperability.html#c-serde
[C-SEND-SYNC]: interoperability.html#c-send-sync
[C-GOOD-ERR]: interoperability.html#c-good-err
[C-NUM-FMT]: interoperability.html#c-num-fmt
[C-RW-VALUE]: interoperability.html#c-rw-value

[C-EVOCATIVE]: macros.html#c-evocative
[C-MACRO-ATTR]: macros.html#c-macro-attr
[C-ANYWHERE]: macros.html#c-anywhere
[C-MACRO-VIS]: macros.html#c-macro-vis
[C-MACRO-TY]: macros.html#c-macro-ty

[C-CRATE-DOC]: documentation.html#c-crate-doc
[C-EXAMPLE]: documentation.html#c-example
[C-QUESTION-MARK]: documentation.html#c-question-mark
[C-FAILURE]: documentation.html#c-failure
[C-LINK]: documentation.html#c-link
[C-METADATA]: documentation.html#c-metadata
[C-HTML-ROOT]: documentation.html#c-html-root
[C-RELNOTES]: documentation.html#c-relnotes
[C-HIDDEN]: documentation.html#c-hidden

[C-SMART-PTR]: predictability.html#c-smart-ptr
[C-CONV-SPECIFIC]: predictability.html#c-conv-specific
[C-METHOD]: predictability.html#c-method
[C-NO-OUT]: predictability.html#c-no-out
[C-OVERLOAD]: predictability.html#c-overload
[C-DEREF]: predictability.html#c-deref
[C-CTOR]: predictability.html#c-ctor

[C-INTERMEDIATE]: flexibility.html#c-intermediate
[C-CALLER-CONTROL]: flexibility.html#c-caller-control
[C-GENERIC]: flexibility.html#c-generic
[C-OBJECT]: flexibility.html#c-object

[C-NEWTYPE]: type-safety.html#c-newtype
[C-CUSTOM-TYPE]: type-safety.html#c-custom-type
[C-BITFLAG]: type-safety.html#c-bitflag
[C-BUILDER]: type-safety.html#c-builder

[C-VALIDATE]: dependability.html#c-validate
[C-DTOR-FAIL]: dependability.html#c-dtor-fail
[C-DTOR-BLOCK]: dependability.html#c-dtor-block

[C-DEBUG]: debuggability.html#c-debug
[C-DEBUG-NONEMPTY]: debuggability.html#c-debug-nonempty

[C-SEALED]: future-proofing.html#c-sealed
[C-STRUCT-PRIVATE]: future-proofing.html#c-struct-private
[C-NEWTYPE-HIDE]: future-proofing.html#c-newtype-hide
[C-STRUCT-BOUNDS]: future-proofing.html#c-struct-bounds

[C-STABLE]: necessities.html#c-stable
[C-PERMISSIVE]: necessities.html#c-permissive
