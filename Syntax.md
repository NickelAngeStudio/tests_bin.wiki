[1. With an item](#1-with-an-item)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.1. Syntax](#11-syntax)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.2. Examples](#12-examples)<br>
[2. Without an item](#2-without-an-item)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.1. Syntax](#21-syntax)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.2. Examples](#22-examples)<br>
[3. File path](#3-file-path)<br>

The `tests_bin` crate provides 2 macro for your unit tests. Their usage differ upon if it is for an [item](https://doc.rust-lang.org/reference/items.html) or not.

## 1. With an [item](https://doc.rust-lang.org/reference/items.html)
When you want to define unit tests for an item such as a function, a struct, an impl, etc... you should use the `#[unit_tests)]` attribute macro.

### 1.1. Syntax
`#[unit_tests("relative_path.rs" {, "module name"})]`<br>`item`<br>
<sub>*The element in `{}` are optional. The extension `.rs` is required.*</sub>

### 1.2. Examples
> Defining unit tests for a function.
> ```rust
> // This will generate a test module named `pub_fn_add_usize`
> #[unit_tests("add.rs")]
> pub fn add(left : usize, right : usize) -> usize {
>     left+right
> }
> ```

> Defining unit tests for struct with a defined module named `circle_module`.
> ```rust
> // This will generate a test module named `circle_module`
> /// This struct is used to calculate circle circumference.
> #[unit_tests("circle.rs", "circle_module")]
> pub struct Circle {
>     radius : f32,
> }
> ```

## 2. Without an [item](https://doc.rust-lang.org/reference/items.html)
When you want to define unit tests anywhere or just use it at the top of the code, you should use the `unit__tests!()` *(double underscore)* macro.

### 2.1. Syntax
`unit__tests!("relative_path.rs" {, "module name"});`<br>
<sub>*The element in `{}` are optional. The extension `.rs` is required.*</sub>


### 2.2. Examples
> Defining unit tests at the top of code.
> ```rust
> use tests_bin::unit__tests;
> // This will generate a module named `add_rs`
> unit__tests!("add.rs");
> ```

> Defining unit tests at the top of code with a module name
> ```rust
> use tests_bin::unit__tests;
> // This will give a module named `operation_add`
> unit__tests!("add.rs", "operation_add");
> ```


## 3. File path
File path can include sub-folder separated by `/`. Filename must always include `.rs` extension.

Example
```rust
// This would target `tests/unit/calc/operation/add.rs`
#[unit_tests("calc/operation/add.rs")]
```

