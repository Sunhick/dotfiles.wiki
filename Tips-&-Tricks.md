# Tips & Tricks

## General Dotfiles Management

### Quick Package Installation
```bash
# Install specific packages
make emacs zsh tmux

# Install by category
make shell editors tools
```

### Troubleshooting Stow Conflicts
```bash
# Check what would be installed (dry run)
stow -n -v emacs

# Force installation (overwrite existing files)
make force-install

# Clean up broken symlinks
make clean
```

### Local Customizations
Create local override files that won't be tracked by git:
```bash
# For zsh
touch ~/.config/zsh/zshrc.local

# For bash
touch ~/.config/bash/bashrc.local

# For git
touch ~/.config/git/config.local
```

## Emacs Tips

### Essential Productivity Tips
- Use `C-x C-f` with tab completion for fast file navigation
- `M-x occur` to search for patterns across the current buffer
- `C-x r m` to bookmark frequently accessed files
- `M-x package-list-packages` to browse and install new packages

### Configuration Management
- Restart Emacs after major configuration changes
- Use `M-x eval-buffer` to reload configuration files
- Check `*Messages*` buffer for startup errors

### Resources
- [Emacs Tips Collection](http://www.star.bris.ac.uk/bjm/emacs-tips.html)
- [Emacs Manual](https://www.gnu.org/software/emacs/manual/html_node/emacs/)

## Shell Configuration

### Zsh Enhancements
- Tab completion is configured for common commands
- History search with arrow keys
- Git integration shows branch status in prompt

### Bash Features
- Enhanced history with timestamps
- Improved tab completion
- Colored output for ls and grep

## Tmux Workflow

### Key Bindings (Prefix: `)
- `` ` c`` - Create new window
- `` ` n`` - Next window
- `` ` p`` - Previous window
- `` ` r`` - Reload configuration
- `Alt + 1-9` - Quick window switching

### Session Management
```bash
# Create named session
tmux new-session -s work

# Attach to session
tmux attach -t work

# List sessions
tmux list-sessions
```

## XDG Compliance Benefits

### Clean Home Directory
- No more dot-file clutter in `~/`
- Organized configuration in `~/.config/`
- Separate data and cache directories

### Backup Strategy
```bash
# Backup all configurations
tar -czf dotfiles-backup.tar.gz ~/.config/

# Backup specific application
tar -czf emacs-backup.tar.gz ~/.config/emacs/
```

## Development Workflow

### Git Integration
- Pre-configured aliases for common operations
- Enhanced diff and merge tools
- Proper user configuration templates

### Editor Integration
- Consistent configuration across nano, emacs, and vscode
- Shared themes and color schemes where possible
- Language-specific settings

## Maintenance

### Regular Updates
```bash
# Update dotfiles repository
git pull origin main

# Reinstall packages after updates
make restow
```

### Health Checks
```bash
# Verify stow installation
make check-stow

# Check for broken symlinks
find ~ -type l -exec test ! -e {} \; -print
```
