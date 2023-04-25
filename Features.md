[1. Crate](Features#1-tests_bin-crate)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.1. Organize your unit tests with one relative path.](Features#11-organize-your-unit-tests-with-one-relative-path)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.2. Automatically create your unit tests module name.](Features#12-automatically-create-your-unit-tests-module-name)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.3. Add attribute macro directly above your item for easier unit tests tracking.](Features#13-add-attribute-macro-directly-above-your-item-for-easier-unit-tests-tracking)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.4. Work with rust-analyzer to run your tests.](Features#14-work-with-rust-analyzer-to-run-your-tests)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.5. Unit tests folder path is customizable.](Features#15-unit-tests-folder-path-is-customizable)<br>
[2. Extension](Features#2-rust-tests-bin-extension)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.1. Shortcut to create new unit tests file in bin folder.](Features#21-shortcut-to-create-new-unit-tests-file-in-bin-folder)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.2. Open your unit tests files directly from your code.](Features#22-open-your-unit-tests-files-directly-from-your-code)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.3. Shortcuts to rename and delete unit tests file.](Features#23-shortcuts-to-rename-and-delete-unit-tests-file)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.4. Customizable new unit tests file template.](Features#24-customizable-new-unit-tests-file-template)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.5. Lots of settings to fit your taste.](Features#25-lots-of-settings-to-fit-your-taste)<br>


## 1. `tests_bin` crate
### 1.1. Organize your unit tests with one relative path.
Without `tests_bin`, the module [path](https://doc.rust-lang.org/reference/items/modules.html#the-path-attribute) attribute is always relative to the Rust code file. With big projects with a lot of hierarchy, it becomes confusing when you want to put your unit tests outside your `src` folder and refactoring / moving code might break the path link.

With `tests_bin`, path are always relative to the `bin` folder (by default it is `tests/unit`). Since it always start with the same path, moving and refactoring code never break the path link.

Example for a file located at `src/frame/display/linux/x11/frame.rs` that link to `tests/unit`.
```rust
// Without tests_bin
#[path = "../../../../../tests/unit/foo.rs"] 
mod foo_tests;
pub fn foo() {}

// With tests_bin
#[unit_tests("foo.rs")]
pub fn foo() {}
```
### 1.2. Automatically create your unit tests module name.
`tests_bin` automatically generate the unit tests module name if not specified in 2nd argument.
```rust
// Will create a module named pub_fn_foo.
#[unit_tests("foo.rs")]
pub fn foo() {}

// Will create a module named foo_tests.
#[unit_tests("foo.rs", "foo_tests")]
pub fn foo() {}
```

### 1.3. Add attribute macro directly above your item for easier unit tests tracking.
Is this function / item tested? Is this section tested? The `#[unit_tests()]` attribute makes it easier to see which section is tested and which isn't.

*It also prevent code cluttering :*
```rust
// Without tests_bin
pub fn add(left:usize, right:usize) -> usize {
    left + right
}

#[cfg(test)]
module test_add{
    #[test]
    fn test_add() {
        assert(add(1,2) == 3);
    }
    
}

// With tests_bin
#[unit_tests("test_add.rs")]
pub fn add(left:usize, right:usize) -> usize {
    left + right
}
```


### 1.4. Work with rust-analyzer to run your tests.
rust-analyzer `> Run Tests | Debug` automatically appear above macro. *(Open file and rename file are supplied by extension).*
![](https://raw.githubusercontent.com/NickelAngeStudio/tests_bin/main/tests_bin_ext.png)

### 1.5. Unit tests folder path is customizable.
The default `tests/unit` folder can be changed. [See here](Customization)

## 2. `rust-tests-bin` extension

### 2.1. Shortcut to create new unit tests file in bin folder.
Extension automatically detect if unit tests file exists and show a shortcut to create it if file is missing. Upon creation, the new unit tests will be filled from a [customizable](Customization) template and the name of the file will be automatically written in the macro. Newly created file are automatically opened withing VSCode so you can code your tests right away.

### 2.2. Open your unit tests files directly from your code.
If your unit tests file already exists, the extension will show a shortcut to open it above your macro declaration in your code.

### 2.3. Shortcuts to rename and delete unit tests file.
If your unit tests file already exists, extension can also offer options to rename and delete file. By default, `Delete file` option is hidden and need to be toggled via extension settings or by clicking on `tests_bin` in the status bar.

Renaming file will automatically move the file to the new location and clean up empty folder which is great during refactoring.

### 2.4. Customizable new unit tests file template.

In the extension settings, you can define a `.rs` file that the content will be copied into new unit tests file.

### 2.5. Lots of settings to fit your taste.
![](https://github.com/NickelAngeStudio/tests_bin/blob/main/ext_settings.png?raw=true)
