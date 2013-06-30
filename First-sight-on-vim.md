Introduction
---
I have discarded my windows almost two years involved in Ubuntu env. The first experience about Linux/Debain is the powerful apt-get tools to fetch open source software easily and the embeded text editor vim.

About Vim
---
+ It has multiple modes and differently write experience.`//TODO print the vim tutorial.`
+ All kinds of plugins.

The Vim Plugins
---
Step into [www.vim.org](http://www.vim.org), search the plugin, you can thousands of plugins list here. Sort by download, you can find vim popular plugins and internal essence.
+ Which language is vim used for coding? You can some popular lang like python, ruby on rails, c, java, javascript and vim initial purpose shell. As we all know, vim is a light-weight editor so that cannot contrast with powerful c/c++ and java ide. You can know what vim locate.
+ Utility in vim is important to provide vim like other ide, so choose the functions you like.
+ Color scheme I like the most popular one, you can see it download twice than runner-up.  

Install Vim and enrich it
---
> I have tested plugins taglist(file structure), nerd(file system structure) and use javascript and jquery.

```
filetype on
let Tlist_Auto_Highlight_Tag = 1
let Tlist_Auto_Open = 1
let Tlist_Auto_Update = 1
let Tlist_Close_On_Select = 0
let Tlist_Compact_Format = 0
let Tlist_Exit_OnlyWindow = 1
let NERDChristmasTree = 1
let NERDTreeWinPos = "right"
autocmd VimEnter * NERDTree
au BufRead,BufNewFile jquery.*.js set ft=javascript syntax=jquery
let g:molokai_original = 1
```