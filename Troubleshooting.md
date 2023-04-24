### 1. module is not supported in `trait`s or `impl`s
Unit tests modules cannot be written directly in impl{} section.
<br>
*Instead of*
```rust
struct foo{}
impl foo {
    #[unit_tests("foo.rs")] // <<<<< This cause the error.
    pub fn new(){}
}
```
*Do*
```rust
struct foo{}
#[unit_tests("foo.rs")] // <<<<<< Put attribute above impl.
impl foo {
    pub fn new(){}
}
```