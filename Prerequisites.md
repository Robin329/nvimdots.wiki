## SSH key configuration for github (Optional)

This step is only required if you want to use SSH to clone and update plugins.

1. Add your ssh key to github account: [adding-a-new-ssh-key-to-your-github-account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
2. Configure your ssh key, add follow content to `~/.ssh/config`
```
Host github
    Hostname github.com
    User git
    IdentityFile ~/.ssh/id_rsa.pub # your SSH public key file
```

## Neovim base installation for archlinux

```shell
# lazygit required by tui git operations
# ripgrep required by telescope word search engine
# zoxide required by telescope-zoxide
# sqlite required by telescope-frecency
# fd required by telescope file search engine
# yarn required by markdown preview
# nerd-fonts-jetbrains-mono required by devicons and neovide font
# lldb for lldb-vscode required by debug c/cpp/rust program
# nvm for node version manager
# go required by efm installation
# make required by fzf
# unzip required by mason
# neovim version >= 0.7
paru -S git lazygit zoxide ripgrep sqlite fd yarn nerd-fonts-jetbrains-mono lldb nvm go make unzip neovim

# nodejs required by github-copilot
# node version should be latest LTS (version < 18)
nvm install 16
nvm use 16

# for neovim python module
pip install neovim --user

# install
if command -v curl >/dev/null 2>&1; then
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/ayamir/nvimdots/HEAD/install/install.sh)"
else
    bash -c "$(wget -O- https://raw.githubusercontent.com/ayamir/nvimdots/HEAD/install/install.sh)"
fi
```

Other GNU/Linux distros and macOS also need packages listed above, please ensure you installed all of them before you use this config.

It's so appreciated that you can edit this wiki and add your distro's installation guide!

### Optional packages
Some languages require _parser generator_ support from the `tree-sitter` executable _(that is, `:TSInstallFromGrammar`)_. You should install the executable using your preferred package manager.

Depending on the platform, the package name can be `tree-sitter` or `tree-sitter-cli`. If installing one of them has no effect, the other should be used. For example:
```shell
brew install tree-sitter
yarn global add tree-sitter-cli
cargo install tree-sitter-cli
```

## Recommended Terminals
[wezterm](https://wezfurlong.org/wezterm/), [kitty](https://sw.kovidgoyal.net/kitty/)

```shell
sudo pacman -S wezterm kitty
```

You need to set `nerd font`(such as `JetBrainsMono Nerd Font`) as your terminal font to show icons. 

## Recommended GUI apps
[neovide](https://github.com/neovide/neovide), [goneovim](https://github.com/akiyosi/goneovim), [nvui](https://github.com/rohit-px2/nvui)

```shell
paru -S neovide goneovim-git nvui
```
## Tools for plugins

- For [mason](https://github.com/williamboman/mason.nvim/blob/main/PACKAGES.md), you need to install corresponding language server use it.

+ `:MasonInstall rust-analyzer` for `rust`
+ `:MasonInstall json-lsp` for `json`

The default html server has bug which does not support embeded javascript completion. 

So you need to install [vscode-html-languageserver-bin](https://github.com/vscode-langservers/vscode-html-languageserver-bin) manually which will be started when you open `html` file.

```
npm i -g vscode-html-languageserver-bin
```

- For [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages), ensure installed parsers are configured at `lua/modules/editor/config.lua/config.nvim_treesitter()`, you can add or remove parsers on your own demand.

- For [efm-langserver](https://github.com/mattn/efm-langserver), you need to install itself and format/lint tools manually.

All of format/lint tools is configured [here](https://github.com/ayamir/nvimdots/blob/main/lua/modules/configs/completion/lsp.lua#L127).
You can use `:MasonInstall` to install them easily.

+ `:MasonInstall efm` for `efm`
+ `:MasonInstall vint` for `vimscript`
+ `:MasonInstall stylua` for `lua`
+ `:MasonInstall clang-format` for `c/cpp`
+ `:MasonInstall black` for `python`
+ `:MasonInstall eslint` for `ts/js`
+ `:MasonInstall prettier` for `vue/ts/js/html/yaml/css/scss/markdown`
+ `:MasonInstall shfmt` for `shell`
+ `:MasonInstall shellcheck` for `shell`

You can use `FormatToggle` command to enable/disable format-on-save which is enabled by default.

Also, you can disable format-on-save for specific workspace by add its path in `lua/core/settings.lua`.

You can use `:checkhealth` command to check whether all modules works or not.

You can configure these tools in your own habit like `.eslintrc.js` and `.prettierrc.json`.
