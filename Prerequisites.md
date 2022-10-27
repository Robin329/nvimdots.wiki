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
# ripgrep required by telescope-zoxide
# sqlite required by telescope-frecency
# fd required by telescope file search engine
# yarn required by markdown preview
# nerd-fonts-jetbrains-mono required by devicons and neovide font
# lldb for lldb-vscode required by debug c/cpp/rust program
# nvm for node version manager
# neovim version >= 0.7
paru -S git lazygit zoxide ripgrep sqlite fd yarn nerd-fonts-jetbrains-mono lldb nvm neovim

# nodejs required by github-copilot
# node version should be latest LTS (version < 18)
nvm install --lts
nvm use --lts

# for neovim python module
pip install neovim --user

# install
if command -v curl >/dev/null 2>&1; then
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/ayamir/nvimdots/HEAD/install/install.sh)"
else
    bash -c "$(wget -O- https://raw.githubusercontent.com/ayamir/nvimdots/HEAD/install/install.sh)"
fi
```
## Recommended Terminals
[alacritty](https://github.com/alacritty/alacritty), [kitty](https://sw.kovidgoyal.net/kitty/), [wezterm](https://wezfurlong.org/wezterm//)

```shell
sudo pacman -S alacritty kitty wezterm
```

## Recommended GUI apps
[neovide](https://github.com/neovide/neovide), [goneovim](https://github.com/akiyosi/goneovim), [nvui](https://github.com/rohit-px2/nvui)

```shell
paru -S neovide goneovim-git nvui
```
## Tools for plugins

- For [mason](https://github.com/williamboman/mason.nvim/blob/main/PACKAGES.md), you
  need to install corresponding language server use it.

The default html server has bug which does not support embeded javascript completion. So you need to install another server manually which will be started when you open `html` file.

```
npm i -g vscode-html-languageserver-bin
```

- For [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages), ensure installed parsers are configured [here](https://github.com/ayamir/nvimdots/blob/f593682b349f69a468bfeb6cd1eb87f810b8a37f/lua/modules/editor/config.lua#L19-L37), you can add or remove parsers on your own demand.

- For [efm-langserver](https://github.com/mattn/efm-langserver), you need to install itself and format/lint tools manually.

All of format/lint tools is configured [here](https://github.com/ayamir/nvimdots/blob/main/lua/modules/completion/lsp.lua#L265).
You can use `:MasonInstall` to install them easily.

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

**Please ensure all of tools installed above can be found in `PATH`**.

You can configure these tools in your own habit like `.eslintrc.js` and `.prettierrc.json`.

Recommanded way to set **PATH** variable is export it in your `~/.profile` like this:

```shell
export LOCAL_BIN="$HOME/.local/bin"

export GOROOT="/usr/lib/go"
export GOPATH="$HOME/go"
export GOBIN="$HOME/go/bin"

export HS_BIN="$HOME/.cabal/bin"

export NPM_BIN="$HOME/.npm-global/bin"

export KT_BIN="$HOME/.kotlin/bin"

export RS_BIN="$HOME/.cargo/bin"

export JAVA_HOME="/usr/lib/jvm/default"

export BENTO_BIN="$HOME/.local/share/bento4/bin"

export ROFI_BIN="$HOME/.config/rofi/bin"

export PATH=$LOCAL_BIN:$GOBIN:$HS_BIN:$NPM_BIN:$RS_BIN:$JAVA_HOME:$BENTO_BIN:$ROFI_BIN:$PATH
```