# Shell

## ZSH

### Custom grep widget (by @balta2ar)

```zsh
__grep() {
  local glob="$1"
  local cmd="sk --exact --ansi -i -c \"rg --glob $glob -S --color=always --line-number '{}'\" -m --color=16 | cut -f1,2 -d':' | awk '!x[\$0]++' | tac"
  setopt localoptions pipefail 2> /dev/null
  eval "$cmd" | while read item; do
    echo -n "${(q)item} "
  done
  local ret=$?
  echo
  return $ret
}

skim-grep-widget() {
  LBUFFER="${LBUFFER}$(__grep $LBUFFER)"
  local ret=$?
  zle reset-prompt
  return $ret
}

zle     -N   skim-grep-widget
# make sure to turn off flow control first (ctrl-s, ctrl-q) using:
# stty stop undef
# stty start undef
bindkey '^s' skim-grep-widget
```