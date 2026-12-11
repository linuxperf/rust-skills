# 临时可变性（Temporary mutability）

## 描述

我们经常需要先准备并处理某些数据，而在此之后这些数据只会被读取、绝不会被修改。可以通过将可变变量重新定义为不可变变量，来明确表达这一意图。

这既可以通过在嵌套代码块中处理数据来实现，也可以通过重新绑定（redefining）变量来实现。

## 示例

假设一个向量在使用前必须先排序。

使用嵌套代码块：

```rust,ignore
let data = {
    let mut data = get_vec();
    data.sort();
    data
};

// Here `data` is immutable.
```

使用变量重绑定：

```rust,ignore
let mut data = get_vec();
data.sort();
let data = data;

// Here `data` is immutable.
```

## 优点

编译器会确保你在某个节点之后不会意外修改数据。

## 缺点

嵌套代码块会增加块体内容的缩进层级；而从代码块返回数据或重新定义变量都需要多写一行代码。
