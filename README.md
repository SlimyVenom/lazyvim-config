# LazyVim Configuration

My personal Neovim configuration built on top of [LazyVim](https://www.lazyvim.org/).
This repository contains my customizations to the LazyVim distribution, including editor options, keymaps, plugin configurations, themes, and personal C/C++ snippets.

## Features

- Customized keybindings and editor options.
- Plugin configuration and personal extensions.
- Theme customization and persistence.
- C and C++ snippets for competitive programming and development.
- Plugin versions tracked using `lazy-lock.json`.

## Repository Structure

```text
nvim
├── init.lua
├── lazy-lock.json
├── lazyvim.json
├── lua/
│   ├── config/
│   │   ├── autocmds.lua
│   │   ├── keymaps.lua
│   │   ├── lazy.lua
│   │   └── options.lua
│   └── plugins/
│       ├── blink.lua
│       ├── bufferline.lua
│       ├── example.lua
│       ├── lsp.lua
│       ├── noice.lua
│       ├── theme-persistence.lua
│       └── themes.lua
├── c.lua
├── cpp.lua
├── cpp/
│   ├── data_structures.lua
│   ├── graph.lua
│   ├── math.lua
│   ├── misc.lua
│   ├── pbds.lua
│   ├── templates.lua
│   └── trees.lua
├── snippets/
│   ├── c.json
│   ├── cpp/
│   │   ├── data_structures.json
│   │   ├── graph.json
│   │   ├── math.json
│   │   ├── misc.json
│   │   ├── pbds.json
│   │   ├── templates.json
│   │   └── trees.json
│   └── package.json
├── stylua.toml
├── LICENSE
└── README.md
```

### Snippets

This configuration includes personal C and C++ snippets in Lua and JSON formats.

- `c.lua`: LuaSnip snippets for C.
- `cpp.lua`: C++ snippet loader.
- `cpp/`: Categorized LuaSnip snippets for C++, including graph algorithms, data structures, mathematics, templates, and trees.
- `snippets/`: JSON-format C/C++ snippets.

## Requirements

- [Neovim](https://neovim.io/)
- Git
- A [Nerd Font](https://www.nerdfonts.com/) for icon support

## Installation

Back up your existing Neovim configuration if necessary:

```bash
mv ~/.config/nvim ~/.config/nvim.backup
```

Clone the repository:

```bash
git clone git@github.com:SlimyVenom/lazyvim-config.git ~/.config/nvim
```

Launch Neovim:

```bash
nvim
```

LazyVim will bootstrap its plugin manager and install the required plugins.

## Updating

To update the configuration:

```bash
cd ~/.config/nvim
git pull
```

Then run `:Lazy sync` inside Neovim if plugin specifications have changed.

## Snippets Categories

The `snippets/` directory contains personal C and C++ snippets, including:

- Data structures
- Graph algorithms
- Mathematics
- Competitive programming templates
- Miscellaneous utilities

## Notes

- `lazy-lock.json` tracks plugin versions for reproducible installations.
- `lazyvim.json` contains LazyVim-specific configuration metadata.
- `stylua.toml` defines Lua formatting preferences.

---

This is a personal configuration and evolves alongside my Neovim workflow.
