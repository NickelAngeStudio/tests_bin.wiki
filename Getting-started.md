[1. Installing `tests_bin` crate](#1-installing-tests_bin-crate)<br>
[2. Installing the Visual Studio Code extension](#2-installing-the-visual-studio-code-extension)<br>

## 1. Installing `tests_bin` crate
To get started, you first need to add the `tests_bin` crate to your Rust project.<br><br>
You can do so by running the command below at the base of your Rust project.
```
cargo add tests_bin
```

Or add the following line to your Cargo.toml (make sure to use the latest version):
```
tests_bin = "1.0.0"
```

## 2. Installing the Visual Studio Code extension
Launch your VS Code Quick Open (Ctrl+P), paste the following command, and press enter.
```
ext install nas.rust-tests-bin
```

If this doesn't seem to do anything, search `NickelAngeStudio` in your VSCode extension  browser (Ctrl + Shift + X).

