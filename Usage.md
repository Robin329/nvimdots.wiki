## Structure

`init.lua` is the kernel config file. It requires configuration in `lua`
directory.

- `lua` directory contains 3 parts.

  - `core` directory contains base configuration of neovim.

  - `keymap` directory contains keybindings of plugins.

  - `modules` directory contains 5 parts.

    - `completion` directory contains code completion's configuration.

    - `editor` directory contains plugins' configuration about editing.

    - `lang` directory contains plugins' configuration about specific language.

    - `tools` directory contains telescope and its extensions' configuration.

    - `ui` directory contains plugins' configuration about ui.

## How to customize

- Add plugin

  1. Determine this plugin belongs to what kind(completion, editor, lang, tools,
     ui).

  2. Add a list item in corresponding `plugins.lua`.

     For example, I want to add [edluffy/specs.nvim](https://github.com/edluffy/specs.nvim) to `editor` category.

     Then I need to modify `lua/modules/editor/plugins.lua`:

     ![add_plugin](https://s2.loli.net/2021/12/23/YfStnNgDjOWMJIB.png)

     (You should learn how to use [packer.nvim](https://github.com/wbthomason/packer.nvim) install and configure plugin on
     your own)

     I also need to modify `lua/modules/editor/config.lua`:

     ![add_config](https://s2.loli.net/2021/12/23/XTm3vGl1dxhSsty.png)

     Then press `<leader>ps`:

     ![packer_sync](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223162209.png)

     Then restart nvim to check this new plugin's effect.

- Remove plugin

  1. Determine this plugin belongs to what kind(completion, editor, lang, tools,
     ui).

  2. Remove its config located in corresponding `plugins.lua` and `config.lua`.

  3. Remove corresponding keymap if exists.

  4. Press `<leader>ps` to recompile.

- Modify keymap

  - For vanilla nvim's keymap

    modify `lua/core/mapping.lua`

  - For specific plugin's keymap

    modify `lua/keymap/init.lua`

- Modify event defined by `autocmd`

  modify `lua/core/event.lua`

- Modify vanilla nvim's options

  modify `lua/core/options.lua`

- Switch color scheme

  modify `lua/core/init.lua` [this line](https://github.com/ayamir/nvimdots/blob/7376570a2463cfaf8217b7a4f9be7e942e8c74b1/lua/core/init.lua#L157)

  `lualine`'s color scheme:

  1. check the scheme whether support `lualine` or not.
  2. modify `lua/modules/ui/config.lua`'s `lualine` section: [this line](https://github.com/ayamir/nvimdots/blob/7376570a2463cfaf8217b7a4f9be7e942e8c74b1/lua/modules/ui/config.lua#L106)

- Switch light/dark theme(if you use `edge` theme)

```shell
# To light
    sed -i "s/\=dark/\=light/g" ~/.config/nvim/lua/modules/ui/config.lua
    sed -i "s/onedark/onelight/g" ~/.config/nvim/lua/modules/ui/config.lua
    nvim +PackerSync
# To Dark
    sed -i "s/\=light/\=dark/g" ~/.config/nvim/lua/modules/ui/config.lua
    sed -i "s/onelight/onedark/g" ~/.config/nvim/lua/modules/ui/config.lua
    nvim +PackerSync
```

You need to execute `PackerSync` or just press `<leader>ps` to compile the latest config if you modify the
any config named by `config.lua` and `plugins.lua` in `lua` directory.

Don't worry if you meet any error for your new config.

The old compiled file called `bak_compiled.lua` is located in
`$HOME/.local/share/nvim/site/lua` directory.

If you just want to restore to old config:

```shell
cd $HOME/.local/share/nvim/site/lua
cp ./bak_compiled.lua ./_compiled.lua
```

Then you can figure out what modification makes error.

## Operation manual

+ Find word

[![hop to find word](https://s2.loli.net/2022/01/06/WZKjvaF8qGEYP5R.png)](https://youtu.be/Otz09Gdk4NA)

+ Region operation

[![region operation](https://s2.loli.net/2022/01/06/PzcmOIksQNbeEpA.png)](https://youtu.be/4esdUMHXNTo)