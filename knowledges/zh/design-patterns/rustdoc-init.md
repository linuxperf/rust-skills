# 简化文档示例的初始化

## 描述

如果在编写文档时初始化某个结构体需要花费大量精力，那么用辅助函数将示例包装起来，并把该结构体作为参数传入，会更加快捷方便。

## 动机

有时某个结构体带有多个或复杂的参数，并且有多个方法。这些方法中的每一个都应该有文档示例。

例如：

````rust,ignore
struct Connection {
    name: String,
    stream: TcpStream,
}

impl Connection {
    /// Sends a request over the connection.
    ///
    /// # Example
    /// ```no_run
    /// # // Boilerplate are required to get an example working.
    /// # let stream = TcpStream::connect("127.0.0.1:34254");
    /// # let connection = Connection { name: "foo".to_owned(), stream };
    /// # let request = Request::new("RequestId", RequestType::Get, "payload");
    /// let response = connection.send_request(request);
    /// assert!(response.is_ok());
    /// ```
    fn send_request(&self, request: Request) -> Result<Status, SendErr> {
        // ...
    }

    /// Oh no, all that boilerplate needs to be repeated here!
    fn check_status(&self) -> Status {
        // ...
    }
}
````

## 示例

与其编写所有这些样板代码来创建 `Connection` 和 `Request`，不如直接创建一个包装用的辅助函数，将它们作为参数传入：

````rust,ignore
struct Connection {
    name: String,
    stream: TcpStream,
}

impl Connection {
    /// Sends a request over the connection.
    ///
    /// # Example
    /// ```
    /// # fn call_send(connection: Connection, request: Request) {
    /// let response = connection.send_request(request);
    /// assert!(response.is_ok());
    /// # }
    /// ```
    fn send_request(&self, request: Request) -> Result<Status, SendErr> {
        // ...
    }
}
````

**注意：**在上面的示例中，测试运行时 `assert!(response.is_ok());` 这一行实际上不会被执行，因为它位于一个从未被调用的函数内部。

## 优点

这种方式简洁得多，避免了文档示例中出现大量重复代码。

## 缺点

由于示例被包裹在一个函数中，代码实际上不会被执行测试。不过在运行 `cargo test` 时，它仍然会被编译检查以确保能够通过编译。因此，这个模式最适合原本就需要使用 `no_run` 的场景。采用此模式后，就不再需要添加 `no_run` 了。

## 讨论

如果不需要实际运行断言，这个模式非常有效。

如果确实需要运行断言，另一种替代方案是创建一个用于构造辅助实例的公开方法，并为其加上 `#[doc(hidden)]` 属性（这样用户就不会在文档中看到它）。由于该方法属于 crate 公开 API 的一部分，因此可以在 rustdoc 示例中直接调用它。
