- [scrooloose/syntastic](https://github.com/vim-syntastic/syntastic) 语法检查插件
- [psf/black](https://github.com/psf/black) Python 代码格式化工具

## 配置流程

查看 syntastic 的配置文档[关于 syntastic-checkers 部分](https://github.com/vim-syntastic/syntastic/blob/master/doc/syntastic-checkers.txt#L5092)

1. 参考了一些其他人的配置 flake8 的代码检查插件可以与 black 结合使用。
2. 参考 [syntastic 的官方推荐配置](https://github.com/vim-syntastic/syntastic#3-recommended-settings)

```vim
" syntastic
set statusline+=%#warningmsg#
set statusline+=%{SyntasticStatuslineFlag()}
set statusline+=%*
let g:syntastic_always_populate_loc_list = 1
let g:syntastic_auto_loc_list = 1
let g:syntastic_check_on_open = 1
let g:syntastic_check_on_wq = 0
let g:syntastic_python_checkers = ['flake8']
```

为了保证 black 格式化过的代码基本兼容 flake8 的语法检查，于是需要配置一下

[flake8 配置文件位置](https://flake8.pycqa.org/en/latest/user/configuration.html#configuration-locations)

```bash
# $ cat ~/.flake8
[flake8]
select = C,E,F,W,B,B950
extend-ignore = E501
```

### 参考文档
- [why-you-should-use-black-for-your-python-style-linting/](http://www.locallyoptimal.com/blog/2019/08/23/why-you-should-use-black-for-your-python-style-linting)


