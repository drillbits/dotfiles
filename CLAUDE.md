# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal dotfiles repository for Arch Linux (primary) and macOS. Dotfiles are managed by symlinking them from this repo to `$HOME`.

## Commands

```sh
# Symlink all dotfiles to $HOME
make link

# Full setup: link + init
make install

# Register GNOME custom keyboard shortcuts (Linux/GNOME only; idempotent)
make gnome-keys

# Move the GNOME dock to the bottom edge and center its icons (Linux/GNOME only; idempotent)
make gnome-dock

# Enable the GNOME Shell extensions tracked in this repo and disable unwanted system ones (Linux/GNOME only; idempotent; new ones load at next login)
make gnome-extensions

# Install herdr's Claude Code integration hook (idempotent; re-run after `herdr update`)
make herdr-integrations

# Copy the keyd config to /etc/keyd and enable or reload keyd (Linux only; idempotent; uses sudo)
make keyd

# Set up a config dir for another claude.ai account and add a `claude-<name>` shell alias (idempotent)
make claude-account NAME=<name>
```

`make link` symlinks every file matching `.??*` to `$HOME`, excluding `.DS_Store`, `.git`, `.gitignore`, `.gitmodules`, `.config`, `.claude`, `.local`, `.ssh`. It also explicitly symlinks `.config/git/ignore`, `.config/herdr/config.toml`, `.config/mise/config.toml`, `.config/starship.toml`, `.config/tmux/tmux.conf`, `.ssh/config`, all files under `.config/zsh/`, all files under `.local/bin/` (file by file, since `~/.local/bin` also holds untracked binaries like mise), and creates `~/.config/zsh/`, `~/.local/bin/` and `~/.terraform.d/plugin-cache`. On Linux it also links `.config/fontconfig/fonts.conf` (see fontconfig), `.local/share/applications/herdr.desktop` so herdr appears in the desktop app launcher, its icon `.local/share/icons/hicolor/scalable/apps/herdr.svg`, and every file under `.local/share/gnome-shell/extensions/` into real per-extension directories. They are linked file by file because GNOME's uninstall follows a symlinked extension directory and deletes the repo files behind it. With file links, removing an extension from the Extensions app fails instead (it skips symlinks and cannot delete the non-empty directory); delete `~/.local/share/gnome-shell/extensions/<uuid>` by hand.

