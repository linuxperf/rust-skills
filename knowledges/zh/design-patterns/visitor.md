# 访问者模式（Visitor）

## 描述

访问者封装了一种作用于异构对象集合的算法。它允许针对同一份数据编写多种不同的算法，而无需修改数据本身（或其主要行为）。

此外，访问者模式还能将对象集合的遍历逻辑与对每个对象执行的操作分离开来。

## 示例

```rust,ignore
// The data we will visit
mod ast {
    pub enum Stmt {
        Expr(Expr),
        Let(Name, Expr),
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

// The abstract visitor
mod visit {
    use ast::*;

    pub trait Visitor<T> {
        fn visit_name(&mut self, n: &Name) -> T;
        fn visit_stmt(&mut self, s: &Stmt) -> T;
        fn visit_expr(&mut self, e: &Expr) -> T;
    }
}

use ast::*;
use visit::*;

// An example concrete implementation - walks the AST interpreting it as code.
struct Interpreter;
impl Visitor<i64> for Interpreter {
    fn visit_name(&mut self, n: &Name) -> i64 {
        panic!()
    }
    fn visit_stmt(&mut self, s: &Stmt) -> i64 {
        match *s {
            Stmt::Expr(ref e) => self.visit_expr(e),
            Stmt::Let(..) => unimplemented!(),
        }
    }

    fn visit_expr(&mut self, e: &Expr) -> i64 {
        match *e {
            Expr::IntLit(n) => n,
            Expr::Add(ref lhs, ref rhs) => self.visit_expr(lhs) + self.visit_expr(rhs),
            Expr::Sub(ref lhs, ref rhs) => self.visit_expr(lhs) - self.visit_expr(rhs),
        }
    }
}
```

我们可以继续实现更多的访问者（例如类型检查器），而无需修改 AST 数据结构。

## 动机

在任何需要将算法应用于异构数据的场景中，访问者模式都很有用。如果数据是同构的，可以使用类似迭代器的模式。使用访问者对象（而非纯函数式的方法）可以让访问者持有状态，从而在节点之间传递信息。

## 讨论

常见做法是让 `visit_*` 方法不返回值（与上面的示例不同）。在这种情况下，可以将遍历代码抽离出来供不同算法共享（同时还可以提供空操作的默认方法）。在 Rust 中，实现这一点的常见方式是为每种数据提供 `walk_*` 函数。例如：

```rust,ignore
pub fn walk_expr(visitor: &mut Visitor, e: &Expr) {
    match *e {
        Expr::IntLit(_) => {}
        Expr::Add(ref lhs, ref rhs) => {
            visitor.visit_expr(lhs);
            visitor.visit_expr(rhs);
        }
        Expr::Sub(ref lhs, ref rhs) => {
            visitor.visit_expr(lhs);
            visitor.visit_expr(rhs);
        }
    }
}
```

在其他语言（例如 Java）中，通常由数据自身提供一个 `accept` 方法来承担同样的职责。

## 另请参阅

访问者模式在大多数面向对象语言中都是一种常见模式。

[维基百科词条](https://en.wikipedia.org/wiki/Visitor_pattern)

[fold](../creational/fold.md) 模式与访问者模式类似，但它会生成被访问数据结构的一个新版本。
