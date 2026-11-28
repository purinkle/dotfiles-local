# Inventory of Omarchy for macOS

Research for #206, part of map #205.

**Question:** what do Omarchy and Omakub's terminal layer install and
configure? For each tool or setting: its purpose, the closest macOS
equivalent, whether `thoughtbot/laptop` or `thoughtbot/dotfiles` already
covers it, and where it should live.

## Short answer

Most of Omarchy is either Linux plumbing with no macOS counterpart, or
taste. Very little of it is a gap thoughtbot would fill by default. The
work splits three ways:

- **About 15 small CLI tools** (eza, bat, fd, ripgrep, zoxide, starship,
  lazygit, lazydocker, btop, dust, tldr, gum, try, jq, fastfetch). All
  are in Homebrew core. thoughtbot already ships `fzf`, `gh`, `tmux` and
  `imagemagick`. Everything else, and every alias that makes the tools
  replace `ls`, `cat`, `cd` and `find`, belongs in this repo.
- **Four big swaps.** Version manager asdf to **mise**. Terminal to
  **Ghostty**: Omarchy defaults to Alacritty, but the Alacritty cask is
  now disabled on macOS. Multiplexer stays **tmux**, but with Omarchy's
  keys instead of thoughtbot's. Editor Vim to **Neovim + LazyVim**. Only
  mise, and `ripgrep` in place of `the_silver_searcher`, could plausibly
  go upstream. The rest are personal and stay here.
- **The desktop layer.** Hyprland to **AeroSpace**. Walker to
  **Raycast** (or keep Alfred). Waybar, mako, hyprlock and the other
  Wayland daemons map to built-in macOS features, or to nothing. The
  theme switcher has no single macOS equivalent. All of it lives here.

## Sources and how they were checked

Read-only checkouts on this machine, at these commits:

| Checkout | Commit | Date |
| --- | --- | --- |
| `~/Developer/basecamp/omarchy` | `f4378f0d` | 2026-08-14 |
| `~/Developer/basecamp/omakub` | `c873902` | 2026-03-07 |
| `~/Developer/thoughtbot/laptop` | `6723ed1` | 2026-08-13 |
| `~/Developer/thoughtbot/dotfiles` | `939a270` | 2026-08-24 |

