## ~/.profile

Add the following to list [[Tmux]] sessions;

``` bash
#CDL -- list tmux sessions
if [ -z $TMUX ]; then
        cmd="tmux ls"
        eval $cmd |& boxes -d boxquote | sed "1 s/\[ /[ $cmd/"
fi
```