[1. module is not supported in `trait`s or `impl`s](#1-module-is-not-supported-in-traits-or-impls)

### 1. module is not supported in `trait`s or `impl`s
**Cause :** Unit tests macro written directly in impl{} section.<br>
**Solution :** Put macro above impl{}.<br>
**Example**
<br>
```rust
// Incorrect
struct foo{}
impl foo {
    #[unit_tests("foo.rs")] // <<<<< This cause the error when used in impl.
    pub fn new(){}
}
```
```rust
// Correct
struct foo{}
#[unit_tests("foo.rs")] // <<<<<< Put attribute above impl.
impl foo {
    pub fn new(){}
}
```