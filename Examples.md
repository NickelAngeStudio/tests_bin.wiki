[1. With an item](#1-with-an-item)<br>
[2. Without an item](#2-without-an-item)<br>

## 1. With an [item](https://doc.rust-lang.org/reference/items.html)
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