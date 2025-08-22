# XDG-Compliant Dotfiles

Personal dotfiles managed with GNU Stow, following the XDG Base Directory Specification for clean and organized configuration management.

## Quick Start

```bash
git clone https://github.com/Sunhick/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
make install
```

## XDG Base Directory Specification

This dotfiles setup follows the XDG Base Directory Specification:

- **`~/.config/`** - Configuration files
- **`~/.local/share/`** - Data files
- **`~/.cache/`** - Cache files
- **`~/.local/state/`** - State files

### Benefits
- **Clean home directory** - No more dot-file clutter
- **Standardized locations** - Follows Linux/Unix standards
- **Better organization** - Logical separation of config, data, cache
- **Future-proof** - Modern applications expect XDG compliance

## Available Packages

### Shell
- **bash** - Bash shell configuration
- **zsh** - Zsh shell with modern features

### Editors
- **emacs** - XDG-compliant Emacs configuration with MELPA packages
- **nano** - Enhanced nano editor settings
- **vscode** - Visual Studio Code configuration

### Development Tools
- **git** - Git configuration and aliases

### Desktop Environment
- **i3** - i3 window manager configuration (Linux)
- **terminal** - Terminal emulator settings

### System Tools
- **tmux** - Terminal multiplexer with custom key bindings
- **htop** - System monitor configuration
- **gnupg** - GPG configuration

## Installation

### Install Everything
```bash
make install
```

### Install by Category
```bash
make shell       # bash, zsh
make editors     # emacs, nano, vscode
make development # git
make desktop     # i3, terminal
make tools       # tmux, htop, gnupg
```

### Install Individual Packages
```bash
make emacs
make zsh
make tmux
# ... any package name
```

## Management Commands

| Command              | Description                               |
| -------------------- | ----------------------------------------- |
| `make install`       | Install all packages                      |
| `make force-install` | Install all packages (overwrite existing) |
| `make uninstall`     | Remove all packages                       |
| `make restow`        | Restow all packages (uninstall + install) |
| `make clean`         | Remove broken symlinks                    |

## Requirements

- [GNU Stow](https://www.gnu.org/software/stow/) - Package management
- Git - Version control

### macOS Installation
```bash
brew install stow
```

### Linux Installation
```bash
# Ubuntu/Debian
sudo apt install stow

# Arch Linux
sudo pacman -S stow
```

## Structure

```
dotfiles/
├── packages/
│   ├── shell/          # bash, zsh
│   ├── editors/        # emacs, nano, vscode
│   ├── tools/          # tmux, htop, gnupg
│   ├── desktop/        # i3, terminal
│   └── development/    # git
├── management/stow/    # stow configuration
└── Makefile           # installation commands
```

Check out the [screenshots](Screenshots) and explore individual package documentation for detailed configuration information.
