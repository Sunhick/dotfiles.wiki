# Tmux Key Bindings

A reference for every key binding in the [tmux config](https://github.com/Sunhick/dotfiles/tree/master/tmux) — the custom ones and the built-ins worth knowing. The config is laid out so that the keys you use most are easy to reach on a [Miryoku](https://github.com/manna-harbour/miryoku) split keyboard, and it works the same way on a regular keyboard.

Source files:

- `tmux/.config/tmux/tmux.conf` - settings and bindings that work on every tmux version
- `tmux/.config/tmux/tmux-modern.conf` - tmux >= 2.4 (macOS, current distros)
- `tmux/.config/tmux/tmux-legacy.conf` - tmux < 2.4 (tmux 1.8 on Amazon Linux 2)

The modern and legacy files bind the same keys and do the same things. Only the command syntax differs.

## The prefix: backtick

```tmux
unbind C-b
set-option -g prefix `
bind ` send-prefix
```

The prefix is `` ` `` (backtick) instead of `Ctrl-b`. It's one key with no modifier. To type a literal backtick, press it twice (`` ` ` ``).

On Miryoku, `` ` `` is on the NUM layer (hold the Backspace thumb, left pinky bottom row). Digits, `[ ] ; = \ -` are on the same layer, so you can do most prefix commands without letting go of the thumb key:

```
` 1..9  window      ` [  copy mode     ` ]  paste       ` ;  last pane
` \     side split  ` -  stacked split ` =  choose buffer
```

In the tables below, `` ` x `` means "press the prefix, release it, then press `x`". Keys marked repeatable can be pressed again without the prefix as long as you're within `repeat-time` (1 second).

## Configuration

| Keys | Action |
|------|--------|
| `` ` r `` | Reload `~/.config/tmux/tmux.conf` and show "Config reloaded!" |
| `` ` ? `` | List all key bindings (built-in) |
| `` ` : `` | tmux command prompt (built-in, emacs keys) |

## Sessions

| Keys | Action |
|------|--------|
| `` ` N `` | New session |
| `` ` C-s `` | Choose a session from a tree (see the [plugin note](#plugins-tmux-resurrect--continuum)) |
| `` ` s `` | Choose a session (built-in) |
| `` ` $ `` | Rename the session (built-in) |
| `` ` d `` | Detach (built-in) |
| `` ` ( `` / `` ` ) `` | Previous / next session (built-in) |

## Windows

Windows are numbered from 1 and get renumbered when one closes, so `` ` 1 `` is always the leftmost window. Programs can't rename windows (`allow-rename off`), so a name you set with `` ` , `` stays.

| Keys | Action |
|------|--------|
| `` ` c `` | New window, **starting in the current pane's directory** |
| `` ` 1 `` … `` ` 9 `` | Go to window N (built-in) |
| `` ` n `` / `` ` p `` | Next / previous window (repeatable: `` ` n n n ``) |
| `` ` C-n `` / `` ` C-p `` | Next / previous window (hold Ctrl through the prefix) |
| `` ` Tab `` | Last active window |
| `` ` w `` | Choose a window from a tree (built-in) |
| `` ` , `` | Rename the window (built-in) |
| `` ` & `` | Kill the window (built-in, asks first) |

**Alt+number and Alt+N/P aren't bound on purpose.** Binding them without the prefix would take them away from Emacs `digit-argument` and from `M-n`/`M-p` history in readline, the minibuffer, and comint. On Miryoku, Alt+digit would also need three keys at once (NUM thumb + Alt + digit). `` ` <digit> `` does the same job on one layer.

## Panes

### Splitting

Every split starts in the current pane's directory.

