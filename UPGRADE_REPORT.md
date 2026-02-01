# Neovim & Plugin Upgrade Report

## Current Setup Summary

**Plugin Manager:** lazy.nvim

**Plugins:** 20 installed (tracked in `lazy-lock.json`)

**Branch:** `windows_change`

---

## Part 1: Upgrading Neovim

### Neovim 0.10 Changes (if upgrading from <0.10)

- `vim.diagnostic.disable()` and `vim.diagnostic.is_disabled()` deprecated (removed in 0.11)
- Sign-based diagnostics via `:sign-define` deprecated
- Legacy `vim.diagnostic.enable()` signature deprecated

### Neovim 0.11 Breaking Changes

| Area | Change | Impact on Your Config |
|------|--------|----------------------|
| **LSP Config** | `require'lspconfig'` pattern changing; new `vim.lsp.config()` API available | Your `lspconfig.lua` will work but consider migrating |
| **LSP Handlers** | Global handlers in `vim.lsp.handlers` no longer triggered | Your hover/definition keymaps are safe (use `vim.lsp.buf.*`) |
| **LSP Hover Borders** | Overriding `vim.lsp.handlers['textDocument/hover']` no longer works | Use `vim.o.winborder = 'rounded'` instead |
| **Diagnostics** | `vim.diagnostic.enable(false)` is the new API | Your new `<leader>td` mapping uses correct API |
| **Virtual Text** | Disabled by default | Add `vim.diagnostic.config({ virtual_text = true })` if wanted |
| **Treesitter** | `Query:iter_matches()` returns lists instead of single nodes | May affect treesitter-dependent plugins |
| **Treesitter** | Highlighting/folding now async | Generally better performance |
| **Position Encoding** | `vim.lsp.util.make_position_params()` requires `position_encoding` | Only affects custom LSP code |

### Recommended Pre-Upgrade Steps

1. **Check your Neovim version:**
   ```vim
   :version
   ```

2. **Read the news:**
   ```vim
   :h news
   :h news-breaking
   ```

3. **Backup your config:**
   ```bash
   git commit -am "Backup before Neovim upgrade"
   ```

4. **Backup your lock file:**
   ```bash
   cp lazy-lock.json lazy-lock.json.backup
   ```

---

## Part 2: Upgrading Plugins

### Using Lazy.nvim for Safe Upgrades

**Check for updates (dry run):**
```vim
:Lazy check
```

**Update all plugins:**
```vim
:Lazy update
```

**Restore from lock file if something breaks:**
```vim
:Lazy restore
```

**Update single plugin:**
```vim
:Lazy update <plugin-name>
```

### Plugin-Specific Concerns

| Plugin | Concern | Action |
|--------|---------|--------|
| **lsp-zero.nvim** | v3.x branch may have updates | Check changelog before updating |
| **nvim-lspconfig** | Active development, frequent changes | Test LSP after update |
| **nvim-treesitter** | Parser updates can break highlighting | Run `:TSUpdate` after plugin update |
| **trouble.nvim** | v3 had major breaking changes | Already on main branch, should be fine |
| **harpoon** | Harpoon 2 is a rewrite | You're on v1; consider migrating to v2 |
| **telescope.nvim** | Generally stable | Low risk |

### Safe Update Strategy

1. Update one category at a time:
   - Core (lazy.nvim, plenary)
   - LSP stack (lspconfig, mason, lsp-zero, cmp)
   - UI (telescope, trouble, nvim-tree)
   - Syntax (treesitter)

2. Test after each category

3. If issues occur, use `:Lazy restore` to rollback

---

## Part 3: Adding New Plugins

### toggleterm.nvim

**Purpose:** Manage multiple terminal windows with easy toggling

**Requirements:** Neovim 0.7+

**Add to `lua/lazy_conf/init.lua`:**
```lua
{
  "akinsho/toggleterm.nvim",
  version = "*",
  opts = {
    open_mapping = [[<C-\>]],
    direction = "float", -- or "horizontal", "vertical", "tab"
    float_opts = {
      border = "curved",
    },
  },
},
```

