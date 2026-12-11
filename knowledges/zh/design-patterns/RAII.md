# 带守卫的 RAII（RAII with guards）

## 描述

[RAII][wikipedia] 是“Resource Acquisition is Initialisation（资源获取即初始化）”的缩写，这其实是个糟糕的名字。该模式的本质在于：资源的初始化在对象的构造函数中完成，而资源的终结清理则在析构函数中完成。在 Rust 中，这一模式得到了进一步扩展——将 RAII 对象用作某种资源的守卫（guard），并借助类型系统确保对资源的访问始终通过该守卫对象进行。

## 示例

标准库中的互斥锁守卫（Mutex guard）就是这一模式的经典示例（以下是真实实现的简化版本）：

```rust,ignore
use std::ops::Deref;

struct Foo {}

struct Mutex<T> {
    // We keep a reference to our data: T here.
    //..
}

struct MutexGuard<'a, T: 'a> {
    data: &'a T,
    //..
}

// Locking the mutex is explicit.
impl<T> Mutex<T> {
    fn lock(&self) -> MutexGuard<T> {
        // Lock the underlying OS mutex.
        //..

        // MutexGuard keeps a reference to self
        MutexGuard {
            data: self,
            //..
        }
    }
}

// Destructor for unlocking the mutex.
impl<'a, T> Drop for MutexGuard<'a, T> {
    fn drop(&mut self) {
        // Unlock the underlying OS mutex.
        //..
    }
}

// Implementing Deref means we can treat MutexGuard like a pointer to T.
impl<'a, T> Deref for MutexGuard<'a, T> {
    type Target = T;

    fn deref(&self) -> &T {
        self.data
    }
}

fn baz(x: Mutex<Foo>) {
    let xx = x.lock();
    xx.foo(); // foo is a method on Foo.
              // The borrow checker ensures we can't store a reference to the underlying
              // Foo which will outlive the guard xx.

    // x is unlocked when we exit this function and xx's destructor is executed.
}
```

## 动机

当某种资源在使用完毕后必须进行终结清理时，可以使用 RAII 来完成这项清理工作。如果在资源终结清理之后再访问它属于错误，那么就可以使用这种模式来防止此类错误的发生。

## 优点

防止资源未被终结清理的错误，以及资源在终结清理之后仍被使用的错误。

## 讨论

RAII 是确保资源被正确释放或终结清理的实用模式。在 Rust 中，我们可以利用借用检查器在编译期静态地防止在资源终结清理后继续使用它所引发的错误。

借用检查器的核心目标是确保指向数据的引用不会比该数据本身存活得更久。RAII 守卫模式之所以有效，是因为守卫对象持有底层资源的引用，并且只向外暴露此类引用。Rust 确保守卫对象不能比底层资源存活更久，同时也确保通过守卫获取的资源引用不能比守卫对象存活更久。为了看清其工作原理，不妨查看不带生命周期省略的 `deref` 签名：

```rust,ignore
fn deref<'a>(&'a self) -> &'a T {
    //..
}
```

返回的资源引用与 `self` 具有相同的生命周期（`'a`）。因此，借用检查器会确保指向 `T` 的引用的生命周期短于 `self` 的生命周期。

请注意，实现 `Deref` 并不是该模式的核心部分，它只是让守卫对象使用起来更加符合人体工程学。在守卫对象上实现一个 `get` 方法同样可行。

## 另请参阅

[在析构函数中进行终结清理的惯用法](../../idioms/dtor-finally.md)

RAII 是 C++ 中的常见模式：
[cppreference.com](http://en.cppreference.com/w/cpp/language/raii)、
[wikipedia][wikipedia]。

[wikipedia]: https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization

[风格指南条目](https://doc.rust-lang.org/1.0.0/style/ownership/raii.html)
（目前只是一个占位符）。
