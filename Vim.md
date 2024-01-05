## Write file without permisission

```
:w !sudo tee %
```
## YouCompleteMe plugin for vim

- https://github.com/junegunn/vim-plug
- https://github.com/ycm-core/YouCompleteMe

```bash
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

Create `.vimrc` file and add the following:

```
call plug#begin()
Plug 'ycm-core/YouCompleteMe'
call plug#end()
```

Launch `vim` and run the command `:PlugInstall`, then exit.

```bash
cd ~/.vim/plugged/YouCompleteMe
python3 install.py
```
### To disable the help/preview window

```
:set completeopt-=preview
```