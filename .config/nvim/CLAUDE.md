# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal Neovim configuration using **lazy.nvim** as the plugin manager. Part of a larger dotfiles repo at `~/dotfiles`.

## Architecture

- `init.lua` — Entry point: loads core modules, bootstraps lazy.nvim, registers all plugins
- `lua/core/options.lua` — Vim options (tabs=4 spaces, absolute line numbers, no swap/backup)
- `lua/core/keymaps.lua` — Global keymaps (leader is `<Space>`)
- `lua/plugins/*.lua` — Each file returns a lazy.nvim plugin spec table

## Key Design Decisions

- **Catppuccin (macchiato) colorscheme**, opaque by default (`<leader>bg` toggles transparent background)
- **conform.nvim** for manual formatting with `<leader>f`
- **Mason** manages LSP servers and tools — servers are defined in `lua/plugins/lsp.lua` and auto-installed
- **LazyDev** provides Neovim Lua API and plugin-library completion without loading the entire runtime into LuaLS
- **LSP servers configured**: ts_ls, ruff, basedpyright, html, emmet_ls, cssls, tailwindcss, dockerls, sqlls, terraformls, rust_analyzer, jsonls, yamlls, lua_ls. For Python, basedpyright provides language intelligence and type checking; Ruff provides lint diagnostics and code actions; Conform handles formatting.
- **Formatters**: stylua (Lua), ruff_format (Python), prettier (JS/TS/CSS/HTML/JSON/Markdown)
- **vim-tmux-navigator** for seamless tmux/nvim split navigation
- **Git workflow**: CodeDiff (`<leader>gs`/`<leader>gm`) for reviewing status, diffs, and merge conflicts; Gitsigns for gutter signs and inline blame (no keymaps, always on); a `checktime` autocmd on focus/buffer-enter/cursor-hold reloads buffers changed outside Neovim

## Formatting & Style

Lua files are formatted with **StyLua** using the config in `.stylua.toml`:
- 160 column width, 2-space indent, single quotes, no call parentheses

When editing Lua files in this config, match these conventions:
- Single quotes for strings
- No parentheses on single-argument function calls (e.g., `require 'foo'` not `require('foo')`)
- 2-space indentation
