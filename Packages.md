# Package Documentation

Complete overview of all available dotfiles packages and their configurations.

## Shell Packages

### Bash
- **Location**: `packages/shell/bash`
- **Config**: `~/.config/bash/`
- **Features**: Enhanced history, improved completion, colored output
- **Installation**: `make bash`

### Zsh
- **Location**: `packages/shell/zsh`
- **Config**: `~/.config/zsh/`
- **Features**: Modern shell with enhanced completion, git integration, custom prompt
- **Installation**: `make zsh`

## Editor Packages

### Emacs
- **Location**: `packages/editors/emacs`
- **Config**: `~/.config/emacs/`
- **Features**: XDG-compliant, MELPA packages, modular configuration
- **Installation**: `make emacs`
- **Documentation**: [Emacs](Emacs)

### Nano
- **Location**: `packages/editors/nano`
- **Config**: `~/.config/nano/`
- **Features**: Enhanced syntax highlighting, improved key bindings
- **Installation**: `make nano`

### Visual Studio Code
- **Location**: `packages/editors/vscode`
- **Config**: `~/.config/Code/`
- **Features**: Settings sync, extension management, custom themes
- **Installation**: `make vscode`

## Development Packages

### Git
- **Location**: `packages/development/git`
- **Config**: `~/.config/git/`
- **Features**: Aliases, enhanced diff tools, proper user configuration
- **Installation**: `make git`

## Desktop Packages

### i3 Window Manager
- **Location**: `packages/desktop/i3`
- **Config**: `~/.config/i3/`
- **Features**: Tiling window management, custom key bindings
- **Installation**: `make i3`
- **Documentation**: [i3 Tiles](i3-Tiles)
- **Platform**: Linux only

### Terminal
- **Location**: `packages/desktop/terminal`
- **Config**: Various terminal-specific locations
- **Features**: Terminal emulator configurations
- **Installation**: `make terminal`

## Tool Packages

### Tmux
- **Location**: `packages/tools/tmux`
- **Config**: `~/.config/tmux/`
- **Features**: Custom prefix key, mouse support, enhanced colors
- **Installation**: `make tmux`
- **Documentation**: [Tmux](Tmux)

### Htop
- **Location**: `packages/tools/htop`
- **Config**: `~/.config/htop/`
- **Features**: System monitor with custom display settings
- **Installation**: `make htop`

### GnuPG
- **Location**: `packages/tools/gnupg`
- **Config**: `~/.gnupg/`
- **Features**: GPG configuration for encryption and signing
- **Installation**: `make gnupg`

## Package Categories

### Install by Category
```bash
# Shell configurations
make shell          # bash, zsh

# Editor configurations
make editors         # emacs, nano, vscode

# Development tools
make development     # git

# Desktop environment
make desktop         # i3, terminal

# System tools
make tools           # tmux, htop, gnupg
```

## XDG Compliance

All packages follow the XDG Base Directory Specification:

| Directory         | Purpose             | Examples                  |
| ----------------- | ------------------- | ------------------------- |
| `~/.config/`      | Configuration files | `emacs/`, `git/`, `tmux/` |
| `~/.local/share/` | Data files          | `emacs/packages/`         |
| `~/.cache/`       | Cache files         | `emacs/auto-saves/`       |
| `~/.local/state/` | State files         | `bash/history`            |

## Dependencies

### Required
- **GNU Stow** - Package management and symlink creation
- **Git** - Version control for dotfiles repository

### Optional (per package)
- **Emacs 27.1+** - For emacs package
- **Tmux** - For tmux package
- **i3** - For i3 package (Linux only)
- **Various shells** - bash, zsh as needed

## Installation Methods

### Individual Packages
```bash
make emacs
make zsh
make tmux
```

### Multiple Packages
```bash
make emacs zsh tmux git
```

### All Packages
```bash
make install
```

### Force Installation (overwrite existing)
```bash
make force-install
```

## Customization

### Local Overrides
Each package supports local customization files that won't be tracked by git:

```bash
# Shell configurations
~/.config/zsh/zshrc.local
~/.config/bash/bashrc.local

# Git configuration
~/.config/git/config.local

# Emacs configuration
~/.config/emacs/user/user-setup.el
```

### Package-Specific Settings
Refer to individual package documentation for detailed customization options.

## Maintenance

### Update All Packages
```bash
git pull origin main
make restow
```

### Remove Packages
```bash
make uninstall
# or individual packages
make uninstall-emacs
```

### Clean Broken Links
```bash
make clean
```
