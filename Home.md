Dotfiles setup using a Git bare repository following the technique [here](https://news.ycombinator.com/item?id=11071754) and some ideas from [here](https://www.atlassian.com/git/tutorials/dotfiles).

# Overview

We use a Git bare repository in `$HOME/.config/dotfiles`. Then, we use an alias `dotf` to interact with the Git bare repository.

# Dotfiles on Linux

## Installation

```
alias dotf='git --git-dir=$HOME/.config/dotfiles/ --work-tree=$HOME'
git clone --bare git@github.com:icanalesm/dotfiles.git "$HOME/.config/dotfiles"
dotf checkout
dotf config --local status.showUntrackedFiles no
```

The `dotf checkout` command above might fail with a message stating that some files would be overwritten by `checkout`. If that is the case, either back up or remove the files and execute `dotf checkout` again. Then, create the required directories:

```
mkdir -p "$HOME/.cache"
mkdir -p "$HOME/.local/share"
mkdir -p "$HOME/.local/state"
```

## Keeping dotfiles up to date

The [`master`](https://github.com/icanalesm/dotfiles) branch corresponds to the Linux version. Thus, to push changes, make the commit(s) and then execute
```
dotf push origin master
```
To update to the newest version, execute
```
dotf pull origin master
```

# Dotfiles on macOS

## Installation

```
alias dotf='git --git-dir=$HOME/.config/dotfiles/ --work-tree=$HOME'
git clone --bare git@github.com:icanalesm/dotfiles.git "$HOME/.config/dotfiles"
dotf symbolic-ref HEAD refs/heads/macos
dotf checkout
dotf config --local status.showUntrackedFiles no
```

The `dotf checkout` command above might fail with a message stating that some files would be overwritten by `checkout`. If that is the case, either back up or remove the files and execute `dotf checkout` again. Then, create the required directories:

```
mkdir -p "$HOME/.local/share"
mkdir -p "$HOME/.local/state"
```

## Keeping dotfiles up to date

The [`macos`](https://github.com/icanalesm/dotfiles/tree/macos) branch corresponds to the macOS version. Thus, to push changes, make the commit(s) and then execute
```
dotf push origin macos
```
To update to the newest version, execute
```
dotf pull origin macos
```

## Special configuration

On older versions of macOS (e.g., Catalina), the native version of `ncurses` is old and does not work well with `TERM=tmux-256color` (see [here](https://github.com/tmux/tmux/issues/2262)). Fix this with the following (see [this](https://github.com/tmux/tmux/issues/2262#issuecomment-819569654)):
```
infocmp -x tmux-256color | sed -e 's/pairs#0x10000/pairs#0x1000/' -e 's/pairs#65536/pairs#32768/' > tmux-256color.src
/usr/bin/tic -x tmux-256color.src
```

# Add dependencies

## Vim plugins

```
mkdir $HOME/.config/vim/bundle
git clone git@github.com:tpope/vim-pathogen.git $HOME/.config/vim/bundle/vim-pathogen
git clone git@github.com:yegappan/lsp.git $HOME/.config/vim/bundle/lsp
git clone git@github.com:SirVer/ultisnips.git $HOME/.config/vim/bundle/ultisnips
git clone git@github.com:lervag/vimtex.git $HOME/.config/vim/bundle/vimtex
```

## Colour themes

```
git clone git@github.com:tinted-theming/tinted-shell.git $HOME/.config/shell/tinted-shell
git clone git@github.com:tinted-theming/tinted-tmux.git $HOME/.config/tmux/tinted-tmux
git clone git@github.com:tinted-theming/tinted-vim.git $HOME/.config/vim/bundle/tinted-vim
```