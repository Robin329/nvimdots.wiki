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

The plugin dependency diagram is as follows _(click to enlarge)_:

[![dep-diag](https://user-images.githubusercontent.com/50296129/215044312-6ffa60c4-4dcf-4b6a-a237-29f3f87e1db2.svg)](https://user-images.githubusercontent.com/50296129/215044312-6ffa60c4-4dcf-4b6a-a237-29f3f87e1db2.svg)

- Legend:

```console
┌─┐             ┌─┐
│A│ ──────────► │B│     Arrow indicates "B is loaded after A"
└─┘             └─┘

┌─┐             ┌─┐
│A│ ─  ─  ─  ─► │B│     Dashed line indicates "B depends on A, or A must be loaded before B"
└─┘             └─┘

* Neovim starts loading from `init`

* Light blue circles are events

* Dark blue circles are plugin names, where:
  * Octagons are optional plugins

* Green circle is the language server's core plugin

* Self-contained plugins will load themselves when needed
```

<details>
    <summary>Source code in graphviz format</summary>
<p>

```diag
digraph plugins_load_seq {
	ratio = fill;
	node [style=filled];
	init -> opt [color="0.649 0.701 0.701"];
	init -> start [color="0.649 0.701 0.701"];
	init -> "self-contained" [color="0.649 0.701 0.701"];
	start -> "catppuccin" [color="0.649 0.701 0.701"];

	opt -> VeryLazy [color="0.619 0.714 0.714"];
	opt -> BufNewFile [color="0.619 0.714 0.714"];
	VeryLazy -> BufWinEnter [color="0.619 0.714 0.714"];
	BufWinEnter -> UIEnter [color="0.619 0.714 0.714"];
	UIEnter -> BufAdd [color="0.619 0.714 0.714"];
	BufAdd -> BufReadPre [color="0.619 0.714 0.714"];
	BufReadPre -> BufReadPost [color="0.619 0.714 0.714"];
	BufReadPost -> LspAttach [color="0.619 0.714 0.714"];
	LspAttach -> InsertEnter [color="0.619 0.714 0.714"];

	VeryLazy -> "accelerated-jk.nvim" [color="0.649 0.701 0.701"];
	VeryLazy -> "copilot.lua" [color="0.649 0.701 0.701"];
	"copilot.lua" -> "copilot-cmp" [color="0.649 0.701 0.701"];
	VeryLazy -> "which-key.nvim" [color="0.649 0.701 0.701"];
	VeryLazy -> "dressing.nvim" [color="0.649 0.701 0.701"];
	VeryLazy -> "nvim-notify" [color="0.649 0.701 0.701"];

	BufWinEnter -> "alpha-nvim" [color="0.649 0.701 0.701"];

	BufNewFile -> "gitsigns.nvim" [color="0.649 0.701 0.701"];
	"mason-lspconfig.nvim" -> "mason.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"mason-tool-installer.nvim" -> "mason.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"efmls-configs-nvim" -> "mason.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"efmls-configs-nvim" -> "nvim-lspconfig" [color="0.649 0.701 0.701" style="dashed"];
	BufNewFile -> "nvim-lspconfig" [color="0.649 0.701 0.701"];
	BufNewFile -> "bufferline.nvim" [color="0.649 0.701 0.701"];
	BufNewFile -> "lualine.nvim" [color="0.649 0.701 0.701"];
	BufNewFile -> "nvim-comment" [color="0.649 0.701 0.701"];

	UIEnter -> "toggleterm.nvim" [color="0.649 0.701 0.701"];

	BufAdd -> "nvim-lspconfig" [color="0.649 0.701 0.701"];
	BufAdd -> "bufferline.nvim" [color="0.649 0.701 0.701"];
	BufAdd -> "lualine.nvim" [color="0.649 0.701 0.701"];

	BufReadPre -> "nvim-lspconfig" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "lspsaga.nvim" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "lsp_signature.nvim" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "lualine.nvim" [color="0.649 0.701 0.701"];
	"lspsaga.nvim" -> "lualine.nvim" [color="0.649 0.701 0.701"];
	BufReadPre -> "nvim-comment" [color="0.649 0.701 0.701"];

	BufReadPost -> "vim-illuminate" [color="0.649 0.701 0.701"];
	BufReadPost -> "nvim-treesitter" [color="0.649 0.701 0.701"];
	BufReadPost -> "clever-f.vim" [color="0.649 0.701 0.701"];
	BufReadPost -> "hop.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "neoscroll.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "better-escape.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "nvim-bufdel" [color="0.649 0.701 0.701"];
	BufReadPost -> "stabilize.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "smartyank.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "vim-im-select (opt)" [color="0.649 0.701 0.701"];
	BufReadPost -> "project.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "gitsigns.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "indent-blankline.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "bufferline.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "nvim-scrollview" [color="0.649 0.701 0.701"];
	BufReadPost -> "fidget.nvim" [color="0.649 0.701 0.701"];
	"nvim-treesitter" -> "nvim-treesitter-textobjects" [color="0.649 0.701 0.701"];
	"nvim-treesitter-textobjects" -> "nvim-ts-rainbow" [color="0.649 0.701 0.701"];
	"nvim-ts-rainbow" -> "nvim-ts-context-commentstring" [color="0.649 0.701 0.701"];
	"nvim-ts-context-commentstring" -> "nvim-ts-hint-textobject" [color="0.649 0.701 0.701"];
	"nvim-ts-hint-textobject" -> "nvim-ts-autotag" [color="0.649 0.701 0.701"];
	"nvim-ts-autotag" -> "vim-matchup" [color="0.649 0.701 0.701"];
	"vim-matchup" -> "nvim-colorizer.lua" [color="0.649 0.701 0.701"];
	"nvim-colorizer.lua" -> "tabout.nvim" [color="0.649 0.701 0.701"];

	InsertEnter -> "nvim-cmp" [color="0.649 0.701 0.701"];
	InsertEnter -> "vim-cool" [color="0.649 0.701 0.701"];
	"lspkind.nvim" -> "nvim-cmp" [color="0.649 0.701 0.701" style="dashed"];
	"LuaSnip" -> "cmp_luasnip" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-under-comparator" -> "nvim-cmp" [color="0.649 0.701 0.701" style="dashed"];
	"cmp_luasnip" -> "cmp-nvim-lsp" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-nvim-lsp" -> "cmp-nvim-lua" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-nvim-lua" -> "cmp-tmux" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-tmux" -> "cmp-path" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-path" -> "cmp-spell" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-spell" -> "cmp-buffer" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-buffer" -> "cmp-latex-symbols" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-latex-symbols" -> "cmp-tabnine (opt)" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-tabnine (opt)" -> "nvim-cmp" [color="0.649 0.701 0.701" style="dashed"];
	"friendly-snippets" -> "LuaSnip" [color="0.649 0.701 0.701" style="dashed"];
	"nvim-cmp" -> "nvim-autopairs" [color="0.649 0.701 0.701"];

	LspAttach -> "neodim" [color="0.649 0.701 0.701"];
	"nvim-treesitter" -> "neodim" [color="0.649 0.701 0.701" style="dashed"];

	"self-contained" -> "vim-easy-align" [color="0.649 0.701 0.701"];
	"self-contained" -> "auto-session" [color="0.649 0.701 0.701"];
	"self-contained" -> "nvim-dap" [color="0.649 0.701 0.701"];
	"self-contained" -> "nord.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "edge" [color="0.649 0.701 0.701"];
	"nvim-dap" -> "nvim-dap-ui" [color="0.649 0.701 0.701"];
	"self-contained" -> "vim-fugitive" [color="0.649 0.701 0.701"];
	"self-contained" -> "specs.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "diffview.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "vim-go" [color="0.649 0.701 0.701"];
	"plenary.nvim" -> "rust-tools.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"self-contained" -> "rust-tools.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "orgmode.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "markdown-preview.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "csv.vim" [color="0.649 0.701 0.701"];
	"self-contained" -> "plenary.nvim" [color="0.649 0.701 0.701"];
	"plenary.nvim" -> "popup.nvim" [color="0.649 0.701 0.701"];
	"nvim-web-devicons" -> "popup.nvim" [color="0.649 0.701 0.701"];
	"popup.nvim" -> "telescope-undo.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"telescope-undo.nvim" -> "telescope.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"plenary.nvim" -> "telescope.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"telescope.nvim" -> "telescope-fzf-native.nvim" [color="0.649 0.701 0.701"];
	"telescope-fzf-native.nvim" -> "telescope-frecency.nvim" [color="0.649 0.701 0.701"];
	"sqlite.lua" -> "telescope-frecency.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"telescope-frecency.nvim" -> "telescope-zoxide" [color="0.649 0.701 0.701"];
	"telescope-zoxide" -> "telescope-live-grep-args.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "sniprun" [color="0.649 0.701 0.701"];
	"self-contained" -> "vim-startuptime" [color="0.649 0.701 0.701"];
	"fzy-lua-native" -> "wilder.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"self-contained" -> "wilder.nvim" [color="0.649 0.701 0.701"];
	"dressing.nvim" -> "legendary.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"sqlite.lua" -> "legendary.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"which-key.nvim" -> "legendary.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"self-contained" -> "legendary.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "nvim-tree.lua" [color="0.649 0.701 0.701"];
	"self-contained" -> "trouble.nvim" [color="0.649 0.701 0.701"];


opt [color="0.650 0.200 1.000"];
start [color="0.650 0.200 1.000"];
"self-contained" [color="0.650 0.200 1.000"];
"efmls-configs-nvim" [color="0.650 0.200 1.000"];
"nvim-lspconfig" [color="0.408 0.498 1.000"];
"mason-lspconfig.nvim" [color="0.650 0.200 1.000"];
"mason-tool-installer.nvim" [color="0.650 0.200 1.000"];
"mason.nvim" [color="0.650 0.200 1.000"];
"nvim-comment" [color="0.650 0.200 1.000"];
"which-key.nvim" [color="0.650 0.200 1.000"];
"nvim-web-devicons" [color="0.650 0.200 1.000"];
"nord.nvim" [color="0.650 0.200 1.000"];
"edge" [color="0.650 0.200 1.000"];
"catppuccin" [color="0.650 0.200 1.000"];
"nvim-notify" [color="0.650 0.200 1.000"];
"lspsaga.nvim" [color="0.650 0.200 1.000"];
"lsp_signature.nvim" [color="0.650 0.200 1.000"];
"nvim-cmp" [color="0.650 0.200 1.000"];
"lspkind.nvim" [color="0.650 0.200 1.000"];
"cmp-under-comparator" [color="0.650 0.200 1.000"];
"LuaSnip" [color="0.650 0.200 1.000"];
"cmp_luasnip" [color="0.650 0.200 1.000"];
"cmp-nvim-lsp" [color="0.650 0.200 1.000"];
"cmp-nvim-lua" [color="0.650 0.200 1.000"];
"cmp-tmux" [color="0.650 0.200 1.000"];
"cmp-path" [color="0.650 0.200 1.000"];
"cmp-spell" [color="0.650 0.200 1.000"];
"cmp-buffer" [color="0.650 0.200 1.000"];
"cmp-tabnine (opt)" [color="0.650 0.200 1.000" shape=doubleoctagon];
"cmp-latex-symbols" [color="0.650 0.200 1.000"];
"friendly-snippets" [color="0.650 0.200 1.000"];
"nvim-autopairs" [color="0.650 0.200 1.000"];
"copilot.lua" [color="0.650 0.200 1.000"];
"copilot-cmp" [color="0.650 0.200 1.000"];
"vim-easy-align" [color="0.650 0.200 1.000"];
"vim-illuminate" [color="0.650 0.200 1.000"];
"nvim-treesitter" [color="0.650 0.200 1.000"];
"nvim-treesitter-textobjects" [color="0.650 0.200 1.000"];
"nvim-ts-rainbow" [color="0.650 0.200 1.000"];
"nvim-ts-context-commentstring" [color="0.650 0.200 1.000"];
"nvim-ts-hint-textobject" [color="0.650 0.200 1.000"];
"nvim-ts-autotag" [color="0.650 0.200 1.000"];
"vim-matchup" [color="0.650 0.200 1.000"];
"accelerated-jk.nvim" [color="0.650 0.200 1.000"];
"clever-f.vim" [color="0.650 0.200 1.000"];
"vim-cool" [color="0.650 0.200 1.000"];
"hop.nvim" [color="0.650 0.200 1.000"];
"neoscroll.nvim" [color="0.650 0.200 1.000"];
"toggleterm.nvim" [color="0.650 0.200 1.000"];
"nvim-colorizer.lua" [color="0.650 0.200 1.000"];
"auto-session" [color="0.650 0.200 1.000"];
"better-escape.nvim" [color="0.650 0.200 1.000"];
"nvim-dap" [color="0.650 0.200 1.000"];
"nvim-dap-ui" [color="0.650 0.200 1.000"];
"vim-fugitive" [color="0.650 0.200 1.000"];
"nvim-bufdel" [color="0.650 0.200 1.000"];
"specs.nvim" [color="0.650 0.200 1.000"];
"tabout.nvim" [color="0.650 0.200 1.000"];
"diffview.nvim" [color="0.650 0.200 1.000"];
"stabilize.nvim" [color="0.650 0.200 1.000"];
"smartyank.nvim" [color="0.650 0.200 1.000"];
"vim-im-select (opt)" [color="0.650 0.200 1.000" shape=doubleoctagon];
"vim-go" [color="0.650 0.200 1.000"];
"rust-tools.nvim" [color="0.650 0.200 1.000"];
"orgmode.nvim" [color="0.650 0.200 1.000"];
"markdown-preview.nvim" [color="0.650 0.200 1.000"];
"csv.vim" [color="0.650 0.200 1.000"];
"plenary.nvim" [color="0.650 0.200 1.000"];
"telescope.nvim" [color="0.650 0.200 1.000"];
"popup.nvim" [color="0.650 0.200 1.000"];
"telescope-undo.nvim" [color="0.650 0.200 1.000"];
"project.nvim" [color="0.650 0.200 1.000"];
"telescope-fzf-native.nvim" [color="0.650 0.200 1.000"];
"telescope-frecency.nvim" [color="0.650 0.200 1.000"];
"sqlite.lua" [color="0.650 0.200 1.000"];
"telescope-zoxide" [color="0.650 0.200 1.000"];
"telescope-live-grep-args.nvim" [color="0.650 0.200 1.000"];
"sniprun" [color="0.650 0.200 1.000"];
"trouble.nvim" [color="0.650 0.200 1.000"];
"vim-startuptime" [color="0.650 0.200 1.000"];
"wilder.nvim" [color="0.650 0.200 1.000"];
"legendary.nvim" [color="0.650 0.200 1.000"];
"dressing.nvim" [color="0.650 0.200 1.000"];
"neodim" [color="0.650 0.200 1.000"];
"lualine.nvim" [color="0.650 0.200 1.000"];
"alpha-nvim" [color="0.650 0.200 1.000"];
"nvim-tree.lua" [color="0.650 0.200 1.000"];
"gitsigns.nvim" [color="0.650 0.200 1.000"];
"indent-blankline.nvim" [color="0.650 0.200 1.000"];
"bufferline.nvim" [color="0.650 0.200 1.000"];
"nvim-scrollview" [color="0.650 0.200 1.000"];
"fidget.nvim" [color="0.650 0.200 1.000"];
"fzy-lua-native" [color="0.650 0.200 1.000"];

BufReadPre [color="0.590 0.273 1.000"];
BufWinEnter [color="0.590 0.273 1.000"];
BufReadPost [color="0.590 0.273 1.000"];
BufAdd [color="0.590 0.273 1.000"];
InsertEnter [color="0.590 0.273 1.000"];
VeryLazy [color="0.590 0.273 1.000"];
UIEnter [color="0.590 0.273 1.000"];
BufNewFile [color="0.590 0.273 1.000"];
LspAttach [color="0.590 0.273 1.000"];
}
```
</details>

## How to customize

- Add new plugin

    1. determine this plugin belongs to what kind(completion, editor, lang, tools, ui).

    2. make a sub-directory called `user` under corresponding modules.

    3. create `plugins.lua` and `config.lua` in `user` dir.

    4. add new plugin follow the format that other plugins are configured in `plugins.lua` and `config.lua`. If you need help, feel free to open issue. Here is a example:

`lua/modules/editor/user/plugins.lua`
```lua
local custom = {}
local conf = require("modules.editor.user.config")

custom["folke/todo-comments.nvim"] = {
	lazy = true,
	event = "BufRead",
	config = conf.todo,
}

return custom
```

`lua/modules/editor/user/config.lua`
```lua
local config = {}

function config.todo()
	require("todo-comments").setup()
end

return config
```

- Remove plugin

  1. Determine this plugin belongs to what kind(completion, editor, lang, tools,
     ui).

  2. Remove its config located in corresponding `plugins.lua` and `config.lua`.

  3. Remove corresponding keymap if exists.

  4. Press `<leader>px` to clean.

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

  modify `lua/core/settings.lua` [this line](https://github.com/ayamir/nvimdots/blob/0e71fbf8e37c8201929f00912a15dd985e71221f/lua/core/settings.lua#L21)

  `lualine`'s color scheme:

  1. check the scheme whether support `lualine` or not.
  2. modify `lua/modules/ui/config.lua`'s `lualine` section: [this line](https://github.com/ayamir/nvimdots/blob/0e71fbf8e37c8201929f00912a15dd985e71221f/lua/modules/ui/config.lua#L545)

All of modified config will have effect after you restart `nvim`.

## Global assets
### Palette
This configuration provides a global unified palette. You may use `require("modules.utils").get_palette({ <color_name> = <hex_value> (optional) })` to get the global color palette. Specific colors may be overwritten in [`settings.lua`](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/core/settings.lua#L12-L17) or passing in as a function parameter. You will be prompted when using this function.

The order of priority for modifying the palette is:
preset colors < global colors defined in `settings.lua` < incoming function parameters

All available colors can be found [here](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/utils/init.lua#L3-L30). You can also explore implementation details in this file.

### Icons
This configuration also provides a dedicated icon set. It can be accessed via `require("modules.ui.icons").get(category, add_space?)`. You will get parameter completion when typing.

You can find the list of icons [here](https://github.com/ayamir/nvimdots/blob/main/lua/modules/ui/icons.lua).

## Operation manual

+ Find word

[![hop to find word](https://s2.loli.net/2022/01/06/WZKjvaF8qGEYP5R.png)](https://youtu.be/Otz09Gdk4NA)

+ Region operation

[![region operation](https://s2.loli.net/2022/01/06/PzcmOIksQNbeEpA.png)](https://youtu.be/4esdUMHXNTo)

## Guide on how to use the catppuccin colorscheme
### What is Catppuccin? <sup><a href="https://www.reddit.com/r/neovim/comments/r9619t/comment/hna3hz8">[1]</a></sup>
> Catppuccin is a community-driven soothing pastel theme that aims to be the middle ground between low and high-contrast themes, providing a warm color palette with 26 eye-candy colors that are bright enough to be visible during the day, yet pale enough to be easy on your eyes throughout the night.

### Basic Usage
Modify [these lines](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/ui/config.lua#L138-L225). _(Note: This link might be slightly different from `HEAD`, but it can be used as a reference.)_ See detailed explanation of each option below.

#### General
These settings are unrelated to any group and are globally independent.
-   `flavour`: _(Can be any one of: `latte`, `frappe`, `macchiato`, or `mocha`)_ this is **mandatory**. You **must** set this value in order to make catppuccin work correctly. Note that `latte` is a light colorscheme, and the rest are dark schemes; The `mocha` palette is the only one that has been modified to make catppuccin look like the v0.1 one. Check out [this PR](https://github.com/ayamir/nvimdots/pull/163) for details.
-   `transparent_background`: _(Boolean)_ if true, disables setting the background color.
-   `term_colors`: _(Boolean)_ if true, sets terminal colors (a.k.a., `g:terminal_color_0`).

#### Dim inactive
This setting manages the ability to dim **inactive** splits/windows/buffers.
-   `enabled`: _(Boolean)_ if true, dims the background color of inactive window or buffer or split.
-   `shade`: _(string)_ sets the shade to apply to the inactive split or window or buffer.
-   `percentage`: _(number from 0 to 1)_ percentage of the shade to apply to the inactive window, split or buffer.

#### Styles
Handles the style of general highlight groups _(see `:h highlight-args` for detailed explanation)_:
-   `comments`: _(Table)_ changes the style of comments.
-   `functions`: _(Table)_ changes the style of functions  _(e.g., [`button`](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/ui/config.lua#L30) in config)_.
-   `keywords`: _(Table)_ changes the style of keywords _(e.g., `local`)_.
-   `strings`: _(Table)_ changes the style of strings.
-   `variables`: _(Table)_ changes the style of variables.
-   `properties`: _(Table)_ changes the style of a phantom field with only getter and/or setter _(e.g., field access `tbl.field`)_.
-   `operators`: _(Table)_ changes the style of operators.
-   `conditionals`: _(Table)_ changes the style of conditional check keywords _(e.g., `if`)_.
-   `loops`: _(Table)_ changes the style of loop keywords _(e.g., `for`)_.
-   `booleans`: _(Table)_ changes the style of booleans.
-   `numbers`: _(Table)_ changes the style of numbers.
-   `types`: _(Table)_ changes the style of types _(e.g., `int`)_.

#### Integrations
These integrations allow catppuccin to set the theme of various plugins. To enable an integration you need to set it to `true`.

#### Using the auto-compile feature
> Catppuccin is a highly customizable and configurable colorscheme. This does however come at the cost of complexity and execution time.

Catppuccin can pre-compute the results of configuration and store the results in a compiled lua file. These pre-cached values are later used to set highlights. The cached file is stored at `vim.fn.stdpath("cache") .. "/catppuccin"` by default _(use `:lua print(vim.fn.stdpath("cache") .. "/catppuccin")` to see where it locates on your computer)_. You may change this behavior by modifying [this line](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/ui/config.lua#L153).

> **Note**: As of 7/10/2022, catppuccin should be able to automatically recompile when the setup table changed. You cannot disable this feature.

### Advanced Feature
#### Customizing the palette
Not satisfied with the current appearance? You may modify the palette yourself, like `mocha`!

#### Get catppuccin colors
```lua
local latte = require("catppuccin.palettes").get_palette "latte"
local frappe = require("catppuccin.palettes").get_palette "frappe"
local macchiato = require("catppuccin.palettes").get_palette "frappe"
local mocha = require("catppuccin.palettes").get_palette "mocha"

local colors = require("catppuccin.palettes").get_palette() -- current flavour's palette
```

These lines would all return a table respectively, where the key is the name of the color and the value is its hex value.

#### Overwriting highlight groups
Global highlight groups can be overwritten like so:

```lua
custom_highlights = function(cp)
	return {
		<hl_group> = { <fields> }
	}
end
```

Here is an example:

```lua
require("catppuccin").setup({
	custom_highlights = function(cp)
		return {
			Comment = { fg = cp.flamingo },
			["@constant.builtin"] = { fg = cp.peach, style = {} },
			["@comment"] = { fg = cp.surface2, style = { "italic" } },
		}
	end,
})
```

Per flavour highlight groups can be overwritten starting from [this line](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/ui/config.lua#L257) like so:

```lua
highlight_overrides = {
	all = function(cp) -- Global highlight, will be replaced with custom_highlights if exists
		return {
			<hl_group> = { <fields> }
		}
	end, -- Same for each flavour
	latte = function(latte) end,
	frappe = function(frappe) end,
	macchiato = function(macchiato) end,
	mocha = function(mocha) end,
}
```

Here is an example:

```lua
local ucolors = require("catppuccin.utils.colors")
require("catppuccin").setup({
	highlight_overrides = {
		all = function(colors)
			return {
				NvimTreeNormal = { fg = colors.none },
				CmpBorder = { fg = "#3E4145" },
			}
		end,
		latte = function(latte)
			return {
				Normal = { fg = ucolors.darken(latte.base, 0.7, latte.mantle) },
			}
		end,
		frappe = function(frappe)
			return {
				["@comment"] = { fg = frappe.surface2, style = { "italic" } },
			}
		end,
		macchiato = function(macchiato)
			return {
				LineNr = { fg = macchiato.overlay1 },
			}
		end,
		mocha = function(mocha)
			return {
				Comment = { fg = mocha.flamingo },
			}
		end,
	},
})
```

Additionally, if you want to load other custom highlights later, you may use this function:

```lua
require("catppuccin.lib.highlighter").syntax()
```

For example:

```lua
local colors = require("catppuccin.palettes").get_palette() -- fetch colors from palette
require("catppuccin.lib.highlighter").syntax({
	Comment = { fg = colors.surface0 }
})
```

> **Note**: Custom highlights loaded using the `require("catppuccin.lib.highlighter").syntax()` function **won't** be pre-compiled.
> 
> Unlike the `:highlight` command which can update a highlight group, this function completely replaces the definition. (`:h nvim_set_hl`)

#### Overwriting colors
Colors can be overwritten using `color_overrides` starting from [this line](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/ui/config.lua#L226), like so:

```lua
require("catppuccin").setup {
	color_overrides = {
		all = {
			text = "#FFFFFF",
		},
		latte = {
			base = "#FF0000",
			mantle = "#242424",
			crust = "#474747",
		},
		frappe = {},
		macchiato = {},
		mocha = {},
	}
}
``` 

#### Customizing auto-compile Hook
##### Available Compile Commands

```vim
:CatppuccinCompile " Create/update the compile file
```

Catppuccin also provides the following function to work with the catppuccin compiler:

```lua
require('catppuccin').compile() -- Create/update the compile files
```

##### Post-install/update hooks
- You may add `:CatppuccinCompile` to post-install/update hooks [here](https://github.com/ayamir/nvimdots/blob/d4d2aa7d8c833e4f20281957bebb28f05f71ff14/lua/modules/ui/plugins.lua#L12-L16), like so:
```lua
ui["catppuccin/nvim"] = {
	lazy = false,
	name = "catppuccin",
	config = conf.catppuccin,
	build = ":CatppuccinCompile"
}
```

#### Want to know more details?
- Visit catppuccin on [github](https://github.com/catppuccin/nvim)!