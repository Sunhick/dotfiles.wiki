# Tmux Power User Tips

Advanced key bindings, commands and workflows that go beyond the everyday keys in [Tmux Key Bindings](Tmux-Keybindings). Everything here works with the [tmux config](https://github.com/Sunhick/dotfiles/tree/master/tmux) as shipped (prefix `` ` ``, emacs copy-mode keys) unless a section is marked **not in this config**. Those are snippets you can add to `~/.config/tmux/tmux.conf` or type at the `` ` : `` prompt.

Version notes like "(3.2+)" give the oldest tmux that supports a feature. macOS has 3.8 from Homebrew. Amazon Linux 2 ships 1.8, so most of this page needs a newer tmux there.

## Hidden built-in keys

Default keys that are easy to miss. None of them need any config.

| Keys | Action |
|------|--------|
| `` ` M-n `` / `` ` M-p `` | Next / previous window **with activity or a bell** |
| `` ` L `` | Last client (session) — overridden here, use `` ` : `` `switch-client -l` |
| `` ` D `` | Choose a client to detach (kick a stale SSH session off a shared session) |
| `` ` i `` | Show pane info in the status line |
| `` ` t `` | Big clock in the pane (`q` to quit) |
| `` ` # `` | List paste buffers |
| `` ` ~ `` | Message log (see what a binding or `run-shell` printed) |
| `` ` C-z `` | Suspend the tmux client (`fg` to get back) |
| `` ` PgUp `` | Enter copy mode and scroll up one page |
| `` ` ` `` | Send a literal `` ` ``, **or the prefix to a nested tmux** (see [Nested tmux](#nested-tmux-over-ssh)) |

`` ` : `` `list-keys -N` lists every binding that has a note, in plain English (3.1+). `` ` / `` then a key tells you what that one key does.

## Copy mode like a pro

Copy mode here uses emacs keys. These are the ones beyond the basics.

### Moving

| Keys | Action |
|------|--------|
| `M-f` / `M-b` | Next / previous word |
| `M-{` / `M-}` | Previous / next paragraph (blank-line separated block) |
| `M-m` | Back to indentation |
| `M-r` / `M-R` | Middle / top line of the screen |
| `C-l` | Recentre (top / middle / bottom) |
| `M-Up` / `M-Down` | Half page up / down |
| `C-Up` / `C-Down` | Scroll one line without moving the cursor |
| `g` | Go to line N (counted from the bottom of history) |
| `L` | Toggle line numbers (3.7+) |
| `P` | Toggle the position indicator |
| `C-M-f` / `C-M-b` | Next / previous matching bracket |
| `C-M-Up` / `C-M-Down` | Previous / next shell prompt (needs OSC 133 from your shell, 3.4+) |

### Jumping within a line

Like Vim's `f`/`t`, but in emacs mode:

| Keys | Action |
|------|--------|
| `f` `x` / `F` `x` | Jump forward / backward **onto** the next `x` |
| `t` `x` / `T` `x` | Jump forward / backward **to just before** the next `x` |
| `;` / `,` | Repeat the last jump / repeat it in reverse |

### Searching

| Keys | Action |
|------|--------|
| `C-s` / `C-r` | Incremental search down / up (starts with the last search string) |
| `n` / `N` | Next / previous match |

For a regex search, run `` ` : `` `send-keys -X search-backward "ERROR|WARN"` while in copy mode. `search-backward` / `search-forward` treat the string as a regex; `search-backward-text` / `search-forward-text` match it literally.

### Selecting

| Keys | Action |
|------|--------|
| `C-Space` or `v` | Start a selection |
| `R` | **Rectangle (block) selection** toggle — great for copying one column of `ps`/`kubectl` output |
| `C-g` | Clear the selection, stay in copy mode |
| `X` / `M-x` | Set a mark / jump back to it (3.2+) |
| `C-k` | Copy from the cursor to the end of the line and leave |
| `M-w`, `C-w` or `y` | Copy the selection and leave |
| Double / triple click | Copy a word / line |
| `M-1` … `M-9` | Repeat count for the next key (e.g. `M-5` `M-f` = 5 words) |

### Copy straight into a command

`copy-pipe` sends the selection to a shell command as well as a tmux buffer. OSC 52 already puts copies on the macOS clipboard, but this is handy for anything else. **Not in this config:**

```tmux
# Copy and open the selection as a URL
bind -T copy-mode o send-keys -X copy-pipe-and-cancel "xargs open"
# Copy and search the selection with ripgrep in a popup
bind -T copy-mode G send-keys -X copy-pipe-and-cancel "xargs -I{} tmux display-popup -E -w 90% -h 80% 'rg --color=always -- \"{}\" | less -R'"
```

## Buffers

tmux keeps a stack of paste buffers, separate from the system clipboard.

| Command | What it does |
|---------|--------------|
| `` ` = `` | Choose a buffer. In the list: `Enter` paste, `d` delete, `D` delete tagged, `t` tag, `P` paste tagged, `e` edit in `$EDITOR`, `C-s` search, `f` filter |
| `` ` # `` | List buffers |
| `tmux save-buffer - \| less` | Send the latest buffer to stdout |
| `tmux save-buffer ~/out.txt` | Save the latest buffer to a file |
| `pbpaste \| tmux load-buffer -` | Load the clipboard into a tmux buffer |
| `tmux set-buffer "text"` | Put text into a buffer from a script |
| `` ` : `` `paste-buffer -p` | Paste with bracketed paste, so the shell or editor doesn't run each line |

## Scrollback, logging and capture

| Command | What it does |
|---------|--------------|
| `tmux capture-pane -pJS - > pane.txt` | Dump the **whole** scrollback of the current pane to a file (`-J` joins wrapped lines) |
| `tmux capture-pane -pS -100 -t :2.1` | Last 100 lines of pane 1 in window 2 |
| `tmux capture-pane -peS -` | Same, keeping colors (escape sequences) |
| `` ` : `` `pipe-pane -o 'cat >> ~/tmux-#S-#I-#P.log'` | **Toggle** logging everything the pane prints from now on |
| `` ` C-l `` | Clear the screen and history (this config) |

`#S`, `#I`, `#P` expand to the session name, window index and pane index, so each pane gets its own log file. Run the same `pipe-pane -o` command again to stop.

## Targets and formats

Most commands accept `-t` (target) and `-s` (source) in the form `session:window.pane`. Any part can be left out.

| Target | Means |
|--------|-------|
| `work:` | Current window of session `work` |
| `:3` | Window 3 of the current session |
| `:3.2` | Pane 2 of window 3 |
| `:.+` / `:.-` | Next / previous pane |
| `:+` / `:-` | Next / previous window |
| `:!` | Last window |
| `{last}`, `{marked}`, `{left}`, `{up}` … | Special pane tokens |
| `%12`, `@5`, `$3` | Pane, window and session by unique ID (stable across renumbering) |
| `=work` | Exact session name `work` (no prefix matching) |

**Formats** (`#{...}`) expose almost everything about tmux's state and work in `display -p`, `list-* -F`, the status line and `if-shell -F`:

```bash
tmux display -p '#{pane_current_command} in #{pane_current_path}'
tmux list-panes -a -F '#{session_name}:#{window_index}.#{pane_index} #{pane_pid} #{pane_current_command}'
tmux ls -F '#{session_name} #{?session_attached,(attached),} #{session_windows} windows'

# Conditionals, comparisons and regex
tmux display -p '#{?window_zoomed_flag,ZOOMED,normal}'
tmux display -p '#{m/r:^(vim|nvim|emacs)$,#{pane_current_command}}'
```

`` ` : `` `display -a` lists every format variable and its current value.

## Sessions from the command line

| Command | What it does |
|---------|--------------|
| `tmux new -A -s work` | Attach to `work`, or create it if it doesn't exist. **The one command to alias** |
| `tmux new -s work -c ~/code/proj -n editor` | New session starting in a directory, with a named first window |
| `tmux attach -d -t work` | Attach and detach everyone else (fixes a session squashed to a smaller terminal) |
| `tmux kill-session -a` | Kill every session except the current one |
| `tmux kill-server` | Kill everything |
| `tmux -L scratch` | Use a **separate server** (own socket, own sessions) — handy for testing config changes |
| `tmux -f /dev/null -L clean` | A throwaway server with no config at all |

### Grouped sessions: two views of the same windows

```bash
tmux new -t work -s work-2
```

`work-2` shares all of `work`'s windows but has its own current window, so two terminals (or two monitors) can look at different windows at once. `aggressive-resize` is on in this config, so each window sizes to the smallest client actually looking at it, not the smallest client in the group.

### Linking a window into several sessions

```tmux
:link-window -s logs:1 -t work:9
```

The same window (same panes, same processes) shows up in both sessions. `unlink-window` removes it from one.

## Scripting a workspace

A script that builds a layout and is safe to run again:

```bash
#!/usr/bin/env bash
S=proj
DIR=~/code/proj

if ! tmux has-session -t "=$S" 2>/dev/null; then
  tmux new-session -d -s "$S" -c "$DIR" -n edit
  tmux send-keys   -t "$S:edit" 'emacs -nw .' Enter

  tmux new-window  -t "$S:" -c "$DIR" -n run
  tmux split-window -t "$S:run" -h -l 40% -c "$DIR"
  tmux send-keys   -t "$S:run.1" 'make watch' Enter
  tmux send-keys   -t "$S:run.2" 'git status' Enter

  tmux select-window -t "$S:edit"
fi

# Attach from outside tmux, switch from inside
if [ -n "$TMUX" ]; then tmux switch-client -t "$S"; else tmux attach -t "$S"; fi
```

Window and pane indexes start at 1 in this config (`base-index 1`, `pane-base-index 1`), so `run.1` is the left pane.

Other scripting building blocks:

| Command | What it does |
|---------|--------------|
| `tmux send-keys -t :2.1 'make test' Enter` | Type into another pane without leaving this one |
| `tmux send-keys -t :2.1 C-c` | Interrupt whatever runs there |
| `tmux send-keys -l -t :2.1 'literal text'` | Send text as-is (no key names) |
| `tmux run-shell -b 'cmd'` | Run a shell command in the background from a binding |
| `make; tmux wait-for -S built` + `tmux wait-for built` | Make one pane/script block until another signals |
| `tmux if-shell -F '#{==:#{window_panes},1}' 'split-window' 'select-pane -t :.+'` | Branch on tmux state |

## Popups (3.2+)

`display-popup` opens a floating terminal over the window that closes when its command exits. **Not in this config** — add to `tmux.conf` if you like them:

```tmux
# Scratch shell in the current directory
bind P display-popup -E -w 80% -h 70% -d "#{pane_current_path}"

# lazygit for the current repo
bind G display-popup -E -w 90% -h 90% -d "#{pane_current_path}" lazygit

# fzf session switcher
bind F display-popup -E -w 50% -h 40% \
  "tmux ls -F '#{session_name}' | fzf --reverse | xargs -r tmux switch-client -t"
```

Check the keys are free first with `` ` / `` (here `P` would be fine; `` ` G `` and `` ` F `` are unused by default). `display-menu` (3.0+) builds a custom menu the same way the `` ` < `` and `` ` > `` menus do.

On 3.7+, [floating panes](Tmux-Keybindings#floating-panes-37) (`` ` * ``) are often a better fit than popups because they don't block the window.

## Monitoring

| Command | What it does |
|---------|--------------|
| `` ` : `` `setw monitor-activity on` | Flag the window in the status bar when it prints anything (shown in red here) |
| `` ` : `` `setw monitor-silence 30` | Flag it when it's been **quiet** for 30 s — a long build or test run finished |
| `` ` : `` `setw monitor-bell on` | Flag on a bell (`printf '\a'` at the end of a command) |
| `` ` M-n `` / `` ` M-p `` | Jump to the next / previous flagged window |
| `` ` : `` `set remain-on-exit on` | Keep a pane open after its command exits, so you can read the output. `respawn-pane -k` reruns it |

Trick: `make test; printf '\a'` in a background window plus `monitor-bell` gives you a notification without polling.

## Hooks

Hooks run a command when something happens (2.4+, most useful on 3.0+). **Not in this config:**

```tmux
# Rebalance panes whenever one is split or closed
set-hook -g after-split-window 'select-layout -E'
set-hook -g pane-exited        'select-layout -E'

# Show a message when a pane's command dies (with remain-on-exit on)
set-hook -g pane-died 'display "pane #{pane_id} exited: #{pane_dead_status}"'

# Log when a client attaches
set-hook -g client-attached 'run-shell "echo attached #{client_tty} >> ~/.local/state/tmux-attach.log"'
```

`tmux show-hooks -g` lists the hooks and what's set. `set-hook -gu NAME` removes one.

## Nested tmux over SSH

When you SSH into a host that also runs tmux, both use the same prefix.

- `` ` ` `` sends the prefix to the **inner** tmux, so `` ` ` c `` opens a window on the remote host and `` ` c `` opens one locally.
- To give all keys to the inner tmux, turn the outer one off for a while. **Not in this config:**

  ```tmux
  # F12: pass every key through to the nested tmux; F12 again to come back
  bind -T root F12 set prefix None \; set key-table off \; set status-style "fg=#bdae93,bg=#282828" \; refresh-client -S
  bind -T off  F12 set -u prefix \; set -u key-table \; set -u status-style \; refresh-client -S
  ```

### Fixing stale SSH agent and DISPLAY after reattach

A shell started in tmux keeps the `SSH_AUTH_SOCK` it saw first. After you reconnect, `git push` fails with "agent has no identities". tmux updates its own copy on attach (`update-environment`), so pull it into the shell:

```bash
eval "$(tmux show-environment -s SSH_AUTH_SOCK)"
```

Or point `SSH_AUTH_SOCK` at a fixed symlink in `~/.ssh/rc` and never worry about it again.

## Options on the fly

| Command | What it does |
|---------|--------------|
| `` ` C `` | Customize mode: browse and edit every option and key (3.2+) |
| `tmux show -g history-limit` | Show one global option |
| `tmux show -wv synchronize-panes` | Show a window option's value only |
| `` ` : `` `setw synchronize-panes` | Toggle a boolean (same as `` ` S `` here) |
| `` ` : `` `set -u status-style` | Unset an option back to its inherited/default value |
| `tmux source ~/.config/tmux/tmux.conf` | Reload from a shell (same as `` ` r ``) |
| `tmux -L test -f ~/new.conf` | Try a config change on a separate server before reloading your real one |

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| A key doesn't do what you expect | `` ` / `` then the key, or `tmux list-keys \| grep KEY` |
| A binding silently fails | `` ` ~ `` to read the message log |
| Session is squashed to another terminal's size | `tmux attach -d`, or `` ` D `` to detach the other client |
| Colors are wrong inside tmux | `tmux info \| grep -E 'Tc\|RGB'` and check `echo $TERM` is `tmux-256color` |
| Escape is slow in Emacs/Vim | `tmux show -s escape-time` (this config uses 10 ms) |
| Pane froze after you pressed `C-s` | That's terminal flow control, not tmux: press `C-q` |
| A pane is wedged | `` ` : `` `respawn-pane -k` restarts it in place |

## Quick reference card

```
HIDDEN     ` M-n/M-p activity win   ` D detach client   ` i info   ` ~ log   ` C-z suspend
COPY MOVE  M-f/M-b word   M-{ M-} para   g goto line   L line nos   C-M-Up/Down prompt
COPY JUMP  f/F/t/T x  ;  ,          SEARCH C-s C-r n N
COPY SEL   C-Space / v   R rectangle   X mark   M-x jump mark   C-k copy to EOL
BUFFERS    ` = choose (d/t/P)   ` #  list    save-buffer -   load-buffer -
CAPTURE    capture-pane -pJS -  > file      pipe-pane -o 'cat >> log'  (toggle)
SESSIONS   new -A -s NAME   attach -d   new -t NAME (grouped)   kill-session -a   -L sock
SCRIPT     send-keys -t S:W.P 'cmd' Enter   wait-for [-S] CH   display -p '#{fmt}'
MONITOR    monitor-activity   monitor-silence N   monitor-bell   remain-on-exit
NESTED     ` `  = prefix for inner tmux
```

See also: [Tmux Key Bindings](Tmux-Keybindings) for the everyday keys, [Tmux](Tmux) for installation and the theme.
