[1. Changing the default bin folder.](Customization#1-changing-the-default-bin-folder)<br>
[2. Defining a new template for new unit tests file](Customization#2-defining-a-new-template-for-new-unit-tests-file)

(Explain how to change base folder and default template)

## 1. Changing the default bin folder.
By default, `tests_bin` places the tests in `tests/unit` folder. You can change that by inserting this value in the `[env]` section of your [.cargo/config.toml](https://doc.rust-lang.org/cargo/reference/config.html).
```
tests_bin-folder = { value = "new_path", force = true }
```

The new folder value is always relative to the Rust project folder. For example, default folder is : 
```
tests_bin-folder = { value = "tests/unit", force = true }
```

## 2. Defining a new template for new unit tests file
The extension allow the use of a template file that it copy content from into new unit tests file.

Go to the extension settings (either via click `tests_bin` in the status bar or by using preferences > settings) and look for the `Rust-tests-bin › New File: Content Path` setting. 

Click on `Click here to select file` link and select any rust file to be copied from.