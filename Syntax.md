The `tests_bin` crate provides 2 macro for your unit tests. Their usage differ upon if it is for an [item](https://doc.rust-lang.org/reference/items.html) or not.

## With an [item](https://doc.rust-lang.org/reference/items.html)
When you want to define unit tests for an item such as a function, a struct, an impl, etc... you should use the `#[unit_tests)]` attribute macro.

### Syntax
`#[unit_tests("relative_path.rs" {, "module name"})]`<br>`item`<br>
<sub>*The element in `{}` are optional. The extension `.rs` is required.*</sub>

### Examples
> Defining unit tests for a function.
> ```rust
> #[unit_tests("add.rs")]
> pub fn add(left : usize, right : usize) -> usize {
>     left+right
> }
> ```

> Defining unit tests for struct with a defined module named `circle_module`.
> ```rust
> /// This struct is used to calculate circle circumference.
> #[unit_tests("circle.rs", "circle_module")]
> pub struct Circle {
>     radius : f32,
> }
> ```


Without [item](https://doc.rust-lang.org/reference/items.html) : `unit__tests!("relative_path.rs" {, "module name"});`<br>
<sub>*The element in `{}` are optional. The extension `.rs` is required.*</sub>