Dotfiles setup using a Git bare repository following the technique [here](https://news.ycombinator.com/item?id=11071754) and some ideas from [here](https://www.atlassian.com/git/tutorials/dotfiles).

# Overview

We use a Git bare repository in `$HOME/.config/dotfiles`. Then, we use an alias `dotf` to interact with the Git bare repository.

# Install dotfiles

```
alias dotf='git --git-dir=$HOME/.config/dotfiles/ --work-tree=$HOME'
git clone --bare git@github.com:icanalesm/dotfiles.git $HOME/.config/dotfiles
dotf checkout
```

The last command above might fail with a message stating that some files would be overwritten by `checkout`. If that is the case, either back up or remove the files and execute `dotf checkout` again.

Optionally, configure the repository to not show the status of files that have not explicitly been tracked
```
dotf config --local status.showUntrackedFiles no
```