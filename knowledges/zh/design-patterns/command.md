# 命令模式（Command）

## 描述

命令模式的基本思想是将操作分离成独立的对象，并将其作为参数传递。

## 动机

假设我们有一系列封装为对象的操作或事务。我们希望这些操作或命令能够在之后的某个时间按特定顺序执行或调用。这些命令也可能会在某个事件发生时被触发，例如用户点击按钮，或收到一个数据包时。此外，这些命令可能是可撤销的，这对编辑器的各种操作非常有用。我们还可能希望存储已执行命令的日志，以便在系统崩溃后能够重新应用这些更改。

## 示例

定义两个数据库操作：`create table` 和 `add field`。每个操作都是一个命令，并且知道如何撤销自身，例如 `drop table` 和 `remove field`。当用户调用数据库迁移操作时，每个命令会按定义好的顺序依次执行；当用户调用回滚操作时，整组命令则会按相反顺序执行。

## 方法：使用 trait 对象

我们定义一个公共 trait 来封装命令，包含 `execute` 和 `rollback` 两个操作。所有的命令 `structs` 都必须实现该 trait。

```rust
pub trait Migration {
    fn execute(&self) -> &str;
    fn rollback(&self) -> &str;
}

pub struct CreateTable;
impl Migration for CreateTable {
    fn execute(&self) -> &str {
        "create table"
    }
    fn rollback(&self) -> &str {
        "drop table"
    }
}

pub struct AddField;
impl Migration for AddField {
    fn execute(&self) -> &str {
        "add field"
    }
    fn rollback(&self) -> &str {
        "remove field"
    }
}

struct Schema {
    commands: Vec<Box<dyn Migration>>,
}

impl Schema {
    fn new() -> Self {
        Self { commands: vec![] }
    }

    fn add_migration(&mut self, cmd: Box<dyn Migration>) {
        self.commands.push(cmd);
    }

    fn execute(&self) -> Vec<&str> {
        self.commands.iter().map(|cmd| cmd.execute()).collect()
    }
    fn rollback(&self) -> Vec<&str> {
        self.commands
            .iter()
            .rev() // reverse iterator's direction
            .map(|cmd| cmd.rollback())
            .collect()
    }
}

fn main() {
    let mut schema = Schema::new();

    let cmd = Box::new(CreateTable);
    schema.add_migration(cmd);
    let cmd = Box::new(AddField);
    schema.add_migration(cmd);

    assert_eq!(vec!["create table", "add field"], schema.execute());
    assert_eq!(vec!["remove field", "drop table"], schema.rollback());
}
```

## 方法：使用函数指针

我们也可以采用另一种方法：将每个单独的命令创建为不同的函数，并存储函数指针以便稍后在其他时间调用这些函数。由于函数指针同时实现了 `Fn`、`FnMut` 和 `FnOnce` 这三个 trait，我们同样可以传递并存储闭包来替代函数指针。

```rust
type FnPtr = fn() -> String;
struct Command {
    execute: FnPtr,
    rollback: FnPtr,
}

struct Schema {
    commands: Vec<Command>,
}

impl Schema {
    fn new() -> Self {
        Self { commands: vec![] }
    }
    fn add_migration(&mut self, execute: FnPtr, rollback: FnPtr) {
        self.commands.push(Command { execute, rollback });
    }
    fn execute(&self) -> Vec<String> {
        self.commands.iter().map(|cmd| (cmd.execute)()).collect()
    }
    fn rollback(&self) -> Vec<String> {
        self.commands
            .iter()
            .rev()
            .map(|cmd| (cmd.rollback)())
            .collect()
    }
}

fn add_field() -> String {
    "add field".to_string()
}

fn remove_field() -> String {
    "remove field".to_string()
}

fn main() {
    let mut schema = Schema::new();
    schema.add_migration(|| "create table".to_string(), || "drop table".to_string());
    schema.add_migration(add_field, remove_field);
    assert_eq!(vec!["create table", "add field"], schema.execute());
    assert_eq!(vec!["remove field", "drop table"], schema.rollback());
}
```

## 方法：使用 `Fn` trait 对象

最后，我们也可以不定义公共的命令 trait，而是将每个实现了 `Fn` trait 的命令分别存储在不同的向量中。

```rust
type Migration<'a> = Box<dyn Fn() -> &'a str>;

struct Schema<'a> {
    executes: Vec<Migration<'a>>,
    rollbacks: Vec<Migration<'a>>,
}

impl<'a> Schema<'a> {
    fn new() -> Self {
        Self {
            executes: vec![],
            rollbacks: vec![],
        }
    }
    fn add_migration<E, R>(&mut self, execute: E, rollback: R)
    where
        E: Fn() -> &'a str + 'static,
        R: Fn() -> &'a str + 'static,
    {
        self.executes.push(Box::new(execute));
        self.rollbacks.push(Box::new(rollback));
    }
    fn execute(&self) -> Vec<&str> {
        self.executes.iter().map(|cmd| cmd()).collect()
    }
    fn rollback(&self) -> Vec<&str> {
        self.rollbacks.iter().rev().map(|cmd| cmd()).collect()
    }
}

fn add_field() -> &'static str {
    "add field"
}

fn remove_field() -> &'static str {
    "remove field"
}

fn main() {
    let mut schema = Schema::new();
    schema.add_migration(|| "create table", || "drop table");
    schema.add_migration(add_field, remove_field);
    assert_eq!(vec!["create table", "add field"], schema.execute());
    assert_eq!(vec!["remove field", "drop table"], schema.rollback());
}
```

## 讨论

如果我们的命令很小，可以定义为函数或作为闭包传递，那么使用函数指针可能更合适，因为它不会引入动态分发。但如果命令是一个完整的结构体，包含许多函数和变量，并且定义在独立的模块中，那么使用 trait 对象会更加合适。一个实际应用案例可以在 [`actix`](https://actix.rs/) 中找到，它在为路由注册处理函数时就使用了 trait 对象。而使用 `Fn` trait 对象时，我们可以像使用函数指针一样创建和使用命令。

就性能而言，在性能与代码简洁性、组织结构之间总是存在权衡。静态分发带来更快的性能，而动态分发则在我们组织应用程序结构时提供更高的灵活性。

## 另请参阅

- [命令模式（Command pattern）](https://en.wikipedia.org/wiki/Command_pattern)

- [`command` 模式的另一个示例](https://web.archive.org/web/20210223131236/https://chercher.tech/rust/command-design-pattern-rust)
