# .bashrc
```
export PATH=~/bin:$PATH
export LANG=en_US.UTF-8

#export PROMPT_DIRTRIM=8
export PS1="\[\e]0;\w\a\][\e[32m\]\u@\h \[\e[35m\]\[\e[0m\] \[\e[33m\]\w\[\e[0m\]]\$ "

alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'
alias .....='cd ../../../..'
alias ......='cd ../../../../..'
alias .......='cd ../../../../../..'
alias ........='cd ../../../../../../..'
alias .........='cd ../../../../../../../..'
alias so='source ~/.bashrc'
alias rm='rm -i'

#findn() {
#  find 2>/dev/null -L -iname "$1" ${@:2}
#}
alias findn='find . -name $1  2>/dev/null'

alias cgrep='find . -name "*.c" -o -name "*.cpp" -o -name "*.cc"  | xargs grep $1 -n --color -s'
alias bgrep='find . -type f  | xargs grep $1 -ali -n --color -s'
alias xgrep='find . -name "*.xml" | xargs grep $1 -n --color -s'
alias jgrep='find . -name "*.java" | xargs grep $1 -n --color -s'
#alias cgrep='findn "*.c" | xargs grep $1 -n --color -s'


alias agrep='find . ! \( -name "*tags*" -o -name "*cscope*" -o -name "*.cmd" \) -not -path ".git/*" -not -path "out" | xargs grep $1 -n --color -s'
alias aagrep='find . ! \( -name "*tags*" -o -name "*cscope*"  \) | xargs grep $1 -n --color -s'
alias sgrep='find . -name "*.[sS]" | xargs grep $1 -n --color -s'
alias kgrep='find . -name "Kconfig" -o -name "Kconfig.*" | xargs grep $1 -n --color'
#alias xxgrep='find . -name "*" -type f | xargs  -i sh -c "echo {} &&  xxd -p {} | tr -d '\n' | grep -c $1"'
function xxgrep() {
        find . -name "*" -type f | xargs  -i sh -c "echo {} &&  xxd -p {} |  grep -c $1"
}

function xxxgrep() {
        find . -name "*" -type f | xargs  -i sh -c "echo {} &&  xxd -p {} | tr -d '\n' | grep -c $1"
}

alias defgrep='find . -name "*defconfig" | xargs grep $1 -n --color -s'
alias ogrep='find . -name "*.o" -o -name "*.a" | xargs grep $1 -n --color -s'
alias hgrep='find . -name "*.h" -o -name "*.hh" -o -name "*.hpp" | xargs grep $1 -n --color -s'
alias dtsgrep='find . -name "*.dts" -o -name "*.dtsi"  | xargs grep $1 -n --color -s'
alias shgrep='find . -name "*.sh" | xargs grep $1 -n --color -s'
alias mgrep='find . -name Makefile -o -name "*.mk" -o -name "*.make" -o -name makefile -o -name "Makefile.*" | xargs grep $1 -n --color -s'
alias mapgrep='find . -name "*.map" | xargs grep $1 -n --color -s'
alias ocgrep="find . -name '*.o' | sed -e 's/o$/c/g' | xargs grep $1 -n --color -s"
alias osgrep="find . -name '*.o' | sed -e 's/o$/S/g' | xargs grep $1 -n --color -s"
alias cssgrep="find . -name '*.css' |  xargs grep $1 -n --color -s"
alias confgrep="find . -name '*.conf' |  xargs grep $1 -n --color -s"
alias bbgrep="find . -name '*.bb*' |  xargs grep $1 -n --color -s"
alias xmlgrep="find . -name '*.xml' |  xargs grep $1 -n --color -s"
alias rungrep="find . -name '*.run' |  xargs grep $1 -n --color -s"
alias loggrep="find . -name '*.log' |  xargs grep $1 -n --color -s"
alias txtgrep="find . -name '*.txt' |  xargs grep $1 -n --color -s"
alias d2h="printf '%x\n' $1"
alias cppa="cp --parents"

alias rmo='find . -name "*.o" | xargs rm $1'
# User specific aliases and functions

alias vi='vim'
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
# for cygwin
alias ls="ls -F --color=auto"
alias makej="make -j12"
#alias make="make -j1"
alias makeu="make -j12 && ./up.sh"

alias mkcscope="find . \( -name '*.c' -o -name '*.h' -o -name '*.s' -o -name '*.S' \) -print > cscope.files && cscope -i cscope.files"

alias ll='ls -alF'




```



