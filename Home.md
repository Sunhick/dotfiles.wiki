Welcome to the dotfiles wiki!

### Installation
Download and install the latest stable version of [emacs](https://emacsformacosx.com/).


use GNU stow to install the configuration files.
```sh
$ brew install stow
$ git clone --recursive git@github.com:Sunhick/dotfiles.git ~/.dotfiles
$ cd ~/.dotfiles
$ stow emacs zsh tmux
```

To remove/ uninstall
```sh
$ cd cd ~/.dotfiles
$ stow -D emacs zsh tmux
```