I did not fetch the checkouts, so Omarchy upstream may have moved on
since 2026-08-14. Homebrew availability was checked on 2026-11-28 with
`brew info --formula` and `brew info --cask` on this machine. AeroSpace
facts come from its guide (<https://nikitabobko.github.io/AeroSpace/guide>)
and README (<https://github.com/nikitabobko/AeroSpace>).

Omarchy's package list is `install/omarchy-base.packages`, installed by
`install/packaging/base.sh`. Configs are copied from `config/` into
`~/.config` by `install/config/config.sh`. The shell is
`default/bash/{envs,shell,aliases,init,inputrc,fns/*}`. Omakub's terminal
layer is `install/terminal/*.sh` and `defaults/bash/*`.

Key for the "Home" column:

- **laptop**: a PR to `thoughtbot/laptop`
- **dotfiles**: a PR to `thoughtbot/dotfiles`
- **here**: this repo, for good (`laptop.local`, `zshrc.local`,
  `aliases.local`, `gitconfig.local` and so on)
- **out**: no slice. Linux-only, or already handled by macOS.

The test for upstream is the one from #205: "would thoughtbot merge this
as a default?"

## 1. CLI tools

All formulae below are in Homebrew core (checked with `brew info`).

| Tool | Omarchy / Omakub purpose | macOS equivalent | thoughtbot covers? | Home |
| --- | --- | --- | --- | --- |
| `eza` | Replaces `ls`. Aliases `ls`, `lsa`, `lt`, `lta` (`default/bash/aliases`) | `brew "eza"` | No. Dotfiles only alias `ll="ls -al"` | here (`aliases.local`) |
| `bat` | Replaces `cat`. Also the `fzf` preview and `MANPAGER` (`default/bash/envs`) | `brew "bat"` | No | here |
| `fd` | Replaces `find` | `brew "fd"` | No | here |
| `ripgrep` | Replaces `grep` | `brew "ripgrep"` | No. Laptop installs `the_silver_searcher`, and dotfiles ship `agignore` | **upstream candidate** (laptop + dotfiles): replace ag with rg |
| `fzf` | Fuzzy finder, key bindings, `ff` / `eff` aliases | `brew "fzf"` | **Yes**. Laptop installs it, and `zsh/configs/fzf.zsh` loads `fzf --zsh` | aliases only: here |
| `zoxide` | Replaces `cd` (`alias cd=zd` in Omarchy, `alias cd=z` in Omakub) | `brew "zoxide"` plus `eval "$(zoxide init zsh)"` | No. Dotfiles set `autocd autopushd` instead | here |
| `starship` | The prompt (`config/starship.toml`: dir, branch, status) | `brew "starship"` plus `eval "$(starship init zsh)"` | Partly. Dotfiles ship their own `PS1` in `prompt.zsh`, and it can be overridden | here |
| `lazygit` | Git TUI (Omakub aliases it as `lzg`) | `brew "lazygit"` | No | here |
| `lazydocker` | Docker TUI, bound to Super+Shift+D | `brew "lazydocker"` | No | here |
| `btop` | Activity monitor, themed | `brew "btop"`. Activity Monitor is the built-in | No | here |
| `dust` | Disk usage (the "Disk Usage" TUI launcher) | `brew "dust"` | No | here |
| `tldr` | Short man pages | `brew "tlrc"`, the official client | No | here |
| `gum` | Drives Omarchy's own scripts and menus | `brew "gum"` | No | out, unless a slice's script needs it |
| `jq` | JSON | `brew "jq"` | No. Not in laptop's Brewfile | here |
| `fastfetch` | System summary on screen | `brew "fastfetch"` | No | out (cosmetic) |
| `try` (tobi-try) | Throwaway experiment dirs in `~/Work/tries` (`default/bash/init`) | `brew "try"` | No | here |
| `gh` | GitHub CLI | `brew "gh"` | **Yes**, laptop installs it | covered |
| `imagemagick`, `libyaml` | Rails prerequisites | same | **Yes**, laptop installs both | covered |
| `tesseract` | OCR from a screenshot (Super+Ctrl+Print) | macOS Live Text does this natively | No | out |
| `plocate` | `locate` | Spotlight / `mdfind` | No | out |
| `socat`, `whois`, `xmlstarlet`, `inxi`, `less`, `man-db`, `unzip` | System utilities | Mostly built in on macOS | No | out |
| Omakub `libraries.sh` | Build deps, plus `redis-tools`, `sqlite3`, `libpq-dev`, `mysqlclient` | Homebrew | **Mostly**. Laptop installs `postgresql@18` and `redis` | covered |
| AI CLIs | `claude-code` (package), plus `codex`, `gemini`, `copilot`, `opencode`, `pi` via `install/packaging/npx.sh`. Aliases `c`, `cx`, `cy` | `cask "claude-code"` (already in `laptop.local`), `cask "codex"`, `brew "opencode"` | No | here. Pick one and drop the rest, per #205's "one replaces another" rule |

### Shell settings (bash in Omarchy, zsh here)

Bash itself is out of scope (#205). These are the settings worth moving
across to zsh.

| Setting | Source | zsh equivalent | thoughtbot covers? | Home |
| --- | --- | --- | --- | --- |
| History 32768, append, ignore dups and space | `default/bash/shell` | `HISTSIZE=32768`, `hist_ignore_all_dups hist_ignore_space inc_append_history share_history` | **Yes**, identically sized in `zsh/configs/history.zsh` | covered |
| Up and down arrows search history by prefix | `default/bash/inputrc` | `bindkey '^[[A' history-beginning-search-backward` | Partly. Dotfiles bind `^P` to `history-search-backward` | here |
| Case-insensitive, menu-style completion | `default/bash/inputrc` | `zstyle ':completion:*' matcher-list 'm:{a-z}={A-Za-z}'`, `menu select` | No | here |
| `..`, `...`, `....` | `default/bash/aliases` | same | **Yes** (`...` onwards, plus `-`) | covered |
| `g` = git | aliases | `zsh/functions/g` | **Yes** | covered |
| `gcm`, `gcam`, `gcad` | aliases | `aliases.local` | No | here |
| `n` opens `nvim .` | aliases | `aliases.local` | No (`e` opens `$EDITOR`) | here, with the editor slice |
| `t` attaches tmux or makes session "Work" | aliases | `aliases.local` | Similar: `bin/tat` attaches or creates a session named after the folder | covered by `tat`, or here |
| `d` = docker, `r` = rails | aliases | `aliases.local` | No | here |
| `tdl`, `tdlm`, `tsl` | `default/bash/fns/tmux`: editor, AI and shell panes in one window | Plain tmux, works on macOS as is | No | here, with the multiplexer slice |
| `compress`, `fip`/`dip`/`lip` (SSH port forwards), `ga`/`gd` (worktrees), transcode helpers | `default/bash/fns/*` | Portable shell | No | here, one at a time, only if used |
| `~/Work` with `./bin` on PATH via mise | `install/config/mise-work.sh` | Same mise config | Similar: dotfiles' `git trust-bin` puts a trusted repo's `bin` on PATH | covered, or here with mise |

### Git config

Omarchy's `config/git/config` against thoughtbot's `gitconfig`:

| Setting | Omarchy | thoughtbot | Home |
| --- | --- | --- | --- |
| `init.defaultBranch` | `master` | `main` | keep thoughtbot's |
| `pull.rebase = true` | yes | no | here (`gitconfig.local`) |
| `push.autoSetupRemote = true` | yes | `push.default = current` | here. Overlaps with `current` |
| `diff.algorithm = histogram`, `diff.mnemonicPrefix` | yes | no | here, or an upstream candidate |
| `diff.colorMoved` | `plain` | `zebra` | keep thoughtbot's |
| `commit.verbose` | yes | `ci = commit -v` alias | covered |
| `branch.sort = -committerdate`, `tag.sort = -version:refname`, `column.ui = auto` | yes | no (`branches` alias only) | here, or upstream candidate |
| `rerere.enabled`, `rerere.autoupdate` | yes | no | **upstream candidate**. It pairs well with thoughtbot's `merge.ff only` and rebase habit |

## 2. The big swaps

| Area | Omarchy / Omakub | macOS choice | thoughtbot today | Home |
| --- | --- | --- | --- | --- |
| **Version manager** | `mise`. Omarchy sets `node@latest` globally (`install/config/mise-work.sh`). `omarchy-install-dev-env ruby` runs `mise use --global ruby@latest`, turns on idiomatic version files for Ruby, writes `gem: --no-document` and installs Rails | `brew "mise"`, plus `mise activate zsh`. mise reads `.tool-versions`, so existing projects keep working | **asdf**. Laptop installs it and the ruby and nodejs plugins. Dotfiles put asdf shims on PATH in `zshrc`, and ship `asdfrc` | **Upstream candidate**, but a large one: laptop, `zshrc` and `asdfrc` all change. Stage it here first. It also removes the PATH-order workaround in `zshrc.local` and the `asdf reshim` line in `laptop.local` |
| **Terminal** | **Alacritty** is the default (`config/xdg-terminals.list`, `install/omarchy-base.packages`). Ghostty, Kitty and foot are offered through `omarchy-install-terminal`, and Omarchy ships a config for each. Font: JetBrainsMono Nerd Font | **Ghostty** (`cask "ghostty"`, 1.4.0, native macOS UI). Port `config/ghostty/config`, dropping the Linux-only `async-backend` and `gtk-*` lines | None. Laptop installs no terminal. `laptop.local` installs `cask "alacritty"` | here. Ghostty **replaces** the Alacritty cask, which Homebrew has disabled (see Surprises) |
| **Multiplexer** | Omakub: **Zellij**. Omarchy: back to **tmux**, with `config/tmux/tmux.conf`. Prefix `C-Space` (and `C-b`), Alt-based pane and window keys, status bar on top, vi copy mode, 50000 lines of history, `escape-time` 0/10. Super+Alt+Return opens tmux | tmux | **Yes**, tmux is installed. Dotfiles' `tmux.conf` sets prefix2 `C-s`, hjkl panes, `screen-256color` and a grey status bar | here, in `tmux.conf.local`. The two configs disagree on prefix and keys, so this is taste and not a fix. Zellij is out |
| **Editor** | **Neovim + LazyVim**. Omarchy ships it as the `omarchy-nvim` package via `omarchy-nvim-setup`. Omakub clones `LazyVim/starter`, turns off relative numbers and animated scroll, and sets the theme. Extras: `luarocks` and `tree-sitter-cli` for `:checkhealth`. `EDITOR=nvim` | `brew "neovim"`, `brew "luarocks"`, `brew "tree-sitter-cli"`, plus the LazyVim starter in `~/.config/nvim` | **Vim**. Laptop installs `vim`. Dotfiles set `EDITOR=vim` and ship `vimrc` and `vimrc.bundles` | here. Set `EDITOR` and `VISUAL` to nvim in `zshrc.local`. thoughtbot would not swap its Vim default |
| **Docker** | Docker engine, buildx, compose. Log rotation in `daemon.json`, socket activation, user in the `docker` group | colima, `docker`, `docker-compose`, `docker-buildx` (or OrbStack or Docker Desktop) | No | here. See Surprises: colima, docker and compose are installed on this Mac but not recorded |

## 3. Desktop layer

Omarchy is a Hyprland desktop, so most of this layer is Wayland plumbing.
The useful thing to carry over is the keyboard model: Super plus a
number for workspaces, Super+Return for the terminal, Super+Shift plus a
letter for each app, and Super+Space for the launcher
(`default/hypr/bindings/*.conf`, `config/hypr/bindings.conf`).

| Omarchy piece | Purpose | macOS equivalent | Home |
| --- | --- | --- | --- |
| **Hyprland** (+ `uwsm`, `xdg-desktop-portal-*`, `hyprland-guiutils`) | Tiling compositor: workspaces 1 to 10, focus and swap with arrows, float, fullscreen, scratchpad | **AeroSpace**, an i3-like tiling WM with its own virtual workspaces. It needs no SIP change and has a plain-text config. Installed with `brew install --cask nikitabobko/tap/aerospace`, a third-party tap, not homebrew-cask. Replaces Rectangle in `laptop.local` | here |
| **Walker** + **elephant** | App launcher, emoji picker, menus (Super+Space) | **Raycast** (`cask "raycast"`) to replace Alfred, or keep Alfred. Spotlight is the built-in | here (#205 leaves this open) |
| `omarchy-menu` and about 280 `omarchy-*` scripts | System, theme, capture, toggle and install menus | Raycast script commands. Mostly out | out, except the theme switch |
| **Waybar** | Top bar | macOS menu bar. SketchyBar is a third-party tap | out, or here if wanted |
| **mako** | Notifications | Notification Centre | out |
| **hyprlock**, **hypridle**, **sddm**, **plymouth** | Lock screen, idle, login, boot splash | Built in. Idle lock via `defaults` / `sysadminctl` settings | out. Idle lock maybe a `defaults` slice |
| **hyprsunset** | Night light | Night Shift | out |
| **swayosd**, **brightnessctl**, **pamixer**, **wiremix**, **playerctl** | Volume, brightness, media keys | Built in | out |
| **impala** / **iwd**, **bluetui**, **power-profiles-daemon**, **ufw** | Wi-Fi, Bluetooth, power, firewall | Built in. Firewall via `socketfilterfw` | out, except maybe turning the firewall on |
| **grim**, **slurp**, **satty**, **gpu-screen-recorder**, **hyprpicker** | Screenshot, annotate, record, colour pick | Cmd+Shift+5, Markup, Digital Color Meter | out |
| **wl-clipboard**, **fcitx5**, **xcompose** | Clipboard, input method, compose key | Built in. Option-key accents | out |
| **nautilus**, **sushi**, **imv**, **evince**, **mpv** | Files, quick look, images, PDF, video | Finder, Quick Look, Preview, QuickTime. `mpv` if wanted | out |
| **Theme system**: `themes/*/colors.toml` rendered through `default/themed/*.tpl` into Alacritty, Ghostty, Kitty, btop, Neovim, Hyprland, Waybar, Walker, mako, Chromium, Obsidian and more. Default "Tokyo Night" (`install/config/theme.sh`) | One theme across terminal, editor and desktop | Nothing built in. A slice could pick one palette and set it in Ghostty, Neovim, btop, `bat` (`BAT_THEME`) and tmux, with macOS Dark Mode via `defaults` | here, after the terminal and editor slices (#205 "Not yet specified") |
| **Fonts**: JetBrainsMono Nerd Font, iA Writer, Noto, Font Awesome | Terminal and UI fonts | `cask "font-jetbrains-mono-nerd-font"`. CaskaydiaMono Nerd Font is already in `laptop.local` | here. Pick one, per "one replaces another" |
| **Web apps** (`install/packaging/webapps.sh`): HEY, Basecamp, WhatsApp, Google Photos/Contacts/Messages/Maps, ChatGPT, YouTube, GitHub, X, Figma, Discord, Zoom, Fizzy | Chromium `--app` windows with their own launchers and hotkeys | Chrome's "Install page as app", or Safari's "Add to Dock". Neither can be scripted cleanly | out, or a manual note |
| **Apps** in the base list: 1Password (+CLI), Chromium, Signal, Spotify, Obsidian, Typora, LocalSend, LibreOffice, Kdenlive, OBS, Pinta, Xournal++, gnome-calculator | Desktop apps | Casks exist for all, except Chromium and Xournal++, whose casks are **disabled**. 1Password, Spotify and Chrome are already in `laptop.local` | here, only the ones Rob uses. These are values, not mechanisms |
| Hardware fixes (`install/config/hardware/*`), limine, snapper, pacman, kernel hooks, `tzupdate`, sudoers tweaks | Linux machine setup | None needed | out |

## Surprises

1. **The Alacritty cask is disabled.** `brew info --cask alacritty` says
   "Disabled because it does not pass the macOS Gatekeeper check! It was
   disabled on 2026-09-01." `laptop.local` still lists `cask
   "alacritty"`, so a fresh UTM run of `sh mac` will probably fail or
   warn there. That is a reason to do the terminal swap to Ghostty early,
   not late. The Chromium and Xournal++ casks are disabled for the same
   reason.
2. **Omarchy's default terminal is Alacritty, not Ghostty.** Ghostty is
   an optional install (`bin/omarchy-install-terminal`), even though
   Omarchy ships a config for it. On macOS Ghostty is the natural pick
   anyway.
3. **Omarchy went back from Zellij to tmux.** Omakub installed Zellij.
   Omarchy installs tmux with a full config and builds AI-pane layouts
   (`tdl`) on top of it. That matches thoughtbot, which already installs
   tmux, so the multiplexer "swap" is only a key-binding change.
4. **Docker is installed but not recorded.** `brew info` shows `colima`,
   `docker` and `docker-compose` "Installed (on request)" on this Mac.
   `laptop.local` lists only `docker-buildx`. A fresh VM would not get
   them.
5. **AeroSpace is not in homebrew-cask.** It needs the
   `nikitabobko/tap` tap. That is the only third-party tap in this
   inventory, so a slice should decide whether that is acceptable.
6. **thoughtbot already matches Omarchy on history size** (32768 in
   both) and on `..`-style navigation. Those need no slice.

## Suggested slice order

This follows #205: least disruption first.

1. Small CLI tools, with their aliases and init lines: eza, bat, fd,
   zoxide, starship, lazygit, lazydocker, btop, dust, tlrc, jq, try.
   Possibly one slice per replaced command (`ls`, `cat`, `find`, `cd`,
   prompt). Upstream PR: ripgrep in place of the_silver_searcher.
2. Git settings in `gitconfig.local`. Upstream PR: `rerere`.
3. Record Docker (colima, docker, compose) in `laptop.local`, alongside
   the buildx job already in CLAUDE.md.
4. mise in place of asdf. Stage here, then propose upstream.
5. Ghostty in place of Alacritty, with the font choice.
6. tmux keys in `tmux.conf.local`, plus `tdl`.
7. Neovim + LazyVim in place of Vim, with `EDITOR`.
8. One theme across Ghostty, Neovim, tmux, btop and bat.
9. Desktop: AeroSpace in place of Rectangle, Raycast in place of
   Alfred (or not), then `defaults write` settings.
10. Pick one AI CLI and its alias.
