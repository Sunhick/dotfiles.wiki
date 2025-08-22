# i3 Window Manager (Linux)

XDG-compliant i3 window manager configuration for efficient tiling window management.

## Installation

```bash
make i3
# or directly with stow
cd packages/desktop && stow i3 -t ~
```

## Configuration Location

- **Config**: `~/.config/i3/config` - Main i3 configuration file

## Key Features

- Custom key bindings optimized for productivity
- XDG-compliant configuration location
- Integrated with system tools and applications
- Clean, minimal setup

## Essential Key Bindings

### Window Management
- `Mod + Enter` - Open terminal
- `Mod + d` - Application launcher (dmenu)
- `Mod + Shift + q` - Close window
- `Mod + f` - Toggle fullscreen

### Navigation
- `Mod + h/j/k/l` - Move focus (vim-style)
- `Mod + Shift + h/j/k/l` - Move window
- `Mod + 1-9` - Switch to workspace
- `Mod + Shift + 1-9` - Move window to workspace

### Layout
- `Mod + s` - Stacking layout
- `Mod + w` - Tabbed layout
- `Mod + e` - Toggle split layout
- `Mod + v` - Split vertically
- `Mod + b` - Split horizontally

## System Integration

- Status bar with system information
- Application shortcuts
- Workspace management
- Screen management for multi-monitor setups

## Resources

- [i3 Official Documentation](https://i3wm.org/docs/)
- [i3 Reference Card](https://i3wm.org/docs/refcard.html)
- [Installation Guide for Ubuntu](https://www.maketecheasier.com/install-use-i3-window-manager-ubuntu/)
- [Mod1 vs Mod4 Explanation](https://www.reddit.com/r/i3wm/comments/5le5nn/mod1_vs_mod4_alt_vs_super/)
- [i3 Screencast Tutorial](https://youtu.be/Wx0eNaGzAZU)

## Customization

The configuration file is well-commented and can be easily customized for personal preferences. Common modifications include:

- Changing the modifier key (Mod1 vs Mod4)
- Adding custom application shortcuts
- Modifying workspace names and assignments
- Adjusting colors and themes
