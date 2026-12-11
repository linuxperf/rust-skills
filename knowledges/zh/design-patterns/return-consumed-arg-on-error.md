# 出错时返还被消费的参数

## 描述

如果一个可能失败的函数消费（移动）了某个参数，在发生错误时应将该参数包含在错误值中返还给调用方。

## 示例

```rust
pub fn send(value: String) -> Result<(), SendError> {
    println!("using {value} in a meaningful way");
    // Simulate non-deterministic fallible action.
    use std::time::SystemTime;
    let period = SystemTime::now()
        .duration_since(SystemTime::UNIX_EPOCH)
        .unwrap();
    if period.subsec_nanos() % 2 == 1 {
        Ok(())
    } else {
        Err(SendError(value))
    }
}

pub struct SendError(String);

fn main() {
    let mut value = "imagine this is very long string".to_string();

    let success = 's: {
        // Try to send value two times.
        for _ in 0..2 {
            value = match send(value) {
                Ok(()) => break 's true,
                Err(SendError(value)) => value,
            }
        }
        false
    };

    println!("success: {success}");
}
```

## 动机

当发生错误时，你可能希望尝试某种替代方案，或者在函数具有非确定性时重试操作。但如果参数总是被直接消费掉，你就不得不在每次调用前先克隆一份，这非常低效。

标准库在例如 `String::from_utf8` 方法中就采用了这种方式。当传入的 vector 不包含有效的 UTF-8 字节序列时，会返回一个 `FromUtf8Error`。你可以通过 `FromUtf8Error::into_bytes` 方法取回原来的 vector。

## 优点

由于尽可能通过移动来传递参数，因此性能更好。

## 缺点

错误类型会稍微复杂一些。
