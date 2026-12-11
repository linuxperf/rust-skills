# 拆分结构体以实现独立借用

## 描述

有时，一个庞大的 struct 会导致借用检查器（borrow checker）报错——尽管各个字段本身可以独立借用，但有时整个 struct 会被一次性使用，从而阻碍了其他地方的使用。一种解决方案是将该 struct 拆分为若干个更小的 struct，然后再将这些小 struct 组合回原来的 struct 中。这样一来，每个小 struct 都可以单独借用，从而获得更灵活的行为。

这通常也会在其他方面带来更好的设计：应用这一设计模式往往能揭示出更小粒度的功能单元。

## 示例

下面是一个人为构造的示例，展示了借用检查器如何阻碍我们使用 struct：

```rust,ignore
struct Database {
    connection_string: String,
    timeout: u32,
    pool_size: u32,
}

fn print_database(database: &Database) {
    println!("Connection string: {}", database.connection_string);
    println!("Timeout: {}", database.timeout);
    println!("Pool size: {}", database.pool_size);
}

fn main() {
    let mut db = Database {
        connection_string: "initial string".to_string(),
        timeout: 30,
        pool_size: 100,
    };

    let connection_string = &mut db.connection_string;
    print_database(&db);
    *connection_string = "new string".to_string();
}
```

编译器会报出以下错误：

```ignore
let connection_string = &mut db.connection_string;
                        ------------------------- mutable borrow occurs here
print_database(&db);
               ^^^ immutable borrow occurs here
*connection_string = "new string".to_string();
------------------ mutable borrow later used here
```

我们可以应用这一设计模式，将 `Database` 重构为三个更小的 struct，从而解决借用检查问题：

```rust
// Database is now composed of three structs - ConnectionString, Timeout and PoolSize.
// Let's decompose it into smaller structs
#[derive(Debug, Clone)]
struct ConnectionString(String);

#[derive(Debug, Clone, Copy)]
struct Timeout(u32);

#[derive(Debug, Clone, Copy)]
struct PoolSize(u32);

// We then compose these smaller structs back into `Database`
struct Database {
    connection_string: ConnectionString,
    timeout: Timeout,
    pool_size: PoolSize,
}

// print_database can then take ConnectionString, Timeout and Poolsize struct instead
fn print_database(connection_str: ConnectionString, timeout: Timeout, pool_size: PoolSize) {
    println!("Connection string: {connection_str:?}");
    println!("Timeout: {timeout:?}");
    println!("Pool size: {pool_size:?}");
}

fn main() {
    // Initialize the Database with the three structs
    let mut db = Database {
        connection_string: ConnectionString("localhost".to_string()),
        timeout: Timeout(30),
        pool_size: PoolSize(100),
    };

    let connection_string = &mut db.connection_string;
    print_database(connection_string.clone(), db.timeout, db.pool_size);
    *connection_string = ConnectionString("new string".to_string());
}
```

## 动机

当你有一个包含大量字段的 struct，且希望能够独立借用这些字段时，这一模式最为有用。最终能够带来更加灵活的行为。

## 优点

拆分 struct 可以让你绕过借用检查器的限制，而且往往能够催生更好的设计。

## 缺点

这可能会导致代码变得更加冗长。而且有时拆分出的小 struct 并不是良好的抽象，最终反而导致更差的设计。这很可能是一种“代码坏味道（code smell）”，表明程序应当以某种方式进行重构。

## 讨论

在没有借用检查器的语言中并不需要这种模式，从这个意义上讲，它是 Rust 所特有的。然而，构造更小粒度的功能单元往往能带来更清晰的代码：这是一条与语言无关、广受认可的软件工程原则。

这一模式依赖于 Rust 的借用检查器能够彼此独立地借用不同字段。在示例中，借用检查器知道 `a.b` 和 `a.c` 是互不相交的，可以独立借用，而不会试图借用整个 `a`（否则这一模式就毫无用处了）。
