# Emacs Key Bindings

A reference for every key binding in the [Emacs config](https://github.com/Sunhick/dotfiles/tree/master/emacs): the custom ones, the package ones, and the built-ins worth knowing. The config is set up so that the keys you use most are easy to reach on a [Miryoku](https://github.com/manna-harbour/miryoku) split keyboard (Totem, QWERTY, home-row mods). It works the same way on a regular keyboard.

Source files (under `emacs/.config/emacs/`):

- `base/base-keys.el` - modifiers, windmove, Miryoku clipboard keys
- `base/base-ui.el` - winner, the tab bar used as workspaces, `C-c t <n>`
- `base/base-emacs.el` - `M-SPC`, mouse in the terminal, `repeat-mode`
- `packages/pkg-initializer.el` - package bindings (magit, fzf, rg, multiple-cursors, org, proced, elfeed, agent-shell)

Notation: `C-` Control, `M-` Meta (Alt/Option), `S-` Shift, `s-` Super (Cmd). `C-x t 2` means press `C-x`, release, then `t`, then `2`.

## Modifiers

### macOS

```elisp
(setq mac-option-modifier 'meta          ; Option (left) = Meta
      mac-right-option-modifier 'none    ; Right Option types accented characters
      mac-command-modifier 'super)       ; Cmd = Super
```

This matches Linux: Alt is Meta and the GUI key is Super. Right Option stays a plain Option key so AltGr on Miryoku (hold `X` or `.`) can still type characters like `é`, the same as in the iTerm2 profile.

### Miryoku

Home-row mods are GACS on both hands: `A`/`'` = GUI, `S`/`L` = Alt, `D`/`K` = Ctrl, `F`/`J` = Shift. The rules the bindings follow:

- **Hold the modifier on the hand opposite the key.** `M-x` = `L` + `x`, `C-c` = `K` + `c`.
- **Use a prefix followed by plain keys**, not chords that hold two home-row mods at once. That's why the custom bindings are `C-c <letter> <letter>` and not things like `C-M-S-n`.
- **The NAV layer (hold Space) has the arrows and Home/End**, and the left-hand mods still work there. So `S-<arrow>`, `C-<home>` and `C-<end>` are easy chords across the two hands.

## Custom bindings at a glance

Every binding the config adds, in one table. The sections below explain each one.

| Keys | Command | Where |
|------|---------|-------|
| `S-<left/right/up/down>` | Move to the window in that direction (wraps around) | `windmove` |
| `C-c <left>` / `C-c <right>` | Undo / redo a window layout change | `winner-mode` |
| `C-c t 1` … `C-c t 5` | Go to tab (workspace) 1–5 | `base-ui.el` |
| `M-SPC` | `cycle-spacing`: one space → no space → original | `base-emacs.el` |
| `<again>` / `<redo>` / `s-Z` | `undo-redo` | `base-keys.el` |
| `C-x g` | Magit status | magit |
| `C-c f f` / `g` / `d` / `s` / `p` | fzf: git files / git / directory / git grep / projectile | fzf |
| `C-c s` | ripgrep menu | rg |
| `C-c m n` / `p` / `a` / `l` | Multiple cursors: next / previous / all like this / one per line | multiple-cursors |
| `C-c c` | Org capture | org |
| `C-c a` | Org agenda | org |
| `C-c l` | Org: store a link | org |
| `C-c p` | proced (process list) | proced |
| `C-c r` | elfeed (RSS) | elfeed |
| `C-c k` | Kiro agent shell (only if agent-shell is installed) | agent-shell |
| `b` in an elfeed article | Open the article in eww, not the external browser | elfeed |
| `C-c C-r` / `C-c C-g` / `C-c C-f` | Go: remove unused imports / jump to imports / gofmt (`go-mode` only) | go-mode |

All the global custom keys are under `C-c <letter>`, which Emacs keeps free for users. The letters in use are `a c f k l m p r s t`.

## Windows

### Moving between windows

| Keys | Action |
|------|--------|
| `S-<arrow>` | Move to the window left / right / up / down. Wraps around the frame edge (`windmove-wrap-around`) |
| `C-x o` | Next window. Keep pressing `o` to go on, `O` to go back (repeat-mode) |
| `C-x 4 4 <cmd>` | Show the result of the next command in another window (28+) |
| `C-x 4 1 <cmd>` | Show the result of the next command in this window (28+) |

To use `S-<arrow>` on Miryoku: hold Space (NAV), hold Shift on the left index finger, and press an arrow with the right hand. It also works inside tmux, which passes modified arrows through (`xterm-keys on`).

**Org also uses `S-<arrow>`** (cycle TODO state and priority, change timestamps, change list bullets). The config hooks windmove into `org-shift*-final-hook`, as the Org manual recommends. On a heading or timestamp, Org gets the key. Anywhere else in an Org buffer, `S-<arrow>` moves between windows.

### Splitting, closing, resizing

| Keys | Action |
|------|--------|
| `C-x 2` / `C-x 3` | Split stacked / side by side |
| `C-x w 2` / `C-x w 3` | Split the **whole frame** (the root window) stacked / side by side (29+) |
| `C-x 0` / `C-x 1` | Close this window / close all other windows |
| `C-x 4 0` | Kill the buffer and close its window |
| `C-x ^` | Make the window taller. Keep pressing `^` (repeat-mode); `v` makes it shorter |
| `C-x }` / `C-x {` | Make it wider / narrower. Then `}` `{` repeat |
| `C-x +` | Make all windows the same size |
| `C-x -` | Shrink the window to fit its buffer |
| `C-x w -` | Fit the window to its buffer (29+) |

### Window surgery

| Keys / command | Action |
|----------------|--------|
| `C-c <left>` | **winner-undo**: go back to the previous window layout. Keep pressing `<left>` to go further back |
| `C-c <right>` | winner-redo. Then `<right>` repeats |
| `C-x w ^ f` | Move the window into a new frame (tear it off) |
| `C-x w ^ t` | Move the window into a new tab |
| `C-x t ^ f` | Move the whole tab into a new frame |
| `C-x w d` | Toggle whether the window is dedicated to its buffer (30+) |
| `C-x w s` | Show / hide side windows |
| `C-x w 0` | Close every window that shows a given buffer |
| `C-x w q` | Quit the window (`quit-window`) |
| `M-x window-swap-states` | Swap this window with the next one: buffers, point and scroll position |
| `M-x windmove-swap-states-left/right/up/down` | Swap with the window in that direction |
| `M-x windmove-delete-left/right/up/down` | Close the window in that direction |

Undoing with winner is the safe way to experiment: `C-x 1` to focus on one window, then `C-c <left>` to get the old layout back.

## Tabs as workspaces

`tab-bar-mode` is on, but the tab bar is hidden (`tab-bar-show nil`). Tabs work like tmux windows: each one has its own window layout. New tabs open on `*scratch*`.

| Keys | Action |
|------|--------|
| `C-c t 1` … `C-c t 5` | Go to tab N |
| `C-<tab>` / `C-S-<tab>` | Next / previous tab |
| `C-x t 2` | New tab |
| `C-x t 0` | Close the tab |
| `C-x t 1` | Close all other tabs |
| `C-x t o` / `C-x t O` | Next / previous tab. Then `o` `O` repeat |
| `C-x t RET` | Switch to a tab by name |
| `C-x t r` | Rename the tab |
| `C-x t u` | Reopen the last closed tab |
| `C-x t m` / `C-x t M` | Move the tab right / to a position. Then `m` `M` repeat |
| `C-x t t <cmd>` | Open the result of the next command in a new tab (28+) |

`C-c t <n>` exists so you don't have to hold Meta while on the NUM layer (the default for numbered tabs would be `M-<n>`). `M-<digit>` stays as `digit-argument`. tmux makes the same choice.

## Repeat mode

`repeat-mode` (28+) is on. After certain commands, you can press the last key again **without the prefix**. A repeat keeps going until you press any other key.

| Start with | Then repeat with |
|------------|------------------|
| `C-x o` | `o` next window, `O` previous window |
| `C-x ^`, `C-x {`, `C-x }` | `^` taller, `v` shorter, `{` narrower, `}` wider |
| `C-c <left>` / `C-c <right>` | `<left>` / `<right>` (winner undo / redo) |
| `C-x t o` / `C-x t O` | `o` / `O` (tabs) |
| `C-x t m` | `m` / `M` (move tab) |
| `C-x u` | `u` (undo again) |
| `C-x <left>` / `C-x <right>` | `<left>` / `<right>` (previous / next buffer) |
| `M-g n` / `M-g p` | `n` / `p` (next / previous error or grep hit) |
| `C-x [` / `C-x ]` | `[` / `]` (pages) |

## Editing

| Keys | Action |
|------|--------|
| `M-SPC` | `cycle-spacing`: one space, then none, then back to the original |
| `C-/` or `<undo>` | Undo |
| `C-?`, `<again>`, `<redo>`, `s-Z` | Redo (`undo-redo`, 28+) |
| `S-<insert>` | Paste (yank) |
| `C-<insert>` | Copy (kill-ring-save) |
| `S-<delete>` | Cut (kill-region) |
| `C-<home>` / `C-<end>` | Start / end of the buffer (same as `M-<` / `M->`) |
| `s-c` / `s-v` / `s-x` / `s-z` | Copy / paste / cut / undo with Cmd (macOS GUI defaults) |

The Miryoku clipboard keys (`<undo>`, `<again>`, `S-<insert>`, `C-<insert>`, `S-<delete>`) already work in Emacs by default. The config only adds Redo. `C-<home>`/`C-<end>` are the easy way to the start and end of the buffer on Miryoku: NAV + left Ctrl + Home (`M`) / End (`/`). `M-<` and `M->` would need Alt and Shift together on one hand.

### Multiple cursors

| Keys | Action |
|------|--------|
| `C-c m n` | Add a cursor at the next occurrence of the selection |
| `C-c m p` | Add a cursor at the previous occurrence |
| `C-c m a` | Add a cursor at every occurrence |
| `C-c m l` | One cursor per line in the region |
| `C-g` | Back to one cursor |
| `C-'` | Hide lines that have no cursor |

### Pairs and help with keys

- **smartparens** pairs brackets and quotes in every buffer (`smartparens-global-mode`). It doesn't bind any keys.
- **which-key** (built in since 30) shows the keys you can press next, 0.5 s after a prefix. It shows them in the minibuffer. Press `C-h` after a prefix (e.g. `C-x C-h`) to see the list at once.

## Completion

### Minibuffer: vertico + orderless + marginalia

| Keys | Action |
|------|--------|
| `C-n` / `C-p`, `<down>` / `<up>` | Next / previous candidate |
| `M-<` / `M->` | First / last candidate |
| `C-v` / `M-v` | Page down / up |
| `TAB` | Insert the candidate into the minibuffer (to keep editing) |
| `RET` | Accept the candidate |
| `M-RET` | Accept exactly what you typed (e.g. to create a new file whose name matches an existing one) |
| `M-w` | Copy the current candidate |

**orderless**: type parts of the name separated by spaces, in any order. `buf kill` matches `kill-buffer`. Prefixes change how a part matches:

| Prefix | Meaning | Example |
|--------|---------|---------|
| `!` | Must **not** match | `!test` |
| `^` | Starts with | `^org` |
| `=` | Literal text, not a regexp | `=c++` |
| `,` | Initials | `,ffap` matches `find-file-at-point` |
| `~` | Flex: the letters in order, with gaps | `~fnd` |
| `&` | Matches the annotation (marginalia text) | `&keybinding` |
| `%` | Ignores accents | `%cafe` matches `café` |

File names use `partial-completion` instead, so `~/.c/em/i` expands to `~/.config/emacs/init.el`.

**marginalia** shows a note next to each candidate (docstring, key binding, file size, mode). It has no keys.

### In the buffer: corfu

The corfu popup opens by itself after 2 characters and a 0.2 s pause.

| Keys | Action |
|------|--------|
| `C-n` / `C-p`, `<down>` / `<up>` | Next / previous candidate |
| `TAB` | Complete the common part |
| `RET` | Insert the candidate |
| `M-SPC` | Insert a separator, so you can type the next orderless part |
| `M-h` | Show the candidate's documentation |
| `M-g` | Go to where the candidate is defined |
| `C-g` | Close the popup |

While the popup is open, `M-SPC` inserts a separator for orderless instead of running `cycle-spacing`. If nothing matches, the popup stays open after a separator (`corfu-quit-no-match 'separator`) and closes otherwise.

## Search

| Keys | Action |
|------|--------|
| `C-c f f` | fzf over git-tracked files |
| `C-c f g` | fzf over git (repo files) |
| `C-c f d` | fzf over a directory |
| `C-c f s` | fzf over `git grep` results |
| `C-c f p` | fzf over the projectile project |
| `C-c s` | ripgrep menu (search in a directory or project, literal or regexp) |
| `M-x rg-dwim` | ripgrep for the symbol at point |
| `C-s` / `C-r` | Incremental search forward / backward |
| `M-s .` | Search for the symbol at point |
| `M-s o` | `occur`: list every matching line |
| `C-x p g` | Search the project with a regexp |
| `M-%` / `C-M-%` | Query replace / regexp query replace |

## Projects, files, buffers

| Keys | Action |
|------|--------|
| `C-x p p` | Switch project |
| `C-x p f` | Find a file in the project |
| `C-x p b` | Switch to a project buffer |
| `C-x C-b` | **ibuffer** (`list-buffers` is aliased to it) |
| `M-x recentf-open` | Open a recent file (`recentf-mode` is on; no key bound) |
| `C-x r m` / `C-x r b` / `C-x r l` | Set / jump to / list bookmarks |

Emacs opens files where you last left the cursor (`save-place`) and remembers minibuffer history across sessions (`savehist`).

## Git

| Keys | Action |
|------|--------|
| `C-x g` | Magit status |
| `C-x M-g` | Magit dispatch (every Magit command, from any buffer) |
| `C-c M-g` | Magit commands for the current file (blame, log, diff, stage) |

> **Note:** the config removes Git from `vc-handled-backends` so that Magit handles Git. Because of that, the built-in `C-x v` commands (`C-x v v`, `C-x v =`, `C-x v l`) **do nothing in Git repos**. Use Magit.

## Org mode

### Global keys

| Keys | Action |
|------|--------|
| `C-c c` | Capture |
| `C-c a` | Agenda |
| `C-c l` | Store a link to the current place (insert it with `C-c C-l`) |

### Capture templates (`C-c c` then …)

| Key | Template | File |
|-----|----------|------|
| `t` | Todo, with a link to where you were | `inbox.org` → Tasks |
| `n` | Note | `notes.org` → Notes |
| `r` | Reading, asks for a URL | `reading.org` → To Read |
| `p` | Paper, asks for title, author and URL | `papers.org` → Papers |
| `i` | Idea | `ideas.org` → Ideas |
| `j` | Journal entry, filed by date | `journal.org` |
| `w` | Work todo | `work.org` → Tasks |

`C-c C-c` saves the capture and `C-c C-k` cancels it. `C-c C-w` refiles it while you're still capturing.

### Agenda views (`C-c a` then …)

| Key | View |
|-----|------|
| `d` | **Dashboard**: the next 7 days, then In Progress, Waiting, and the Backlog |
| `r` | Reading list (everything tagged `:reading:`) |
| `a` / `t` / `m` | Built-in views: week agenda / all TODOs / match tags |

### TODO states and tags

`C-c C-t` then a single key sets the TODO state:

```
t TODO   i IN-PROGRESS   w WAITING   |   d DONE   c CANCELLED
```

When you mark an item done, Org adds a `CLOSED:` timestamp. Notes from state changes go into a `:LOGBOOK:` drawer.

`C-c C-q` then a single key adds a tag:

```
w @work   p @personal   c crypto   d distributed   t tla   e emacs   r reading   i idea
```

### Org keys worth knowing

| Keys | Action |
|------|--------|
| `TAB` / `S-TAB` | Fold or unfold the heading / the whole buffer |
| `M-RET` | New heading or list item at the same level |
| `M-<left>` / `M-<right>` | Promote / demote the heading |
| `M-<up>` / `M-<down>` | Move the subtree up / down |
| `S-<left>` / `S-<right>` | On a heading: cycle the TODO state. Anywhere else: windmove |
| `C-c C-s` / `C-c C-d` | Schedule / set a deadline |
| `C-c C-w` | Refile to any heading in the agenda files (up to 3 levels deep) |
| `C-c '` | Edit the source block in its own buffer |
| `C-c C-x C-i` / `C-c C-x C-o` | Clock in / clock out |
| `C-c C-e` | Export |

## Code and LSP

eglot (built in since 29) starts on its own in Python, Rust, Go and TypeScript buffers. The language server shuts down when you close the project's last buffer. Go and Rust buffers are formatted through the language server when you save. If formatting fails, you get a message and the file still saves.

| Keys | Action |
|------|--------|
| `M-.` | Go to the definition |
| `M-,` | Go back |
| `M-?` | Find references |
| `C-M-i` | Complete at point (corfu shows the candidates) |
| `C-h .` | Show the documentation for the thing at point (eldoc) |
| `M-x eglot-rename` | Rename the symbol across the project |
| `M-x eglot-code-actions` | Quick fixes and refactorings |
| `M-x eglot-format-buffer` | Format the buffer |

Tree-sitter modes replace the classic modes when a grammar is installed (Python, JS/TS, JSON, CSS, YAML, Bash, C/C++, Rust, Go, TOML). treesit-auto asks before downloading a missing grammar. The `go-mode` keys (`C-c C-r`, `C-c C-g`, `C-c C-f`) only exist when there's no Go grammar and the classic `go-mode` is used.

## Other apps inside Emacs

| Keys | Action |
|------|--------|
| `C-c p` | **proced**: your processes as a tree. `k` sends a signal, `s c` / `s m` / `s p` sort by CPU / memory / PID |
| `C-c r` | **elfeed**: starts with unread items. `G` fetches feeds, `s` filters, `RET` opens an item, `r`/`u` mark read/unread, `b` opens the link in the browser |
| `b` (elfeed article) | Open the link in **eww**, not the external browser |
| `n` / `p` (elfeed article) | Next / previous article |
| `C-c k` | **agent-shell** (Kiro over ACP), if `acp.el` and `agent-shell` are cloned under `~/.local/share/emacs/site-lisp/` |

## Terminal Emacs and tmux

- **Mouse:** `xterm-mouse-mode` is on, so clicking, dragging and the wheel work in `emacs -nw` and `emacsclient -t`. In a terminal frame, the wheel (`<mouse-4>`/`<mouse-5>`) scrolls one line at a time.
- **`S-<arrow>` inside tmux:** works because tmux has `xterm-keys on`.
- **Typing a backtick inside tmux:** the tmux prefix is `` ` ``, so press `` ` ` `` to send one backtick to Emacs.
- **`M-<digit>`:** tmux doesn't bind it, so `digit-argument` reaches Emacs.

Eshell aliases for running Emacs as a daemon (`eshell/alias`):

| Alias | Runs |
|-------|------|
| `es` | `emacs --daemon` |
| `ec` | `emacsclient -c` (new GUI frame) |
| `e` | `emacsclient -n` (open the file, don't wait) |
| `et` | `emacsclient -t` (in the terminal) |
| `ek` | `emacsclient -e "(kill-emacs)"` |

## Features that depend on the Emacs version

The config says it needs Emacs 27.1+, but much of it uses features from newer releases. Some parts check whether a feature exists first; others are simply built into newer Emacs.

| Feature | Keys | Needs |
|---------|------|-------|
| `tab-bar-mode` workspaces | `C-x t …`, `C-<tab>` | 27 |
| `window-swap-states`, `windmove-swap-states-*` | `M-x` | 26 / 27 |
| `repeat-mode` | `C-x o o o`, `C-x ^ ^`, … | 28 |
| `undo-redo` | `C-?`, `<again>`, `s-Z` | 28 (skipped on older Emacs) |
| `C-x 4 4`, `C-x 4 1`, `C-x t t`, `C-x 5 5` | Show the next command's result in another window / this window / a new tab / a new frame | 28 |
| `use-package`, `eglot`, tree-sitter modes | — | 29 built in |
| `pixel-scroll-precision-mode` | Smooth trackpad scrolling | 29 (skipped on older Emacs) |
| `C-x w` window commands | `C-x w 2`, `C-x w 3`, `C-x w -`, `C-x w ^ f` | 29 |
| `which-key`, `editorconfig` built in | — | 30 (from MELPA on older Emacs) |
| `C-x w d` toggle dedicated | — | 30 |

### New in Emacs 31

This Mac has Emacs 30.2. Emacs 31.1 is the latest release. If you upgrade, these new keys fit right into this setup:

| Keys | Action |
|------|--------|
| `C-x O` | `other-window-backward`. Then `o`/`O` repeat |
| `C-x w r <right>` / `<left>` | Rotate the whole window layout clockwise / anticlockwise |
| `C-x w f <down>` / `<up>` / `<left>` / `<right>` | Flip the layout top-to-bottom / left-to-right |
| `C-x w t` | Transpose the layout (horizontal splits become vertical and vice versa) |
| `C-x w o <right>` / `<left>` | Rotate the buffers through the windows |
| `M-x split-tab` / `merge-tabs` | Move windows into a new tab / merge two tabs into one |
| `M-x split-frame` / `merge-frames` | The same for frames |
| `M-s t` (in `query-replace`) | Swap the FROM and TO strings |
| `M-~` (in `C-x s`) | Mark this buffer as unmodified without saving it |
| `C-x p C-x s` | Save only the current project's buffers |
| `M-x unfill-paragraph` | Join a filled paragraph back into one line |

Behavior changes in 31 that affect this config:

- `xterm-mouse-mode` is on by default in terminals that support it. This config already turns it on.
- Running the same windmove command twice in a row now also moves to windows that are normally skipped (`windmove-allow-repeated-command-override`).
- `tab-bar-define-keys` chooses which keys the tab bar binds. Set it to `numeric` or `nil` if `C-<tab>` gets in the way.
- The built-in `delete-trailing-whitespace-mode` could replace the global `before-save-hook` in `base-ui.el`.

## Defaults this config changes

| Key / behavior | Emacs default | Here |
|----------------|---------------|------|
| `S-<arrow>` | Select text with Shift (`shift-select-mode`) | windmove. Select with `C-SPC` and move the cursor |
| `C-x C-b` | `list-buffers` | ibuffer |
| `C-x v …` in Git repos | VC commands | Nothing (Git is removed from VC); use Magit |
| `b` in an elfeed article | Open in the external browser | Open in eww |
| yes/no prompts | Type `yes` / `no` | `y` / `n` |
| Right Option on macOS | Same as left Option (Meta) | A plain Option key, so AltGr can type accented characters |
| `M-SPC` | `cycle-spacing` (29+), `just-one-space` before that | `cycle-spacing` on every version |

## Quick reference card

```
WINDOWS   S-arrows move (wraps)   C-x o (o/O repeat)   C-x 2 / 3 split   C-x 0 / 1
          C-x ^ { } resize (repeat)   C-x + balance   C-c ←/→ winner undo/redo
SURGERY   C-x w ^ f to a frame   C-x w ^ t to a tab   C-x w 2/3 split the frame
          M-x window-swap-states   M-x windmove-swap-states-<dir>
TABS      C-c t 1-5 go   C-TAB / C-S-TAB   C-x t 2 new   C-x t 0 close   C-x t RET
EDIT      M-SPC cycle-spacing   C-/ undo   C-? redo   C-<home>/<end> buffer start/end
CURSORS   C-c m n/p next/prev   C-c m a all   C-c m l lines
SEARCH    C-c f f/g/d/s/p fzf   C-c s rg menu   M-s . symbol   M-s o occur
GIT       C-x g status   C-x M-g dispatch   C-c M-g file commands
ORG       C-c c capture (t n r p i j w)   C-c a agenda (d r)   C-c l store link
          C-c C-t state (t i w d c)   C-c C-q tag   C-c C-w refile
CODE      M-. definition   M-, back   M-? references   C-h . docs
APPS      C-c p proced   C-c r elfeed   C-c k agent-shell
COMPLETE  vertico C-n/C-p RET   M-RET exact input   orderless: ! ^ = , ~ & %
          corfu TAB RET   M-SPC separator   M-h docs
```

See also: [Emacs](Emacs) for installation and the XDG layout, and [Tmux Key Bindings](Tmux-Keybindings) for the tmux side of the setup.
