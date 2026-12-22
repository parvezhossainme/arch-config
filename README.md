# ML4W PHME Dotfiles

Personal Arch Linux + Hyprland dotfiles based on the ML4W Hyprland workflow (ML4W Dotfiles stable release 2.9.9.5), kept as a working backup of my desktop setup.

This repo contains my shell, Hyprland, Waybar, Quickshell, Rofi, theming, and utility configuration so I can reproduce the setup on a fresh machine. Keybindings, workspaces, and window-gap settings are the most important parts and are always kept up to date here.

## Repository

- GitHub: https://github.com/parvezhossainme/arch-config
- Default branch: `parvezhossainme`

## What Is Included

- Shell: `.bashrc`, `.zshrc`, `.config/bashrc`, `.config/zshrc`, `.config/fish`
- Hyprland: `.config/hypr` (keybindings, workspaces, monitors, gaps, window rules, scripts)
- Bar/launcher/notifications: `.config/waybar`, `.config/rofi`, `.config/swaync`, `.config/wlogout`, `.config/walker`
- Terminal and tools: `.config/kitty`, `.config/btop`, `.config/fastfetch`, `.config/ohmyposh`
- Theming: `.config/gtk-3.0`, `.config/gtk-4.0`, `.config/matugen`, `.config/qt6ct`, `.config/xsettingsd`
- ML4W settings: `.config/ml4w` (launchers, screenshot settings, colors, wallpaper)
- Extra components: `.config/quickshell`, `.config/waypaper`, `.config/sidepad`, `.config/vim`
- Login screen: `kasumi-greeter/` (backup copies of the kasumi greeter, greetd and login-screen monitor/keyboard configs)

## Screenshots

### Desktop Overview

![Desktop Overview](.config/quickshell/overview/assets/image.png)

### Wallpaper Preview

![Wallpaper Preview](.config/ml4w/wallpapers/default.jpg)

## Quick Start

Clone into your home directory (or any location you prefer):

```bash
git clone -b parvezhossainme https://github.com/parvezhossainme/arch-config.git
```

Then copy/symlink the files you want into your `$HOME`.

## Package Installation (Arch Linux)

Main packages used by these dotfiles:

```bash
sudo pacman -Syu --needed \
	hyprland hyprlock hypridle \
	waybar rofi rofi-emoji swaync wlogout walker \
	kitty fish zsh btop fastfetch vim \
	wl-clipboard cliphist grim slurp swappy \
	brightnessctl playerctl wireplumber
```

Optional packages (AUR, with `paru` or `yay`):

```bash
paru -S --needed waypaper matugen-bin
```

Flatpak is **not** required. The config uses local utilities instead of Flatpak apps (see Personal Changes below).

## Personal Changes (PHME)

### Hyprland workspaces and monitors

Defined in `.config/hypr/hyprland-gui.lua` and `.config/hypr/workspaces.lua`:

| Workspace | Monitor | Rule |
| --- | --- | --- |
| 1 | `HDMI-A-1` | default workspace on external monitor |
| 2 | `eDP-1` | default workspace on laptop display |
| 3 | `eDP-1` | pinned to laptop display |
| 4 | `HDMI-A-1` | pinned to external monitor |

Monitors: laptop `eDP-1` (2560x1600@165Hz, scale 1.67) and external `HDMI-A-1`.

### Window gaps and decorations

Defined in `.config/hypr/conf/windows/default.lua` and `.config/hypr/conf/decorations/default.lua`:

- `gaps_in = 3`, `gaps_out = 4`, `border_size = 2`
- Layout: `dwindle`
- Window rounding: `10`, inactive opacity `0.9`, blur and shadows enabled
- Window style variants (borders, glass, transparent, no-border, `no-border-more-gaps`, gamemode with `gaps_in/out = 0`) live in `.config/hypr/conf/windows/`

### Screenshot and emoji tools

- Screenshot editor: **`swappy -f`** (`.config/ml4w/settings/screenshot-editor`), used by `grimblast` when choosing **Edit** in the screenshot menu.
- Emoji picker: **`rofi -modi emoji -show emoji`** (`.config/ml4w/settings/emojipicker.sh`) via `rofi-emoji`. The `SUPER + CTRL + E` binding is commented out in `.config/hypr/conf/keybindings/default.lua`; uncomment it to enable the picker.

### No Flatpak dependency

Flatpak is removed from this setup (no Flatpak apps/runtimes installed):

