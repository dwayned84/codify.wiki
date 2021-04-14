Как установить Git на Linux?


https://git-scm.com/download/linux

which git\n
git --version

git config --global user.name “Your name” 
git config --global user.email “Your email”

git config --global core.editor “nano”
git config --global color.ui true

curl -0l https://github.com/git/git/raw/master/contrib/completion/git-completion.bash

vi .bashrc 

if [ -f ~/.git-completion.bash]; then
        source ~/.git-completion.bash
fi

git init