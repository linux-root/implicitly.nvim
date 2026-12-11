# implicitly

A dark Neovim colorscheme.

[![asciicast](assets/demo.gif)](https://asciinema.org/a/5DNcYU3X1Uac4uq1)

```
:colorscheme implicitly            -- phosphor
:colorscheme implicitly-phosphor
:colorscheme implicitly-ayu
:colorscheme implicitly-jb
```

```lua
{
  "linux-root/implicitly.nvim",
  lazy = false,
  priority = 1000,
  opts = { style = "phosphor" },
  config = function(_, opts)
    require("implicitly").setup(opts)
    vim.cmd.colorscheme("implicitly")
  end,
}
```