- Waybar launchers call local **`ml4w-dotfiles-settings`** and Quickshell IPC (**`qs ipc call sidebar/welcome/calendar/power toggle`**) instead of `flatpak run com.ml4w.*`.
- ML4W update scripts (`ml4w-install-system-updates`, `installupdates.sh`) only run `flatpak update` if the `flatpak` command exists.
- `.gitignore` excludes temporary/backup files and AI/agentic assistant files (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.cursor/`, etc.).

### Login screen (kasumi on greetd)

The login manager is the Quickshell greeter from [Sam1624/kasumi](https://github.com/Sam1624/kasumi) run by `greetd` on tty1 (`ly@tty2` is disabled; the `ly` package is kept for rollback). It replaces only the login screen — the desktop UI and keybindings are unchanged.

Backed-up config files in `kasumi-greeter/`:

| Repo file | Live path | Purpose |
| --- | --- | --- |
| `config.json` | `/var/lib/kasumi-greeter/config.json` | Theme `kasumi`, user `parvezdev`, session `hyprland` |
| `local.lua` | `/etc/kasumi-greeter/local.lua` | Login-screen keyboard layout and monitor setup |
| `greetd-config.toml` | `/etc/greetd/config.toml` | greetd runs `/usr/share/kasumi-greeter/greeter/launch.sh` as `greeter` |

Restore a config file, for example:

```bash
sudo install -Dm644 kasumi-greeter/greetd-config.toml /etc/greetd/config.toml
sudo install -Dm644 kasumi-greeter/local.lua /etc/kasumi-greeter/local.lua
sudo install -Dm644 kasumi-greeter/config.json /var/lib/kasumi-greeter/config.json
```

Rollback to `ly` and check logs:

```bash
~/.mydotfiles/kasumi/scripts/greeter.sh disable
sudo systemctl enable ly@tty2.service
sudo reboot

~/.mydotfiles/kasumi/scripts/greeter.sh status
journalctl -b -t kasumi-greeter
journalctl -b -u greetd
```

Note: kasumi logs a Quickshell warning when `quickshell` was built against a different Qt minor version than the installed one; rebuild `quickshell` if the greeter crashes on boot (greetd auto-restarts it, and falls back to `agreety` after two failures).

## Keybindings

Source: `.config/hypr/conf/keybindings/default.lua` (`mainMod = SUPER`). Commented-out binds in that file are not listed.

### Applications and tools

| Shortcut | Action |
| --- | --- |
| `SUPER + Enter` | Open terminal |
| `SUPER + B` | Open browser |
| `SUPER + E` | Open file manager |
| `SUPER + A` | Open application launcher (Rofi) |
| `SUPER + V` | Open clipboard manager (cliphist) |
| `SUPER + CTRL + C` | Calculator / ML4W Calendar widget *(bound twice in default.lua: line 9 calculator, line 100 calendar — remove one if they conflict)* |
| `SUPER + CTRL + K` | Show keybindings |
| `SUPER + CTRL + S` | Toggle ML4W Sidebar widget (Quickshell) |
| `SUPER + Tab` | Open Select Window overview |
| `SUPER + CTRL + T` | Open Waybar theme switcher |
| `CTRL + ALT + T` | Open Select Theme window menu |

### Workspaces

| Shortcut | Action |
| --- | --- |
| `SUPER + 1..0` | Focus workspace 1..10 |
| `SUPER + SHIFT + 1..0` | Move active window to workspace 1..10 |
| `SUPER + mouse scroll down` | Switch to next workspace |
| `SUPER + mouse scroll up` | Switch to previous workspace |
| `SUPER + ALT + F` | Toggle special workspace `magic` |
| `SUPER + ALT + S` | Toggle window in/out of special workspace `magic` |

### Window management

| Shortcut | Action |
| --- | --- |
| `SUPER + Q` | Kill active window |
| `SUPER + SHIFT + Q` | Quit active window and all open instances |
| `SUPER + F` | Toggle fullscreen |
| `SUPER + M` | Toggle maximize window |
| `SUPER + T` | Toggle floating |
| `SUPER + SHIFT + T` | Toggle floating for all windows on workspace |
| `SUPER + ALT + T` | Toggle floating + pinned |
| `SUPER + G` | Toggle window group |
| `SUPER + J` | Toggle split |
| `SUPER + K` | Swap split |
| `SUPER + Arrow Keys` | Move focus (left/right/up/down) |
| `SUPER + SHIFT + Arrow Keys` | Resize active window (keyboard, 100px steps) |
| `SUPER + ALT + Arrow Keys` | Swap tiled window in direction |
| `SUPER + mouse drag` | Move window |
| `SUPER + mouse right-drag` | Resize window |

### Screenshots and OCR

| Shortcut | Action |
| --- | --- |
| `SUPER + PRINT` | Screenshot menu (Copy / Save / Copy+Save / Edit with `swappy`) |
| `SUPER + S` | Instant full-screen screenshot |
| `SUPER + SHIFT + S` | Instant area screenshot + copy |
| `SUPER + ALT + A` | Extract text from area (OCR via `tesseract`) |

### System, theme, and wallpaper

| Shortcut | Action |
| --- | --- |
| `SUPER + CTRL + P` | Open power menu (Quickshell) |
| `SUPER + CTRL + L` | Lock screen |
| `SUPER + CTRL + R` | Reload Hyprland configuration (`hyprctl reload`) |
| `SUPER + SHIFT + R` | Reload Hyprland config (ML4W script) |
| `SUPER + SHIFT + B` | Reload Waybar |
| `SUPER + CTRL + B` | Toggle Waybar |
| `SUPER + SHIFT + M` | Toggle light/dark theme |
| `SUPER + ALT + G` | Toggle game mode (gaps become 0) |
| `SUPER + SHIFT + H` | Toggle Hyprsunset (night light) |
| `SUPER + SHIFT + W` | Change wallpaper (random via ML4W wallpaper app) |
| `SUPER + CTRL + W` | Open wallpaper selector |
| `SUPER + ALT + W` | Start random wallpaper automation |

### Media and hardware keys

| Key | Action |
| --- | --- |
| `Volume Up / Down` | Raise / lower volume 5% (`wpctl`) |
| `Volume Mute` | Mute audio |
| `Mic Mute` | Mute microphone |
| `Brightness Up / Down` | Increase / decrease brightness 5% (`brightnessctl`) |
| `Next / Play / Pause / Prev` | Media playback control (`playerctl`) |

## Update Workflow

When you modify configs:

```bash
git add .
git commit -m "Update dotfiles"
git push
```

## Notes

- `.gitignore` excludes machine-specific noise, temporary files (`*.bak`, `*.old`, `* (copy *).*`), and AI/agentic assistant files (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.cursor/`, `.aider*`, etc.).
- Always review what will be committed:

```bash
git status
git diff --staged
```
