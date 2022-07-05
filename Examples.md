# vigoux's configuration

Smarttab, Confirmation on CR, and refreshing completion on backspace.

I still need to convert all this to lua.

<details>
  <summary>Complementree config</summary>

```lua
local comp = require "complementree"
local s = require "complementree.sources"
local cdef = require 'complementree.defaults'
local cc = require "complementree.combinators"
local ccomp = require 'complementree.comparators'
local cf = require 'complementree.filters'

local function md_complete(...)
 if vim.fn.executable "zk" == 1 and vim.startswith(fullpath, vim.fn.expand("$ZK_NOTEBOOK_DIR")) then
    cc.pipeline(s.lsp_matches {}, ccomp.fzy)(...)
  else
    cdef.ins_completion("C-F")(...)
  end
end

local lsp_completion = {
  default = cc.pipeline(cc.optional(s.lsp_matches {}, s.luasnip_matches {}), ccomp.fzy),
  string = cdef.ins_completion "C-F",
  comment = cdef.luasnip,
}

comp.setup {
  default = cdef.ins_completion "C-N",
  vim = cdef.ins_completion "C-V",
  c = lsp_completion,
  cpp = lsp_completion,
  lua = lsp_completion,
  rust = lsp_completion,
  ocaml = lsp_completion,
  python = lsp_completion,
  nix = lsp_completion,
  tex = lsp_completion,
  haskell = lsp_completion,

  -- For git commit and text only do luasnip
  NeogitCommitMessage = cdef.luasnip,
  gitcommit = cdef.luasnip,
  text = cdef.luasnip,
  markdown = md_complete
}
```
</details>

<details>
  <summary>mappings.lua</summary>

```lua
-- mappings.lua
-- Completion and so on
require "completree-config"
local complementree = require 'complementree'
local luasnip = require 'luasnip'
local rt = function(codes)
  return vim.api.nvim_replace_termcodes(codes, true, true, true)
end

local call = vim.api.nvim_call_function

local function feed(codes)
  local keys = rt(codes)
  vim.api.nvim_feedkeys(keys, 'n', true)
end

local function sjump()
  vim.schedule(function()
    if luasnip.jumpable(1) and luasnip.in_snippet() then
      luasnip.jump(1)
    end
  end)
end

function tab_complete()
  if vim.fn.pumvisible() == 1 then
    return feed '<C-N>'
  elseif vim.api.nvim_get_current_line():sub(1, vim.fn.getcurpos()[3] - 1):match("^%s*$") then
    return feed '<Tab>'
  end

  if not complementree.complete() then
    -- Maybe we did not complete, and I actually wanted to jump
    sjump()
  end
end

function cr_confirm()
  if vim.fn.pumvisible() == 1 then
    feed '<C-Y>'
    -- sjump()
  else
    feed '<CR>'
  end
end

function backspace()
  local pumvisible = vim.fn.pumvisible()
  print(pumvisible)
  feed '<BS>'
  vim.schedule(function()
    if pumvisible == 1 then
      complementree.complete(true)
    end
  end)
end
```
</details>

<details>
  <summary>mappings.vim</summary>

```vim
inoremap <silent> <CR> <Cmd>lua cr_confirm()<CR>

imap <silent> <Tab> <CMD>lua tab_complete()<CR>
smap <silent> <Tab> <CMD>lua tab_complete()<CR>

imap <silent> <BS> <CMD>lua backspace()<CR>
smap <silent> <BS> <CMD>lua backspace()<CR>

smap <silent> <C-l> <Plug>luasnip-jump-next
imap <silent> <C-l> <Plug>luasnip-jump-next

imap <expr> <S-Tab> pumvisible() ? "\<C-P>" : "\<S-TAB>"
```
</details>