Claude Code's user-level config is tracked under `.claude/`. `CLAUDE.md`, `agents/` and `rules/` are linked into `~/.claude/`. `settings.json` is not: Claude Code writes to it by itself (the model picked with `/model`, permanently allowed permissions, auto mode's notes about the project it was set up in, including org names and internal hosts), and those writes must not reach this public repo. So `~/.claude/settings.json` is a real local file, and `make link` (`scripts/claude-settings`) merges the tracked `.claude/settings.shared.json` into it. Objects merge key by key, any other shared value overrides the local one, arrays such as permission rules are unioned, and keys that only exist locally are kept. To share a setting, put it in `settings.shared.json` and run `make link`; a rule allowed interactively stays local until copied there. Removing an entry from the shared file does not remove it from local files that already have it, and changing an array entry (e.g. a hook's timeout) leaves the old entry next to the new one, so fix those by hand. `.gitignore` keeps the old `.claude/settings.json` path out of git in case a leftover symlink makes Claude Code recreate it there.

Claude Code keeps one claude.ai login per config directory and selects the directory with `CLAUDE_CONFIG_DIR`, so a second account (e.g. another employer's Team plan) needs a second directory. `make claude-account NAME=<name>` (`scripts/claude-account`) creates `~/.claude-accounts/<name>`, links the same three items and merges the shared settings into its own `settings.json`, and appends `alias claude-<name>='CLAUDE_CONFIG_DIR=$HOME/.claude-accounts/<name> claude'` to the untracked `~/.config/zsh/.zshrc.local`. `make link` re-links and re-merges every directory under `~/.claude-accounts/` as well, so shared config cannot drift between accounts. The name usually identifies an employer, which is why it appears only in the local directory name and alias file, never in the repo. Credentials, `~/.claude.json` (MCP servers, project trust), session history, auto memory, plugins and the local part of `settings.json` remain per account. The alias exists only in interactive zsh, so anything that launches `claude` directly (herdr workspaces, the VS Code extension) needs `CLAUDE_CONFIG_DIR` set by other means. Run `/login` on the first start in a new account.

`.ssh/config` in the repo holds shared defaults only (keepalive, `AddKeysToAgent`). Host entries (names, IPs, users) must never be committed — the repo is public; they belong in the untracked `~/.ssh/config.local`, loaded via `Include`.

## Architecture

### Shell

Primary shell is **zsh**. Load order: `.zshenv` (all invocations) → `.zshrc` (interactive only).

- `.zshenv` — sets `ZDOTDIR=$HOME/.config/zsh` (must be first, before XDG vars), XDG base dirs, `$PATH` via `typeset -U path`, SSH agent export, cross-platform `pbcopy`/`pbpaste`
- `.config/zsh/.zshrc` — completion (compinit with XDG cache), history with `SHARE_HISTORY`, fzf keybindings, `ghq_fzf` (`Ctrl+]`), aliases (eza/bat), starship prompt init; sources the untracked `~/.config/zsh/.zshrc.local` last for machine-local additions
- `.config/zsh/` — all zsh dotfiles (`.zprofile`, `.zlogin`, etc.) live here; `make link` symlinks them via wildcard
- `.config/starship.toml` — minimal prompt, git status, gcloud module, language modules disabled

Because `ZDOTDIR` is set, zsh reads `.zshrc` and other startup files from `~/.config/zsh/` rather than `$HOME`. `.zshenv` is canonically at `$HOME/.zshenv`, but zsh only reads it from `$HOME` when `ZDOTDIR` is *not yet* in the environment (the very first shell in a process tree). Any nested zsh invocation that inherits an already-exported `ZDOTDIR` (subshells, `zsh -c`, VS Code's integrated terminal/extensions, etc.) looks for `.zshenv` inside `$ZDOTDIR` instead — so `.zshenv` is also symlinked to `$HOME/.config/zsh/.zshenv` (`make link`) to make sure it's found either way.

Bash files use the same stub pattern — `$HOME/.bash_profile` and `$HOME/.bashrc` are thin stubs that source from `~/.config/bash/`:

- `.config/bash/profile` — actual login shell config (was `.bash_profile`)
- `.config/bash/rc` — actual interactive shell config (was `.bashrc`)
- `.config/bash/profile.darwin` — macOS-only overrides
- `.config/bash/git-prompt.sh` / `.config/bash/git-completion.bash` — sourced from `profile`

### Vim

Config is a single plugin-less file at `.config/vim/vimrc` (XDG layout; no `~/.vimrc`). Loaded via `VIMINIT` exported from `.zshrc`, so any vim launched from zsh reads it regardless of version; vim 9.1.0327+ also finds it natively via XDG, covering launch paths that don't inherit `VIMINIT` (GUI launchers, sudo). Backup/swap/undo go to `~/.cache/vim/`, viminfo to `~/.local/state/vim/`, netrw history to `~/.local/share/vim/`. Machine-local overrides go in `~/.config/vim/vimrc.local` (not tracked).

### tmux

Config lives at `.config/tmux/tmux.conf` (XDG layout; there is no `~/.tmux.conf` — old tmux loads only the first config it finds, so keep a single file). Prefix is `Ctrl+t`. Uses [tpm](https://github.com/tmux-plugins/tpm) (cloned to `~/.config/tmux/plugins/tpm`) with `tmux-resurrect` and `tmux-continuum` (auto-restore on).

Clipboard: `mouse on` + `set-clipboard on` — tmux sends every copy (mouse drag, `y`/`Enter` in copy-mode-vi) to the outer terminal via OSC 52, which works locally and over SSH (wezterm supports it). No `xclip`/`wl-copy` piping. The Linux console (VT) supports neither OSC 52 nor a clipboard; only tmux-internal paste works there.

### herdr

Terminal workspace manager for coding agents, installed via mise. Config at `.config/herdr/config.toml` holds only deviations from herdr defaults: prefix aligned with tmux (`Ctrl+t`), `prefix+Space` for next tab, pane keys matching tmux (`prefix+|` split side by side, `prefix+o` next pane; the notification-target action moves to `prefix+shift+o` to free `o`), toast notifications delivered through the outer terminal (works over SSH, same idea as the OSC 52 clipboard), and the `dracula` theme to match wezterm. Two `[theme.custom]` tokens are lifted to dracula's overlay1 (`#828cb4`) because dracula draws them at background level and they vanish on wezterm's translucent background: `overlay0` (unfocused split-pane frames; the focused frame uses `accent`) and `surface_dim` (the sidebar/pane divider and the rule between the spaces and agents sections). Runs alongside tmux, not nested inside it — nesting requires double-pressing the prefix and breaks terminal-delivered notifications. A running server picks up config edits with `herdr server reload-config` (or `prefix+shift+r`); try candidate settings first with `HERDR_CONFIG_PATH=<file>` in a throwaway `herdr --session <name>` so the default session stays untouched.

`.local/share/applications/herdr.desktop` puts herdr in the GNOME app launcher (Linux only, linked by `make link`). It runs `mise x -- herdr` inside a dedicated wezterm window (`--class herdr`, so the dock shows it as its own app) because the desktop session's PATH has `~/.local/bin` but not mise's shims, and because terminal-delivered toasts need wezterm rather than GNOME's default terminal. Its `Icon=herdr` is herdr's upstream logo (`assets/logo.svg`, Apache-2.0, unmodified apart from a source comment), installed into the user's hicolor icon theme rather than referenced by path, because the entry is a symlink shared across machines and `Icon=` does not expand `~`.

`herd DIR` (see Scripts) is the `code DIR` equivalent: it opens a directory as a workspace in the running herdr, launching that window first if needed.

`make herdr-integrations` (`scripts/herdr-integrations`) runs `herdr integration install claude`, which writes the herdr-managed hook script `~/.claude/hooks/herdr-agent-state.sh` (untracked: herdr overwrites it on reinstall or update) and adds a `SessionStart` entry to `~/.claude/settings.json` calling it by absolute path. `.claude/settings.shared.json` already carries an equivalent entry that goes through `$HOME` (hook commands run through a shell, so it expands) and reaches every account via `make link`, so the script then removes herdr's entry from the local file to keep the hook from running twice. herdr only recognizes its own form and re-adds it on every install, so the cleanup is part of the target; never run `herdr integration install claude` by hand. The hook is a no-op outside herdr panes; inside one it reports the Claude Code session id so herdr can resume the session after a server restart. Re-run the target after `herdr update` to pick up a newer integration version.

### Scripts

Small helper scripts live in `.local/bin/` and are linked into `~/.local/bin` (already on `$PATH` via `.zshenv`).

- `audio-output-toggle` — cycles the default audio sink to the next one, skipping sinks whose active port is unplugged (HDMI/DisplayPort outputs exist as sinks even with no monitor attached; switching to one goes silent, and WirePlumber keeps the old default, so the cycle would get stuck there) (PipeWire via pipewire-pulse, or PulseAudio; uses `pactl` so it works on both Arch and Ubuntu). `pactl` is not installed by default on Ubuntu, even with pipewire-pulse running: install `pulseaudio-utils` (on Arch it ships with `libpulse`). Without it the shortcut fails silently, leaving only `pactl: not found` in the user journal. Device names are never hard-coded. Intended to be bound to a GNOME custom shortcut or a Stream Deck button (OpenDeck "Run Command"); those don't run through zsh, so reference it by absolute path. `make gnome-keys` registers it on `Super+F9`.
- `herd [DIR]` — opens a directory in herdr the way `code DIR` does in VS Code (DIR defaults to `.`). Focuses the workspace that already has a pane launched in DIR, otherwise creates one over the socket API (herdr labels it by basename), then raises the herdr window via GNOME Shell's `FocusApp`. If no server is running it launches herdr in a wezterm window with the same command line as `herdr.desktop` plus `--cwd DIR` (keep the two in sync), waits for the socket and for the client's first workspace, and then does the same focus-or-create step — needed because a restored session brings back its old workspaces rather than opening DIR. Run it from a shell: it needs `herdr` and `jq` on `$PATH`.

`scripts/gnome-keys` holds the GNOME custom shortcuts as `set_key NAME COMMAND BINDING` lines and applies them with gsettings. It is idempotent: an entry with the same name is updated in place, a new one takes the lowest free `customN` slot, and shortcuts with other names (registered by hand or by other apps) are left alone. gsettings state is per machine, so run it on each GNOME box after `make link`.

### GNOME Shell extensions

Extensions live in `.local/share/gnome-shell/extensions/<uuid>/`. `make link` links their files and `make gnome-extensions` (`scripts/gnome-extensions`) appends each UUID to `org.gnome.shell enabled-extensions` if missing and removes it from `disabled-extensions`. That list takes precedence, and the Extensions app's switch moves a UUID into it. The script writes the settings directly because `gnome-extensions enable` fails for an extension the running shell has not loaded, and a Wayland session only discovers new extensions at login. So log out and back in after the first run.

The same script turns off the system extensions listed in its `DISABLE` variable by adding them to `disabled-extensions` (and removing them from `enabled-extensions`). That is the only way to turn one off: Ubuntu's session mode (`/usr/share/gnome-shell/modes/ubuntu.json`) enables its bundled extensions without listing them in `enabled-extensions`. A running shell drops them immediately. Currently disabled:

- `ding@rastersoft.com` (Ubuntu's desktop icons) — it crashed gnome-shell, and with it the whole Wayland session, when an external monitor went away (an HDMI switch moved to another machine). On a monitor change DING recreates its per-monitor windows. mutter 46 places a new window on the monitor under the pointer (`meta_backend_get_current_logical_monitor()` in `meta_window_place()`) and dereferences it without a check. While the pointer is still on the removed monitor, that monitor is NULL. To re-enable it after a mutter upgrade, drop it from `DISABLE` and remove it from `disabled-extensions` by hand (`gnome-extensions enable ding@rastersoft.com`).
- `tiling-assistant@ubuntu.com` (Ubuntu's Enhanced Tiling, the switch under Settings → Ubuntu Desktop) — windows tiled to the left or right half lost their layout every time the external monitor went away and came back (the same HDMI switch). The extension tiles with `move_resize_frame()` and keeps the tile state in JS properties (`isTiled`, `tiledRect`), so mutter sees a tiled window as a floating one. When its monitor disappears, mutter keeps the window's size and only clamps it to the remaining monitor (`meta_window_move_between_rects()`). Two 1247 px halves of the 2560 px display each became 2/3 of the laptop panel and overlapped. When the monitor returns, the laptop panel is no longer primary, so a window still on it moves to all workspaces (`workspaces-only-on-primary`) and emits `workspace-changed`. The extension answers that signal by untiling the window (`_onWindowWorkspaceChanged()` in `tilingWindowManager.js`), which leaves it on the laptop panel at its pre-tile size. Maximized windows were not affected, because the extension maximizes with mutter's own `maximize()`. With the extension off, mutter's native tiling takes over: on disable the extension gives back `edge-tiling` and the Super+Left/Right/Up/Down shortcuts. mutter re-tiles a natively tiled window to the same half of whichever monitor it lands on, and moves it back when its monitor returns. What is lost is quarter tiling and the extension's tiling popup and tile groups. Windows tiled before the switch stay floating at their half size until they are tiled again (Super+Left/Right). One mutter quirk shows up in exchange: while the external monitor is away, untiling or unmaximizing (Super+Down) a window that was tiled or maximized on it puts the window off-screen. `meta_window_unmaximize()` restores `saved_rect`, which still holds coordinates from the two-monitor layout, and it does not pass `META_MOVE_RESIZE_CONSTRAIN`. Tile or maximize the window again to get it back (it keeps the focus), or wait for the monitor to return.

Extensions tracked in this repo:

- `reset-ime-purpose@drillbits` — keeps Ctrl+Space (GNOME's `switch-input-source`, us ⇄ mozc-jp) working in WezTerm. gnome-shell routes all Wayland text-input clients through one IBus context and remembers the last content purpose it received. While that purpose is PASSWORD it removes the IBus input sources, which leaves `us` as the only source, so the switch shortcut does nothing. WezTerm's text-input-v3 never sends a purpose, so after any password field (most often the lock screen) it inherits PASSWORD until another app's text field sends a purpose of its own. The extension resets the remembered purpose on focus-out by hooking `InputMethod._fullReset()`, which only `vfunc_focus_out` calls. It runs in the `unlock-dialog` session mode too, so it is not disabled while the screen is locked. Because it relies on gnome-shell internals, check `js/misc/inputMethod.js` before adding a new GNOME version to `shell-version`. The real fix belongs upstream: WezTerm should send `set_content_type` after `enable` in `window/src/os/wayland/keyboard.rs`.

### GNOME dock

`make gnome-dock` (`scripts/gnome-dock`) sets `dock-position` to `BOTTOM` in `org.gnome.shell.extensions.dash-to-dock`, the schema Ubuntu Dock shares with the Dash to Dock it is forked from. The dock is auto-hidden, and it is revealed through a pressure barrier along the dock's edge of its monitor (`_updateBarrier()` in the extension's `docking.js`). The pointer is held at that edge until it has pushed hard enough (`pressure-threshold`). Then the dock slides in and the barrier is dropped. On the default left edge, with the laptop panel placed left of the external primary display, the barrier sat on the border between the two displays, so every move to the left display stopped at the border and brought the dock up. The bottom edge of the primary display has no monitor beyond it. The dock is only on the primary display (`multi-monitor` is off), so if a display is ever placed below that one, pick another free edge.

The script also turns on `always-center-icons`. In panel mode (`extend-height`, Ubuntu's default) the dock spans the whole edge and its icons start at the left end, far from the middle of a wide display. The setting centers them and keeps the full-width bar. The Show Apps button stays at the right end, because `show-apps-always-in-the-edge` is on by default.

The script changes a running shell at once, leaves the other dock settings alone, and skips when the schema is not installed. gsettings state is per machine, so run it on each GNOME box.

### keyd

`etc/keyd/default.conf` is the [keyd](https://github.com/rvaiya/keyd) config (Linux only). keyd remaps keys at the evdev level, below the compositor. The Caps Lock key is Control, and only Shift+tap toggles Caps Lock. With Shift held, holding the key is still Control, so Ctrl+Shift shortcuts work whichever key goes down first. `overload_tap_timeout = 200` keeps a longer Shift+hold from counting as a tap when it is released with no other key in between. That happens, for example, when the only other input was a touchpad tap-click, which keyd does not see.

`make keyd` (`scripts/keyd`) validates the file with `keyd check`. If the installed file differs, or is a symlink, it shows the diff and copies the file to `/etc/keyd/default.conf` with sudo. It then enables `keyd.service` if needed and starts it if it is stopped. If it was already running and the file changed, it runs `keyd reload` instead. It also warns about any other `/etc/keyd/*.conf`: keyd loads all of them and picks one per device, preferring an explicit device id over `*`, so a leftover file can win. The file is copied rather than linked because keyd runs as root and its `command()` action runs shell commands, so root must not read a file the user can edit. keyd is in the Arch repos. Ubuntu 24.04 has no package, so it is built from source at a release tag (see SETUP.md), and `make install` puts it under `/usr/local`.

A lone tap must not produce Caps Lock. The previous `overload(control, capslock)` turned every lone tap into Caps Lock. When that happened while Mozc had a pending preedit, English (US) input came out in the opposite case. mutter keeps a separate xkb state for Wayland clients (`xkb_info.state` in `meta-wayland-keyboard.c`). A key the input method consumes never reaches that state, because `meta_wayland_text_input_update()` stops it first in `events.c`. Mozc consumes the Caps_Lock press during a preedit, so the LED toggled while the state sent to clients did not (gnome-shell#7437, open). Toggling Caps Lock again outside a preedit flips both states and keeps them apart. The current config only removes the accidental trigger: an intentional Shift+Caps Lock during a preedit still causes the mismatch. To recover without logging out, toggle Caps Lock once more while a Mozc preedit is pending, then switch back to English (US). With this config that toggle is Shift+Caps Lock. The recovery was verified only with a plain Caps Lock tap under the old config. Under this config the Shift and Control events around the toggle also reach Mozc, and that case is untested.

### fontconfig

`.config/fontconfig/fonts.conf` (Linux only) keeps Japanese punctuation in the Japanese font under the `en_US` locale. Ubuntu's `56-language-selector-prefer.conf` puts every Noto Sans script font ahead of Noto Sans CJK in the `sans-serif` order, and some of them (Mongolian, PhagsPa, Tai Le, Yi) include `、` `。` `「」` `・` `①` drawn for their own scripts. Chromium sorts the fonts once per content language and takes the first one that has the missing character, so in Slack or Chrome a `、` that follows Latin text (`muse、muse`) came out small and raised, from Noto Sans Mongolian. Kana and kanji were never affected because only the CJK fonts have them, and punctuation that follows kana is taken from the same font as the kana. The file prefers `Noto Sans`, then `Noto Sans CJK JP`. User config loads from `50-user.conf`, before Ubuntu's list, so both land in front of it, and Noto Sans stays first so Latin text is unchanged. Symbols missing from Noto Sans (`→`, `○`, `★`, `✓`, box drawing) now fall back to the Japanese font too, instead of Noto Sans Math or DejaVu Sans. Running apps keep their old fallback order, so restart them after `make link`. To see which font a character falls back to, walk the output of `fc-match -s ':lang=en-US'` and take the first font that has it. Do not add `charset=` to the pattern: fontconfig then ranks the Japanese font first and the problem does not show.

### Git

- `ghq root` is `~/go/src`
- All commits are GPG-signed (`commit.gpgsign = true`)
- `https://github.com/` URLs are rewritten to `git@github.com:` via `url` config
- Useful aliases: `st`, `co`, `sw`, `ci`, `di`, `ds`, `pp`, `vacuum` (delete merged branches), `home` (fast-forward a branch from origin)

### Tool versions

- Go: `/usr/local/go/bin`, `GOPATH` bins added to PATH
- Python: `PYTHONUSERBASE=~/.local`, bytecode disabled

### mise

`.config/mise/config.toml` is the global mise config (linked to `~/.config/mise/config.toml`); most tools track `latest`. mise's `minimum_release_age` setting is left at its default of `24h`, so `latest` resolves to the newest release that is at least 24 hours old. A newer one is skipped with a warning such as `newer claude release 2.1.341 (released ..., eligible <time>) ignored by minimum_release_age (24h)`, and `mise upgrade` reports `All tools are up to date`. The delay guards against a compromised release that is pulled soon after publication, so it stays on and no tool is listed in `minimum_release_age_excludes`.

Claude Code shows `Update available · run mise upgrade` based on its own release check, not on what mise allows. For up to a day after each release, the notice appears while `mise upgrade` installs nothing. Ignore the notice until the `eligible` time in the warning, then run `mise up`. To get one release early, run `mise upgrade --minimum-release-age 0s claude` (applies to that command only). `mise outdated --global --json claude` returns `{}` while the release is still held back.
