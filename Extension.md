## Extension Marketplace
You can see the extension marketplace [here](). It is free and will remain free.

## Extension Settings
This extension contributes the following settings:

- `rust-tests-bin.behavior.openAfterCreate` : Enable/Disable file opening after creation.
- `rust-tests-bin.behavior.openAfterRename` : Enable/Disable file opening after renaming.
- `rust-tests-bin.behavior.deleteEmptyFolder` : Enable/Disable deletion of empty folder after rename/delete.
- `rust-tests-bin.display.showRenameFile` : Show/Hide `Rename file` shortcut.
- `rust-tests-bin.display.showDeleteFile` : Show/Hide `Delete file` shortcut.
- `rust-tests-bin.display.shortcutDisplay` : Select how shortcut icon and text are displayed.
- `rust-tests-bin.display.showInStatusBar` : Show/Hide `tests_bin` in status bar (reload required).
- `rust-tests-bin.display.showCodeLens` : Show/Hide all shortcuts above `tests_bin` macros.
- `rust-tests-bin.newFile.contentPath` : Path to the file whose content are copied in new unit tests file.

## Known Issues

- `Open tests_bin base folder in explorer` : Option is removed from Windows since command `revealFileInOS` act differently on Windows.  