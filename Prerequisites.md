## Neovim base installation for archlinux

```shell
# gitui required by tui git operations
# ripgrep required by telescope word search engine
# ripgrep required by telescope-zoxide
# sqlite required by telescope-frecency
# fd required by telescope file search engine
# yarn required by markdown preview
# nerd-fonts-ibm-plex-mono required by devicons
sudo pacman -S git gitui zoxide ripgrep sqlite fd yarn nerd-fonts-ibm-plex-mono

# nodejs, neovim-git required by copilot.
# neovim version >= 0.6
yay -S nodejs neovim-git

# for neovim python module
pip install neovim --user

# clone
git clone https://github.com/ayamir/nvimdots ~/.config/nvim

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

- For [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages), all maintained parser will be installed by default.

- For [efm-langserver](https://github.com/mattn/efm-langserver#installation), you need to install itself and format tools manually:

```shell
# efm itself
go install github.com/mattn/efm-langserver@latest
# clangformat for c/cpp etc
sudo pacman -S clang
# goimports, staticcheck for golang
go install golang.org/x/tools/...@latest
sudo pacman -S staticcheck
# lua-format for lua
paru -S lua-format-git
# black, isort, flake8, mypy for python
pip install black isort flake8 mypy --user
# rustfmt
sudo pacman -S rustup
# on the stable toolchain
rustup component add rustfmt
# on the nightly toolchain
rustup component add rustfmt --toolchain nightly
# prettier for markdown/html/css/yaml etc
# eslint for js/ts
sudo pacman -S prettier eslint
# shellcheck shfmt for shell
sudo pacman -S shellcheck shfmt
# vint for vimscript
pip install vim-vint --user
```