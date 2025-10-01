`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/DAP_UI.lua` → `13:    mappings = {`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/DAP_UI.lua` → `32:    floating = { border = "rounded", mappings = { close = { "q", "<Esc>" } } },`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/DAP_UI.lua` → `53:-- 3. Keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/DAP_UI.lua` → `55:local km = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `60:-- Keymaps for Bufferline navigation`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `62:local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `63:local opts = { noremap = true, silent = true }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `66:map("n", "<A-l>", ":BufferLineCycleNext<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `67:map("n", "<A-h>", ":BufferLineCyclePrev<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `70:  map("n", "<leader>" .. i, function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `79:map("n", "<leader>bd", ":BufferLinePickClose<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/bufferline.lua` → `82:map("n", "<leader>bb", ":BufferLinePick<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/snacks.lua` → `51:    -- 🔹 Practical keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/dressing.lua` → `83:-- ~/.config/nvim/lua/user/UI/dressing_keymaps.lua`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/dressing.lua` → `84:local opts = { noremap = true, silent = true }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/dressing.lua` → `87:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/dressing.lua` → `95:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/dressing.lua` → `103:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `71:-- 🔹 Keymaps for Noice (quality of life)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `72:local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `73:map("n", "<leader>nh", "<cmd>Noice history<CR>", { desc = "Noice History" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `74:map("n", "<leader>nl", "<cmd>Noice last<CR>", { desc = "Last Message" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `75:map("n", "<leader>nd", "<cmd>Noice dismiss<CR>", { desc = "Dismiss Notifications" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `76:vim.keymap.set("n", "<leader>nc", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `81:map({ "n", "i", "s" }, "<C-f>", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/noice.lua` → `85:map({ "n", "i", "s" }, "<C-b>", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/windows.lua` → `121:vim.keymap.set("n", "<leader>ft", ":FocusToggle<CR>", { desc = "Toggle Focus (auto-resize splits)" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/windows.lua` → `122:vim.keymap.set("n", "<leader>fe", ":FocusEqualise<CR>", { desc = "Equalise splits" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/windows.lua` → `123:vim.keymap.set("n", "<leader>fm", ":FocusMaximise<CR>", { desc = "Maximise current split" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/UI/windows.lua` → `124:vim.keymap.set("n", "<leader>fc", ":FocusSplitCycle<CR>", { desc = "Cycle split layouts" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `35:vim.g.mapleader = " "`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `36:vim.g.maplocalleader = " "`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `51:vim.keymap.set("n", "<C-k>", ":m .-2<CR>==", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `52:vim.keymap.set("n", "<C-j>", ":m .+1<CR>==", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `55:vim.keymap.set("x", "<C-j>", ":m '>+1<CR>gv=gv", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `56:vim.keymap.set("x", "<C-k>", ":m '<-2<CR>gv=gv", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `59:vim.keymap.set("v", "<", "<gv", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `60:vim.keymap.set("v", ">", ">gv", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `62:-- Ctrl-based mappings (example: Ctrl-h and Ctrl-l)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `63:vim.keymap.set("v", "<C-h>", "<gv", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `64:vim.keymap.set("v", "<C-l>", ">gv", { noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `76:vim.keymap.set("n", "<leader>rs", ":lua SubstituteRange()<CR>", { desc = "Range substitute" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `86:vim.keymap.set("n", "<leader>ra", ":lua SubstituteAll()<CR>", { desc = "Replace in whole file" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `89:vim.keymap.set("v", "<leader>rs", ":s///g<Left><Left>", { desc = "Replace in selection" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/Basics/options.lua` → `99:vim.keymap.set("n", "<leader>rm", ":lua SubstituteMatchingLines()<CR>", { desc = "Replace in matching lines" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `97:local opts = { noremap = true, silent = true }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `100:vim.api.nvim_set_keymap('n', '<leader>ff', ":lua require('telescope.builtin').find_files()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `101:vim.api.nvim_set_keymap('n', '<leader>fg', ":lua require('telescope.builtin').live_grep()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `102:vim.api.nvim_set_keymap('n', '<leader>fb', ":lua require('telescope.builtin').buffers()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `103:vim.api.nvim_set_keymap('n', '<leader>fh', ":lua require('telescope.builtin').help_tags()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `106:vim.api.nvim_set_keymap('n', '<leader>fe', ":lua require('telescope').extensions.file_browser.file_browser()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `109:vim.api.nvim_set_keymap('n', '<leader>fu', ":lua require('telescope').extensions.undo.undo()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `112:vim.api.nvim_set_keymap('n', '<leader>fp', ":lua require('telescope').extensions.projects.projects()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `115:vim.api.nvim_set_keymap('n', '<leader>fz', ":lua require('telescope').extensions.zoxide.list()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `118:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `121:    { noremap = true, silent = true }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `124:-- 🔹 Telescope keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `130:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `137:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `144:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `151:vim.api.nvim_set_keymap(`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `158:vim.api.nvim_set_keymap('n', '<leader>ff', ":lua require('telescope.builtin').find_files()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `159:vim.api.nvim_set_keymap('n', '<leader>fg', ":lua require('telescope.builtin').live_grep()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `160:vim.api.nvim_set_keymap('n', '<leader>fb', ":lua require('telescope.builtin').buffers()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `161:vim.api.nvim_set_keymap('n', '<leader>fe', ":lua require('telescope').extensions.file_browser.file_browser()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `162:vim.api.nvim_set_keymap('n', '<leader>fu', ":lua require('telescope').extensions.undo.undo()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `163:vim.api.nvim_set_keymap('n', '<leader>fp', ":lua require('telescope').extensions.projects.projects()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `164:vim.api.nvim_set_keymap('n', '<leader>fz', ":lua require('telescope').extensions.zoxide.list()<CR>", opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/telescope.lua` → `165:-- 🔹 UI-Select is automatically used by plugins and LSP; no mapping needed`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/nvimtree.lua` → `9:vim.keymap.set("n", "<leader>e", ":NvimTreeToggle<CR>", { desc = "Toggle File Explorer" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `12:    mapping = cmp.mapping.preset.insert({`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `13:        ["<C-b>"] = cmp.mapping.scroll_docs(-4),`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `14:        ["<C-f>"] = cmp.mapping.scroll_docs(4),`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `15:        ["<C-Space>"] = cmp.mapping.complete(),`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `16:        ["<C-e>"] = cmp.mapping.abort(),`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `17:        ["<CR>"] = cmp.mapping.confirm({ select = true }), -- Accept currently selected item`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `18:        ["<Tab>"] = cmp.mapping(function(fallback)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/cmp.lua` → `27:        ["<S-Tab>"] = cmp.mapping(function(fallback)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/toggleterm.lua` → `6:    open_mapping = [[<C-Space>]],`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/toggleterm.lua` → `46:        -- ⌨️ Keymaps (buffer local)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/toggleterm.lua` → `47:        vim.keymap.set("t", "<Esc>", [[<C-\><C-n>]], { buffer = 0 })   -- manual escape`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/toggleterm.lua` → `48:        vim.keymap.set("t", "<C-q>", [[<C-\><C-n>:q<CR>]], { buffer = 0 }) -- quit terminal`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/autopairs.lua` → `14:    map = "<M-e>",                           -- Alt+e to trigger wrap`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `7:-- 1. on_attach: keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `9:  local opts = { noremap = true, silent = true, buffer = bufnr }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `10:  local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `11:  map("n", "gd", vim.lsp.buf.definition, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `12:  map("n", "K", vim.lsp.buf.hover, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `13:  map("n", "gr", vim.lsp.buf.references, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `14:  map("n", "<leader>rn", vim.lsp.buf.rename, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `15:  map("n", "<leader>ca", vim.lsp.buf.code_action, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/lsp.lua` → `16:  map("n", "<leader>f", function() vim.lsp.buf.format { async = true } end, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `24:-- Keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `25:local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `26:local opts = { noremap = true, silent = true }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `29:map("n", "<leader>pw", ":WorkspacesOpen<CR>", { desc = "Open Workspaces" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `30:map("n", "<leader>pa", ":WorkspacesAdd<CR>",  { desc = "Add Current Dir as Workspace" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `31:map("n", "<leader>pr", ":WorkspacesRemove<CR>", { desc = "Remove Workspace" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `34:map("n", "<leader>ps", ":SessionSave<CR>",   { desc = "Save Session" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `35:map("n", "<leader>pl", ":SessionRestore<CR>", { desc = "Load Last Session" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/sessions.lua` → `36:map("n", "<leader>pd", ":SessionDelete<CR>", { desc = "Delete Session" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/workspace.lua` → `10:-- Keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/workspace.lua` → `11:vim.keymap.set("n", "<leader>ps", ":SessionSave<CR>", { desc = "Save Session" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/workspace.lua` → `12:vim.keymap.set("n", "<leader>pr", ":SessionRestore<CR>", { desc = "Restore Session" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `41:-- 🔹 Keymaps (v3 API)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `42:local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `45:map("n", "<leader>ld", "<cmd>Trouble diagnostics toggle filter.buf=0<CR>", { desc = "Document Diagnostics" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `46:map("n", "<leader>lw", "<cmd>Trouble diagnostics toggle<CR>", { desc = "Workspace Diagnostics" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `49:map("n", "<leader>lq", "<cmd>Trouble qflist toggle<CR>", { desc = "Quickfix List" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `50:map("n", "<leader>lr", "<cmd>Trouble lsp toggle focus=false win.position=right<CR>", { desc = "LSP References" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `53:map("n", "[q", function() require("trouble").prev({ skip_groups = true, jump = true }) end,`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/trouble.lua` → `55:map("n", "]q", function() require("trouble").next({ skip_groups = true, jump = true }) end,`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `5:vim.keymap.set("n", "<leader>ha", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `7:end, { desc = "Harpoon: Add file", noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `10:vim.keymap.set("n", "<leader>hh", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `12:end, { desc = "Harpoon: Toggle menu", noremap = true, silent = true })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `15:vim.keymap.set("n", "<leader>h1", function() ui.nav_file(1) end, { desc = "Harpoon: Go to file 1" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `16:vim.keymap.set("n", "<leader>h2", function() ui.nav_file(2) end, { desc = "Harpoon: Go to file 2" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `17:vim.keymap.set("n", "<leader>h3", function() ui.nav_file(3) end, { desc = "Harpoon: Go to file 3" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/harpoon.lua` → `18:vim.keymap.set("n", "<leader>h4", function() ui.nav_file(4) end, { desc = "Harpoon: Go to file 4" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `11:  mappings = {`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `31:-- Keymaps for buffers outside the menu`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `32:local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `33:local opts = { noremap = true, silent = true }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `36:map("n", "<leader>gb", snipe.open_buffer_menu, vim.tbl_extend("force", opts, { desc = "Snipe: Open buffer menu" }))`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `40:  map("n", "<leader>g" .. i, function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/snipe.lua` → `47:map("n", "<leader>gD", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/sessions.lua` → `4:-- Keymaps for refactoring`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/sessions.lua` → `5:local opts = { noremap = true, silent = true, desc = "Refactor" }`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/sessions.lua` → `8:vim.keymap.set("v", "<leader>rr", require('refactoring').select_refactor, opts)`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/sessions.lua` → `11:vim.keymap.set("v", "<leader>re", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/sessions.lua` → `15:vim.keymap.set("v", "<leader>rv", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/sessions.lua` → `19:vim.keymap.set("n", "<leader>ri", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/todo.lua` → `25:-- Keymaps`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/todo.lua` → `26:local map = vim.keymap.set`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/todo.lua` → `27:map("n", "]t", function() require("todo-comments").jump_next() end, { desc = "Next todo comment" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/todo.lua` → `28:map("n", "[t", function() require("todo-comments").jump_prev() end, { desc = "Previous todo comment" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/todo.lua` → `29:map("n", "<leader>xt", ":TodoQuickFix<CR>", { desc = "List todos in quickfix" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/todo.lua` → `30:map("n", "<leader>st", ":TodoTelescope<CR>", { desc = "Search todos with Telescope" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/legendarynvim.lua` → `38:    -- Example leader mappings`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/multiselect.lua` → `4:vim.keymap.set("x", "<C-m>", function()`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/multiselect.lua` → `26:vim.keymap.set({ "n", "x" }, "<C-M>", mc.clear, { desc = "Clear cursors" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/multiselect.lua` → `29:vim.keymap.set("n", "<C-d>", function() mc.feedkeys("dw") end, { desc = "Delete word at all cursors" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/multiselect.lua` → `30:vim.keymap.set("n", "<C-i>", function() mc.feedkeys("i")  end, { desc = "Insert at all cursors" })`
`/data/data/com.termux/files/home/.config/nvim/lua/user/config/custom/multiselect.lua` → `31:vim.keymap.set("n", "<C-a>", function() mc.insert_text("foo") end, { desc = "Insert foo everywhere" })`
