# 向闭包传递变量

## 描述

默认情况下，闭包通过借用捕获其环境中的变量。或者你可以使用 `move` 闭包来移动整个环境。然而，你经常只想将部分变量移动进闭包，同时把另一些数据的副本传给闭包、按引用传递，或者执行其他转换。

可以通过在独立作用域中重新绑定变量来实现这一点。

## 示例

使用如下写法

```rust
use std::rc::Rc;

let num1 = Rc::new(1);
let num2 = Rc::new(2);
let num3 = Rc::new(3);
let closure = {
    // `num1` is moved
    let num2 = num2.clone();  // `num2` is cloned
    let num3 = num3.as_ref();  // `num3` is borrowed
    move || {
        *num1 + *num2 + *num3;
    }
};
```

而不是

```rust
use std::rc::Rc;

let num1 = Rc::new(1);
let num2 = Rc::new(2);
let num3 = Rc::new(3);

let num2_cloned = num2.clone();
let num3_borrowed = num3.as_ref();
let closure = move || {
    *num1 + *num2_cloned + *num3_borrowed;
};
```

## 优点

复制的数据与闭包定义集中在一起，意图更加清晰；而且即使这些数据没有被闭包消耗，也会立即被释放（drop）。

无论数据是被复制还是被移动，闭包内部使用的变量名都与外围代码保持一致。

## 缺点

闭包体多了一层缩进。
