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

## Formatter choice when save file

![图片](https://user-images.githubusercontent.com/61657399/159196234-26cf7c31-63a7-4d07-94d1-5915ecc81389.png)

If the `lsp` server you installed has format function and the corresponding `efmls` is also configured, you will see formatter choice when you save file.

There are 2 choices:

1. If you want to use the `lsp` server's function, you can comment corresponding `efmls` configuration to disable it like this: https://github.com/ayamir/nvimdots/blob/5177255cb8d07117cd414cad08b01ca255a708c5/lua/modules/completion/lsp.lua#L315.

2. If you want to use the configured `efmls` tool's function, you can disable corresponding `lsp` server's format function like this: https://github.com/ayamir/nvimdots/blob/5177255cb8d07117cd414cad08b01ca255a708c5/lua/modules/completion/lsp.lua#L203-L209.

## Use `Tab` and `S-Tab` to jump in snippets instead of `<C-l>` and `<C-h>`

Modify https://github.com/ayamir/nvimdots/blob/main/lua/modules/completion/config.lua#L265-L294 to following then execute `PackerSync`

```lua
			["<Tab>"] = cmp.mapping(function(fallback)
				if cmp.visible() then
					cmp.select_next_item()
				elseif require("luasnip").jumpable(-1) then
					vim.fn.feedkeys(t("<Plug>luasnip-expand-or-jump"), "")
				else
					fallback()
				end
			end, { "i", "s" }),
			["<S-Tab>"] = cmp.mapping(function(fallback)
				if cmp.visible() then
					cmp.select_prev_item()
				elseif require("luasnip").expand_or_jumpable() then
					vim.fn.feedkeys(t("<Plug>luasnip-jump-prev"), "")
				else
					fallback()
				end
			end, { "i", "s" }),
```

## Copilot setup.

Make sure your github account is signed up for [copilot](https://copilot.github.com/).

Then use `Copilot setup` command to setup.

## Add snippets

I just copy `friendly-snippets`'s `package.json` to `my-snippets` directory.

So you need add your snippets follow these steps:

1. Check the language's snippet file place defined in `package.json`.

![go.json place](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170133.png)

2. So create `snippets/go.json` and fill content like this:

`touch snippets/go.json`

![go.json content](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170354.png)

3. Finally, check the new snippets!

![result](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170622.png)

## Sqlite on windows

On windows system, sqlite.lua failed to load because of lack of sqlite3.dll. To solve this problem, one can change the line locate in `lua/modules/tools/config.lua`:
```lua
vim.cmd [[packadd sqlite.lua]]
```
to:
```lua
vim.cmd [[
    let g:sqlite_clib_path = 'path/to/sqlite3.dll'
    packadd sqlite.lua
]]
```
+ NOTE: You can download precompiled sqlite from [here](https://www.sqlite.org/download.html)

## LSP server start failed

You need to use the latest LTS version (such as `v16.13.2`) to make sure `LSP` installed from `npm` works normally.

Relevant debug info is located in `~/.cache/nvim/lsp.log`.

You can use `tail ~/.cache/nvim/lsp.log` to check latest error info.

## Change dashboard startup image

1. Prepare your original image.
2. Use [ascii-image-converter](https://github.com/TheZoraiz/ascii-image-converter) convert it to ascii image.
3. Copy output to `lua/core/init.lua`'s `vim.g.dashboard_custom_header`.
4. Restart neovim.

## Stop auto change directory

comment this line then restart nvim.
https://github.com/ayamir/nvimdots/blob/main/lua/core/event.lua#L37

## Debug for c/cpp

Make sure first use `g++` or `clang++` with `-g` flag to get executable `a.out` file.

## Remove `nvimdots`

```shell
rm -rf ~/.config/nvim
rm -rf ~/.local/share/nvim
```