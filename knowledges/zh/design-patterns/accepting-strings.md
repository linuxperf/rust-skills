# 接收字符串

## 描述

通过 FFI 使用指针接收字符串时，应当遵循两条原则：

1. 保持外部字符串处于“借用”状态，而不是直接复制它们。
2. 尽量减少将 C 风格字符串转换为原生 Rust 字符串所涉及的复杂度和 `unsafe` 代码量。

## 动机

C 语言中使用的字符串与 Rust 中的字符串具有不同的行为，具体表现为：

- C 字符串以空字节（null）结尾，而 Rust 字符串显式存储其长度
- C 字符串可以包含任意非零字节，而 Rust 字符串必须是有效的 UTF-8
- C 字符串通过 `unsafe` 指针操作来访问和修改，而与 Rust 字符串的交互则通过安全方法进行

Rust 标准库提供了与 Rust 的 `String` 和 `&str` 对应的 C 风格类型，分别称为 `CString` 和 `&CStr`，它们使我们能够避免在 C 字符串与 Rust 字符串之间转换时引入大量复杂性和 `unsafe` 代码。

`&CStr` 类型还允许我们直接操作借用数据，这意味着在 Rust 和 C 之间传递字符串是一个零成本操作。

## 代码示例

```rust,ignore
pub mod unsafe_module {

    // other module content

    /// Log a message at the specified level.
    ///
    /// # Safety
    ///
    /// It is the caller's guarantee to ensure `msg`:
    ///
    /// - is not a null pointer
    /// - points to valid, initialized data
    /// - points to memory ending in a null byte
    /// - won't be mutated for the duration of this function call
    #[no_mangle]
    pub unsafe extern "C" fn mylib_log(msg: *const libc::c_char, level: libc::c_int) {
        let level: crate::LogLevel = match level { /* ... */ };

        // SAFETY: The caller has already guaranteed this is okay (see the
        // `# Safety` section of the doc-comment).
        let msg_str: &str = match std::ffi::CStr::from_ptr(msg).to_str() {
            Ok(s) => s,
            Err(e) => {
                crate::log_error("FFI string conversion failed");
                return;
            }
        };

        crate::log(msg_str, level);
    }
}
```

## 优点

上述示例的写法确保了：

1. `unsafe` 块尽可能小。
2. 具有“未追踪”生命周期的指针转换成了“受追踪”的共享引用。

再来看一种替代写法，其中字符串被实际复制了一份：

```rust,ignore
pub mod unsafe_module {

    // other module content

    pub extern "C" fn mylib_log(msg: *const libc::c_char, level: libc::c_int) {
        // DO NOT USE THIS CODE.
        // IT IS UGLY, VERBOSE, AND CONTAINS A SUBTLE BUG.

        let level: crate::LogLevel = match level { /* ... */ };

        let msg_len = unsafe { /* SAFETY: strlen is what it is, I guess? */
            libc::strlen(msg)
        };

        let mut msg_data = Vec::with_capacity(msg_len + 1);

        let msg_cstr: std::ffi::CString = unsafe {
            // SAFETY: copying from a foreign pointer expected to live
            // for the entire stack frame into owned memory
            std::ptr::copy_nonoverlapping(msg, msg_data.as_mut(), msg_len);

            msg_data.set_len(msg_len + 1);

            std::ffi::CString::from_vec_with_nul(msg_data).unwrap()
        }

        let msg_str: String = unsafe {
            match msg_cstr.into_string() {
                Ok(s) => s,
                Err(e) => {
                    crate::log_error("FFI string conversion failed");
                    return;
                }
            }
        };

        crate::log(&msg_str, level);
    }
}
```

这段代码在两个方面不如原始版本：

1. 它包含多得多的 `unsafe` 代码，更重要的是，它必须维护更多的不变量。
2. 由于涉及大量算术计算，这个版本中存在一个会导致 Rust `undefined behaviour`（未定义行为）的 bug。

这里的 bug 是一个简单的指针算术错误：字符串被复制了全部 `msg_len` 个字节，但末尾的 `NUL` 终止符却没有被复制。

接着，该 `Vec` 的长度被直接*设置（set）*为了*带零填充字符串*的长度——而不是*调整大小（resized）*到该长度（后者会在末尾补零）。结果，该 `Vec` 的最后一个字节是未初始化内存。当代码块底部创建 `CString` 时，它对该 `Vec` 的读取将会导致 `undefined behaviour`！

与许多类似问题一样，这种 bug 很难追踪。有时它会因为字符串不是 `UTF-8` 而 panic，有时会在字符串末尾多出一个奇怪的字符，有时则会直接彻底崩溃。

## 缺点

无？
