## Clipboard for WSL2 users

Please refer to [it](https://github.com/neovim/neovim/wiki/FAQ#how-to-use-the-windows-clipboard-from-wsl) and add `win32yank.exe` to your path.

Then uncomment [this line](https://github.com/ayamir/nvimdots/blob/4ed10ccc71937cc86460f23da5ec646eec32125f/lua/core/init.lua#L147).

## Wrong configuration may invoke the dialog asking for deleting all plugins

Input `n` and `<CR>`

## LSP servers don't autostart.

Please check [this](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md) to make sure your directory can be detected as a working directory.

For example (gopls):

Your root directory need a `go.mod` and your `.go` file need to be created
first. Then LSP will autostart when you edit `.go` file next time.

## Copilot setup.

Make sure your github account is signed up for [copilot](https://copilot.github.com/).

Then use `Copilot setup` command to setup.
