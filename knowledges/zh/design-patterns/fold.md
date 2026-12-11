# 折叠（Fold）

## 描述

对数据集合中的每一项运行某个算法以生成新项，从而创建一个全新的集合。

这里的词源我并不清楚。Rust 编译器中使用了“fold”和“folder”这两个术语，不过在我看来它更像是通常意义上的 map 而非 fold。更多细节请参见下方的讨论部分。

## 示例

```rust,ignore
// The data we will fold, a simple AST.
mod ast {
    pub enum Stmt {
        Expr(Box<Expr>),
        Let(Box<Name>, Box<Expr>),
    }

    pub struct Name {
        value: String,
    }

    pub enum Expr {
        IntLit(i64),
        Add(Box<Expr>, Box<Expr>),
        Sub(Box<Expr>, Box<Expr>),
    }
}

// The abstract folder
mod fold {
    use ast::*;

    pub trait Folder {
        // A leaf node just returns the node itself. In some cases, we can do this
        // to inner nodes too.
        fn fold_name(&mut self, n: Box<Name>) -> Box<Name> { n }
        // Create a new inner node by folding its children.
        fn fold_stmt(&mut self, s: Box<Stmt>) -> Box<Stmt> {
            match *s {
                Stmt::Expr(e) => Box::new(Stmt::Expr(self.fold_expr(e))),
                Stmt::Let(n, e) => Box::new(Stmt::Let(self.fold_name(n), self.fold_expr(e))),
            }
        }
        fn fold_expr(&mut self, e: Box<Expr>) -> Box<Expr> { ... }
    }
}

use fold::*;
use ast::*;

// An example concrete implementation - renames every name to 'foo'.
struct Renamer;
impl Folder for Renamer {
    fn fold_name(&mut self, n: Box<Name>) -> Box<Name> {
        Box::new(Name { value: "foo".to_owned() })
    }
    // Use the default methods for the other nodes.
}
```

在 AST 上运行 `Renamer` 的结果是一棵与旧 AST 结构相同、但每个名称都被改为 `foo` 的新 AST。在实际应用中，folder 可能会在 struct 自身中保存跨节点的状态。

folder 也可以被定义为将一种数据结构映射到另一种不同（但通常相似）的数据结构。例如，我们可以将一棵 AST 折叠成一棵 HIR 树（HIR 代表高级中间表示，high-level intermediate representation）。

## 动机

通过对数据结构中的每个节点执行某种操作来映射该数据结构是一种常见需求。对于简单数据结构上的简单操作，可以使用 `Iterator::map` 来完成。而对于更复杂的操作——例如前面的节点会影响后续节点上的操作，或者数据结构的迭代本身并不平凡——使用折叠（fold）模式则更为合适。

与访问者（visitor）模式类似，折叠模式允许我们将数据结构的遍历与对每个节点执行的操作分离开来。

## 讨论

以这种方式映射数据结构在函数式语言中很常见。在面向对象语言中，更常见的做法是原地修改数据结构。在 Rust 中，这种“函数式”做法很常见，主要是因为 Rust 偏好不可变性。在大多数情况下，使用全新的数据结构而非修改旧数据结构，会让代码更容易推理。

可以通过改变 `fold_*` 方法接收节点的方式，在效率与可复用性之间进行权衡。

在上面的示例中，我们操作的是 `Box` 指针。由于它们独占所拥有的数据，原始的数据结构副本无法再被复用。另一方面，如果某个节点没有发生变化，直接复用它的效率非常高。

如果我们改为操作借用引用，原始数据结构可以被复用；但即使节点没有变化，也必须克隆它，这可能会带来较高的开销。

使用引用计数指针可以兼得两者之长——既可以复用原始数据结构，又不需要克隆未发生变化的节点。不过，它们使用起来不够符合人体工程学，而且意味着数据结构无法是可变的。

## 参见

迭代器也有一个 `fold` 方法，但它会将数据结构折叠为单个值，而不是一个新的数据结构。迭代器的 `map` 更接近这里的折叠模式。

在其他语言中，fold 通常采用 Rust 迭代器中的含义，而不是这种模式。一些函数式语言提供了强大的语言结构，用于对数据结构执行灵活的映射操作。

[访问者（visitor）](../behavioural/visitor.md)模式与折叠模式密切相关。两者都体现了遍历数据结构并对每个节点执行操作的思想。但访问者模式既不会创建新的数据结构，也不会消费旧的数据结构。
