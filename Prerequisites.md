## SSH key configuration for github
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
# gitui required by tui git operations
# ripgrep required by telescope word search engine
# ripgrep required by telescope-zoxide
# sqlite required by telescope-frecency
# fd required by telescope file search engine
# yarn required by markdown preview
# nerd-fonts-jetbrains-mono required by devicons and neovide font
# lldb for lldb-vscode required by debug c/cpp/rust program
# neovim version >= 0.7
paru -S git gitui zoxide ripgrep sqlite fd yarn nerd-fonts-jetbrains-mono lldb neovim

# nodejs required by github-copilot
# node version should be latest LTS

paru -S nodejs

# for neovim python module
pip install neovim --user

# clone
git clone git@github.com:ayamir/nvimdots.git ~/.config/nvim

# sync plugins(maybe need multiple times)
nvim +PackerSync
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

- For [nvim-lsp-installer](https://github.com/williamboman/nvim-lsp-installer#available-lsps), you
  need to install corresponding language server use it.

The default html server has bug which does not support embeded
javascript completion. So you need to install another server manually.

```
npm i -g vscode-html-languageserver-bin
```

- For [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages), ensure installed parsers are configured [here](https://github.com/ayamir/nvimdots/blob/f593682b349f69a468bfeb6cd1eb87f810b8a37f/lua/modules/editor/config.lua#L19-L37), you can add or remove parsers on your own demand.

- For [efm-langserver](https://github.com/mattn/efm-langserver), you need to install itself and format/lint tools manually.

```shell
# efm-langserver itself
go install github.com/mattn/efm-langserver@latest
# clangformat for c/cpp etc
sudo pacman -S clang
# goimports, staticcheck for golang
go install golang.org/x/tools/...@latest
# stylua for lua
paru -S stylua
# black for python
sudo pacman -S python-black
# rustfmt
sudo pacman -S rustup
# on the stable toolchain
rustup component add rustfmt
# on the nightly toolchain
rustup component add rustfmt --toolchain nightly
# prettier, eslint for markdown/html/css/yaml etc
sudo pacman -S prettier
sudo pacman -S eslint
# shellcheck shfmt for shell
sudo pacman -S shfmt
paru -S shellcheck-bin
# vint for vim
sudo pacman -S vint
```
You can use `FormatToggle` command to enable/disable format-on-save which is enabled by default.

Also, you can disable format-on-save for specific workspace by add its absolute path in `format_disabled_dirs.txt` in new line.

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