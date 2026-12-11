# 可调试性


<a id="c-debug"></a>
## 所有公开类型都实现 `Debug` (C-DEBUG)

即使有例外，也极为罕见。


<a id="c-debug-nonempty"></a>
## `Debug` 输出永远不为空 (C-DEBUG-NONEMPTY)

即使对于概念上为空的值，`Debug` 的表示形式也永远不应为空。

```rust
let empty_str = "";
assert_eq!(format!("{:?}", empty_str), "\"\"");

let empty_vec = Vec::<bool>::new();
assert_eq!(format!("{:?}", empty_vec), "[]");
```
