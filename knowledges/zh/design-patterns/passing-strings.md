# 传递字符串

## 描述

向 FFI 函数传递字符串时，应遵循以下四条原则：

1. 使拥有所有权的字符串的生命周期尽可能长。
2. 在转换过程中尽量减少 `unsafe` 代码。
3. 如果 C 代码可能会修改字符串数据，请使用 `Vec` 而不是 `CString`。
4. 除非外部函数 API 明确要求，否则不应将字符串的所有权转移给被调用方。

## 动机

Rust 通过 `CString` 和 `CStr` 类型内置了对 C 风格字符串的支持。然而，在从 Rust 函数向外部函数调用传递字符串时，可以采取多种不同的方式。

最佳实践很简单：以尽量减少 `unsafe` 代码的方式使用 `CString`。不过，另一个需要注意的要点是*该对象必须存活足够长的时间*，也就是说应当最大化其生命周期。此外，文档中明确指出，修改后再对 `CString` 进行“往返转换（round-tripping）”属于未定义行为（UB），因此在那种情况下需要额外处理。

## 代码示例

```rust,ignore
pub mod unsafe_module {

    // other module content

    extern "C" {
        fn seterr(message: *const libc::c_char);
        fn geterr(buffer: *mut libc::c_char, size: libc::c_int) -> libc::c_int;
    }

    fn report_error_to_ffi<S: Into<String>>(err: S) -> Result<(), std::ffi::NulError> {
        let c_err = std::ffi::CString::new(err.into())?;

        unsafe {
            // SAFETY: calling an FFI whose documentation says the pointer is
            // const, so no modification should occur
            seterr(c_err.as_ptr());
        }

        Ok(())
        // The lifetime of c_err continues until here
    }

    fn get_error_from_ffi() -> Result<String, std::ffi::IntoStringError> {
        let mut buffer = vec![0u8; 1024];
        unsafe {
            // SAFETY: calling an FFI whose documentation implies
            // that the input need only live as long as the call
            let written: usize = geterr(buffer.as_mut_ptr(), 1023).into();

            buffer.truncate(written + 1);
        }

        std::ffi::CString::new(buffer).unwrap().into_string()
    }
}
```

## 优点

上述示例的写法确保了：

1. `unsafe` 代码块尽可能小。
2. `CString` 存活的时间足够长。
3. 尽可能始终传播类型转换中的错误。

一个常见的错误（常见到文档里都专门提到了）是在第一个代码块中没有将变量绑定保存下来：

```rust,ignore
pub mod unsafe_module {

    // other module content

    fn report_error<S: Into<String>>(err: S) -> Result<(), std::ffi::NulError> {
        unsafe {
            // SAFETY: whoops, this contains a dangling pointer!
            seterr(std::ffi::CString::new(err.into())?.as_ptr());
        }
        Ok(())
    }
}
```

这段代码会导致悬垂指针，因为创建指针并不会延长 `CString` 的生命周期（不像创建引用那样）。

另一个经常被提出的问题是，初始化一个 1k 大小的全零向量似乎很“慢”。不过，较新版本的 Rust 实际上会将该宏优化为对 `zmalloc` 的调用，这意味着它的速度取决于操作系统返回清零内存的速度（这非常快）。

## 缺点

无？
