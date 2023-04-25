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

### 2. expected one of `;` or `{`, found `.`
**Cause :** Module name parameter contains invalid character.<br>
**Solution :** Remove invalid character from module name parameter.<br>
**Example**
<br>
```rust
// Incorrect
#[unit_tests("foo.rs", "foo.rs")] // <<<<< The `.` in second parameter cause this issue.
struct foo{}
```
```rust
// Correct
struct foo{}
#[unit_tests("foo.rs", "foo_rs")] // <<<<< Changed `.` for underscore `_`.
struct foo{}
```