**Suggested Keymaps (add to `lua/personal/keymap.lua`):**
```lua
-- toggleterm
vim.keymap.set("n", "<leader>tt", "<cmd>ToggleTerm<cr>", { desc = "Toggle terminal" })
vim.keymap.set("t", "<Esc>", [[<C-\><C-n>]], { desc = "Exit terminal mode" })
```

**Important:** Ensure `vim.o.hidden = true` in your config, or terminals are discarded when closed.

**Source:** [akinsho/toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)

---

### ThePrimeagen/99

**Purpose:** AI agent integration for Neovim ("AI done right")

**Status:** Alpha - expect bugs and changes

**Requirements:**
- **opencode** must be installed and configured separately
- Neovim with Lua support

**Add to `lua/lazy_conf/init.lua`:**
```lua
{
  "ThePrimeagen/99",
  config = function()
    local _99 = require("99")
    _99.setup({
      -- Logger configuration
      logger = {
        level = _99.INFO, -- or _99.DEBUG for verbose
        print_on_error = true,
      },
      -- Auto-detect AGENT.md files in project directories
      md_files = { "AGENT.md" },
      -- Completion source (if using nvim-cmp)
      completion = {
        source = "cmp",
      },
    })

    -- Keymaps
    vim.keymap.set("n", "<leader>9f", function()
      _99.fill_in_function()
    end, { desc = "99: Fill in function" })

    vim.keymap.set("v", "<leader>9v", function()
      _99.visual()
    end, { desc = "99: Process visual selection" })

    vim.keymap.set("n", "<leader>9s", function()
      _99.stop_all_requests()
    end, { desc = "99: Stop all requests" })
  end,
},
```

**Pre-requisite - Install opencode:**

Follow instructions at the opencode repository to install and configure your AI provider credentials.

**View logs if issues occur:**
```vim
:lua require("99").view_logs()
```

**Source:** [ThePrimeagen/99](https://github.com/ThePrimeagen/99)

---

## Part 4: Upgrade Checklist

### Before Upgrading

- [ ] Commit current config state
- [ ] Backup `lazy-lock.json`
- [ ] Note current Neovim version
- [ ] Read `:h news` for your target version

### During Upgrade

- [ ] Update Neovim binary
- [ ] Run `:Lazy update`
- [ ] Run `:TSUpdate` for treesitter parsers
- [ ] Run `:Mason` to check LSP server status

### After Upgrading

- [ ] Test LSP (hover, go-to-definition, completions)
- [ ] Test Telescope (`:Telescope find_files`)
- [ ] Test Treesitter highlighting
- [ ] Test diagnostics toggle (`<leader>td`)
- [ ] Check for deprecation warnings in `:messages`

### If Something Breaks

1. **Restore plugins:** `:Lazy restore`
2. **Check health:** `:checkhealth`
3. **View logs:** `:messages` or `~/.local/state/nvim/log`
4. **Rollback Neovim:** Reinstall previous version
5. **Git restore:** `git checkout .` to restore config files

---

## Part 5: Config Changes for 0.11 Compatibility

Add these to `lua/personal/init.lua` for forward compatibility:

```lua
-- Set floating window borders (replaces vim.lsp.handlers override)
vim.o.winborder = "rounded"

-- Explicitly enable virtual text if you want diagnostic text inline
vim.diagnostic.config({
  virtual_text = true,
  signs = true,
  underline = true,
  update_in_insert = false,
})
```

---

## Sources

- [What's New in Neovim 0.11](https://gpanders.com/blog/whats-new-in-neovim-0-11/)
- [What's New in Neovim 0.10](https://gpanders.com/blog/whats-new-in-neovim-0.10/)
- [Neovim 0.11 News](https://neovim.io/doc/user/news-0.11.html)
- [akinsho/toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)
- [ThePrimeagen/99](https://github.com/ThePrimeagen/99)