| Keys | Action |
|------|--------|
| `` ` \ `` | Split side by side (left / right) |
| `` ` \| `` | Split side by side (same as `` ` \ ``; needs Shift) |
| `` ` % `` | Split side by side (tmux default key) |
| `` ` - `` | Split stacked (top / bottom) |
| `` ` " `` | Split stacked (tmux default key) |

`\` and `-` are the main keys because they're on the Miryoku NUM layer next to the prefix. `|` needs SYM + Shift.

### Moving between panes

| Keys | Action |
|------|--------|
| `` ` h `` `` ` j `` `` ` k `` `` ` l `` | Go to the pane left / down / up / right |
| `` ` ← ↓ ↑ → `` | Same, with arrow keys (repeatable: `` ` → → ``) |
| `` ` ; `` | Last active pane (built-in) |
| `` ` o `` | Next pane (built-in) |
| `` ` q `` | Show pane numbers; press a number to go to that pane (built-in) |

On Miryoku the arrows are on the NAV layer (hold Space, arrows on `J K L '`).

### Resizing and layout

| Keys | Action |
|------|--------|
| `` ` H `` `` ` J `` `` ` K `` `` ` L `` | Resize 5 cells left / down / up / right (repeatable) |
| `` ` z `` | Zoom the pane in or out (built-in) |
| `` ` Space `` | Switch to the next layout (built-in) |
| `` ` { `` / `` ` } `` | Swap the pane with the previous / next one (built-in) |
| `` ` ! `` | Move the pane into its own window (built-in) |
| `` ` x `` | Kill the pane (built-in, asks first) |

You can also drag pane borders with the mouse (mouse support is on).

### Pane utilities

| Keys | Action |
|------|--------|
| `` ` S `` | Toggle `synchronize-panes`: what you type goes to every pane in the window |
| `` ` C-l `` | Clear the screen **and** the scrollback history of the pane |

Use `` ` S `` to run the same command on several SSH hosts at once. Turn it off when you're done.

## Pane surgery

Pane surgery means moving panes between windows and sessions, pulling them out into their own window, or merging them back. Only some of it has a default key. The rest you type at the `` ` : `` prompt.

### The marked pane

A **marked pane** is how you tell tmux which pane to move. Mark the pane, go to where it should end up, and run the command. `join-pane`, `move-pane`, `swap-pane` and `swap-window` use the marked pane as their source when you don't pass `-s`.

| Keys | Action |
|------|--------|
| `` ` m `` | Mark or unmark the active pane (its border is highlighted) |
| `` ` M `` | Clear the mark |

### Keys

| Keys | Action |
|------|--------|
| `` ` ! `` | Break the pane out into a new window |
| `` ` { `` / `` ` } `` | Swap with the previous / next pane |
| `` ` C-o `` / `` ` M-o `` | Rotate all panes in the window forward / backward |
| `` ` Space `` | Switch to the next preset layout |
| `` ` M-1 `` … `` ` M-5 `` | even-horizontal, even-vertical, main-horizontal, main-vertical, tiled |
| `` ` M-6 `` / `` ` M-7 `` | main-horizontal-mirrored / main-vertical-mirrored (3.5+) |
| `` ` E `` | Make panes the same size without changing the layout (2.7+) |
| `` ` . `` | Move the window to another index or session (prompts) |
| `` ` > `` | Pane menu: swap, kill, respawn, mark, zoom (3.0+) |
| `` ` < `` | Window menu: swap left/right, kill, respawn, rename, new (3.0+) |

### Commands

Type these at the `` ` : `` prompt. Targets use the form `session:window.pane`.

| Command | What it does |
|---------|--------------|
| `join-pane` | Move the **marked** pane into the current window |
| `join-pane -s :3` | Move the active pane of window 3 into this window |
| `join-pane -s :3.2 -h -l 30%` | Move pane 2 of window 3 here, side by side, 30% wide (`%` needs 3.1+) |
| `join-pane -t :1` | Send the current pane to window 1 |
| `join-pane -t work:` | Send the current pane to the current window of session `work` |
| `join-pane -f -h -s :2` | Join at full height, next to the whole window, not just one pane (3.1+) |
| `break-pane -d` | Break the pane into a new window and stay where you are |
| `break-pane -n logs` | Break the pane into a new window named `logs` |
| `swap-pane` | Swap the current pane with the marked pane |
| `swap-pane -s :2.1 -t :1.0` | Swap any two panes, even across windows |
| `swap-window -t 1` | Swap the current window with window 1 (or the marked pane's window) |
| `swap-window -t -1` | Swap with the window to the left, i.e. move it left |
| `move-window -r` | Renumber all windows (happens on its own here because of `renumber-windows`) |
| `kill-pane -a` | Kill every pane in the window except the active one |
| `respawn-pane -k` | Restart the pane's command in place |
| `select-layout main-vertical` | Big pane on the left, the rest stacked on the right |

Add `-b` to `join-pane` to put the pane before (left of or above) the target instead of after it. Add `-Z` to `swap-pane`, `select-pane` or `rotate-window` to keep the window zoomed (3.1+).

### Recipes

- **Combine two windows side by side:** go to window 2, `` ` m ``, go to window 1, `` ` : `` `join-pane -h`.
- **Put the pane back:** `` ` ! `` breaks it out again. Then `` ` M `` clears the old mark.
- **Swap two panes that are far apart:** mark one with `` ` m ``, select the other, `` ` : `` `swap-pane`.
- **Move a window to another session:** `` ` . `` and type `othersession:`.
- **Rescue a crowded window:** `` ` z `` to zoom the pane you care about, or `` ` ! `` to give it its own window.

## Copy mode and the clipboard

Copy mode uses **emacs keys** (`mode-keys emacs`), plus a few keys that don't need a modifier.

### Entering copy mode

| Keys | Action |
|------|--------|
| `` ` [ `` | Enter copy mode (built-in) |
| `` ` Enter `` | Enter copy mode |
| `Shift+PgUp` | Enter copy mode and scroll up one page, **no prefix**. Leaves copy mode on its own when you scroll back to the bottom |
| Mouse wheel | Scroll back through history |

On Miryoku: hold Space (NAV), Shift on the left index finger, PgUp on the right hand.

### Inside copy mode

| Keys | Action |
|------|--------|
| `v` or `C-Space` | Start a selection |
| `y` or `M-w` | Copy the selection and leave copy mode |
| `C-Insert` | Copy (Miryoku's default Copy key) |
| `S-Delete` | Copy (Miryoku's default Cut key) |
| `C-s` / `C-r` | Search forward / backward |
| `C-a` / `C-e` | Start / end of line |
| `M-v` / `C-v` | Page up / down |
| `M-<` / `M->` | Top / bottom of history |
| `q` or `Escape` | Leave copy mode |

### Pasting

| Keys | Action |
|------|--------|
| `` ` ] `` | Paste the most recent buffer (built-in) |
| `` ` = `` | Choose a buffer to paste (built-in) |

Copies also go to the **system clipboard** through OSC 52 (`set-clipboard on`). This works in a local tmux on macOS, and in a tmux on a Linux host you've SSH'd into from the Mac. In iTerm2, turn on *General → Selection → Applications in terminal may access clipboard*.

## Plugins (tmux-resurrect + continuum)

The plugin keys work only on tmux >= 2.4 after TPM is installed (`make tpm`):

| Keys | Action |
|------|--------|
| `` ` I `` | Install the plugins (do this once after cloning TPM) |
| `` ` U `` | Update the plugins |
| `` ` M-u `` | Remove plugins that are no longer listed |
| `` ` C-s `` | tmux-resurrect: save the environment |
| `` ` C-r `` | tmux-resurrect: restore the environment |

tmux-continuum saves every 15 minutes and restores on its own when the tmux server starts, so you seldom need the manual keys.

> **Note:** tmux-resurrect's default save key is also `` ` C-s ``. TPM loads last, so when the plugins are installed, `` ` C-s `` **saves** the session instead of opening the session chooser. Use `` ` s `` to choose a session.

## Modern tmux features

`tmux.conf` sources `tmux-modern.conf` on tmux >= 2.4 and `tmux-legacy.conf` on older versions (tmux 1.8 on Amazon Linux 2). The keys above work on both. This section lists what you only get on a modern tmux.

### What tmux-modern.conf turns on

| Feature | Setting | Needs |
|---------|---------|-------|
| Gruvbox in true color (hex colors, `*-style` options) | `status-style`, `terminal-overrides ...:Tc` / `:RGB` | 2.2 (`Tc`); `RGB` on newer tmux |
| A single `mouse` option | `mouse on` | 2.1 |
| Focus events (Emacs and Vim notice when the pane gains or loses focus) | `focus-events on` | 1.9 |
| Extended keys (`C-Enter`, `C-S-<letter>` reach programs) | `extended-keys on` | 3.2 |
| Copy mode uses the `-T copy-mode` table and `send-keys -X` | `v`, `y`, `C-Insert`, `S-Delete` | 2.4 |
| `Shift+PgUp` leaves copy mode when you scroll back to the bottom | `copy-mode -eu` | 2.1 |
| Plugins: TPM, resurrect, continuum | `@plugin ...` | 1.9 |

### Built-in features on newer tmux

None of these need any config. Use them where your tmux version supports them (macOS has 3.8 from Homebrew).

| Keys / command | Feature | Since |
|----------------|---------|-------|
| `` ` s `` / `` ` w `` | Session and window tree with a live preview. In the tree, `x` kills, `X` kills the tagged items, `t` tags, `f` filters, `C-s` searches | 2.6 / 2.8 |
| `` ` f `` | Find a window by its contents or name | 3.0 (`-Z`) |
| `` ` < `` / `` ` > `` | Window and pane menus (also on right-click) | 3.0 |
| `` ` C `` | Customize mode: browse and change every option, with descriptions | 3.2 |
| `` ` / `` | Describe a key: press a key to see what it is bound to | 3.1 |
| `` ` ~ `` | Message log | — |
| `display-popup -E -w 80% -h 60% -d "#{pane_current_path}"` | Popup with a shell that closes when it exits (e.g. lazygit, fzf) | 3.2 |
| Copy mode `X` / `M-x` | Set a mark / jump to the mark | 3.2 |
| Copy mode `C-M-Up` / `C-M-Down` | Jump to the previous / next shell prompt (needs a shell that emits OSC 133) | 3.4 |
| Copy mode `L` | Turn line numbers on or off | 3.7 |
| `pane-scrollbars on` | Scrollbars on panes (auto-hide since 3.8) | 3.6 |
| `` ` BTab `` (Shift+Tab) | Fast session switcher (`switch-mode`) | 3.8 |

### Floating panes (3.7+)

Floating panes sit on top of the tiled layout. They behave like normal panes, so unlike popups they don't block the rest of the window. They arrived in 3.7, and 3.8 added moving and resizing from the keyboard and switching a pane between floating and tiled.

| Keys | Action |
|------|--------|
| `` ` * `` | New floating pane |
| `` ` @ `` | Switch the active pane between floating and tiled (3.8) |
| `` ` g `` then `1`-`4` | Move the floating pane to a corner (top-left, top-right, bottom-left, bottom-right) (3.8) |
| `` ` g `` then arrows | Move it to the middle of an edge (3.8) |
| `` ` g `` then `M-1`-`M-4` / `M-arrows` | Move it there and resize to half the screen (3.8) |
| `` ` g `` then `0` | Fill the window (3.8) |
| `` ` g `` then `,` / `.` | Menu: Move / Move & Resize (3.8) |
| Ctrl + mouse drag | Draw a new floating pane (3.8) |

Pane surgery works on floating panes too: `break-pane -W` floats a tiled pane, and `join-pane` tiles a floating pane again (3.8).

### Default keys this config replaces

Some of tmux 3.8's default keys are used for other things here. To get the old behavior, use the key or command on the right:

| Key | tmux default | Here | Use instead |
|-----|--------------|------|-------------|
| `` ` Tab `` | Fast window switcher (3.8) | Last window | `` ` w ``, or `` ` : `` `switch-mode -kw` |
| `` ` l `` | Last window | Pane right | `` ` Tab `` |
| `` ` L `` | Last client | Resize right | `` ` : `` `switch-client -l` |
| `` ` r `` | Redraw the client | Reload the config | `` ` : `` `refresh-client` |
| `` ` - `` | Delete the most recent buffer | Stacked split | `` ` = `` then `d` |

## Keys that don't need the prefix

To avoid clashing with Emacs and readline, only these keys work without the prefix:

| Keys | Action |
|------|--------|
| `Shift+PgUp` | Enter copy mode and scroll up |
| Mouse | Select and resize panes, switch windows, scroll, select text |

Modified arrows and Home/End (e.g. `S-Left` for Emacs windmove) go through to programs unchanged (`xterm-keys on`). On tmux >= 3.2, `extended-keys` also passes chords like `C-Enter` and `C-S-<letter>` to programs that ask for them.

## Quick reference card

```
PREFIX = `            (`` sends a literal backtick)

CONFIG     ` r reload      ` ? keys         ` : command
SESSION    ` N new         ` s choose       ` $ rename      ` d detach
WINDOW     ` c new         ` 1-9 go to      ` n/p next/prev ` Tab last
           ` , rename      ` & kill         ` w choose
SPLIT      ` \ side by side   ` - stacked   (both keep the current directory)
PANE       ` hjkl / arrows move   ` HJKL resize   ` ; last   ` z zoom
           ` S sync panes   ` C-l clear + history   ` x kill
SURGERY    ` m mark   ` M unmark   ` ! break out   ` { } swap   ` C-o rotate
           ` E spread   ` M-1..7 layouts   :join-pane [-h] [-s src] [-t dst]
FLOATING   ` * new   ` @ float/tile   ` g + 1-4/arrows move   (3.7+/3.8)
MENUS      ` < window   ` > pane   ` C customize   ` / describe key
COPY       ` [ / ` Enter / S-PgUp   v select   y copy   q quit
PASTE      ` ] paste   ` = choose buffer
PLUGINS    ` I install   ` C-s save   ` C-r restore
```

See also: [Tmux Power User Tips](Tmux-Power-User) for advanced copy mode, scripting, popups, hooks and nested tmux, and [Tmux](Tmux) for installation, the theme, and version support.
