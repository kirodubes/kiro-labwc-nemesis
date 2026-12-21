# Changelog

All notable changes to **kiro-labwc** are documented here.
Format: one dated entry per day (`YYYY.MM.DD`), newest first.

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- `W-C-space` in rc.xml.

### Files Modified
- `etc/skel/.config/labwc/keybindings.txt`
- `etc/skel/.config/labwc/rc.xml`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/labwc/keybindings.txt`, `etc/skel/.config/labwc/rc.xml`

## 2026.12.06

### What Changed
- **Brightness keys only change the screen.** `brightnessctl` now runs with `-c backlight`. Without it, it takes the first device it finds, and on a PC without a screen backlight that is a keyboard LED (picard: the caps-lock light). Found by the new `bright:` check of the desktop test (2026-12-06, picard, en_US).

### Technical Details
- The two `XF86MonBrightness*` keybinds in rc.xml (still valid XML, xmllint).

### Files Modified
- `etc/skel/.config/labwc/rc.xml`

## 2026.12.05

### What Changed
- **The keyboard layout picked in the installer is used.** Before, the edition always started on US + Belgian (`us,be`), so a user who picked e.g. Belgian or German in Calamares typed US until Alt+Shift. On Belgian AZERTY, Super+1..9 / Super+Shift+1..9 now switch desktops (tested on picard: Super+2 did nothing).
- **The app menu is leftwm's** (Erik): Super+D, Super+Space, Super+F11/F12, the top-left bar icon and "Applications" in the right-click menu open rofi with leftwm's `launcher2.rasi` look, not the plain rofi theme.
- **Super+Ctrl+L opens the lock-screen wallpaper picker (archlinux-betterlockscreen), as on every X11 edition; it
  no longer locks** (Erik: the same key on all systems, never a lock). Locking: archlinux-logout (Lock) or idle
  (hypridle). keybindings.txt says "Lock-screen wallpaper (archlinux-betterlockscreen)".
- **The app menu highlights the selected entry** (Erik: amber). leftwm's launcher2 theme colours it with `@sa`,
  which colors.rasi did not define: rofi warned on every start and drew no highlight.

### Technical Details
- `kiro-labwc-session` replaces the untouched shipped `XKB_DEFAULT_LAYOUT=us,be` line in `~/.config/labwc/environment` with `XKBLAYOUT` (+ `XKB_DEFAULT_VARIANT`) from `/etc/vconsole.conf`. A changed line is kept; no stamp, so after `skell` the next login applies it again; no-op on the live ISO.
- When the first layout is `be`, the untouched `W-1..9` / `W-S-1..9` desktop keybinds in `rc.xml` move to the AZERTY keysyms. Binding both sets is not safe: on QWERTY Shift+7 gives `&`.
- The super+ctrl+L line runs archlinux-betterlockscreen instead of loginctl lock-session; the comment about the
  hypridle lock path is replaced. Existing users keep their seeded config until skell.
- colors.rasi: `sa: #ffb30033` (the existing `bga` amber). Checked on picard (labwc): amber block on the selected entry.

### Files Modified
- `usr/bin/kiro-labwc-session`, `etc/skel/.config/labwc/rc.xml`, `etc/skel/.config/labwc/menu.xml`, `etc/skel/.config/labwc/rofi/` (new: `launcher2.rasi`, `colors.rasi` from kiro-leftwm), `etc/skel/.config/waybar/config-labwc.jsonc`
- `etc/skel/.config/labwc/rc.xml`, `etc/skel/.config/labwc/keybindings.txt`
- `etc/skel/.config/labwc/rofi/colors.rasi`

## 2026.12.04

### What Changed
- Login screen: the session is now called "Kiro Labwc" (was "Kiro labwc"), so every Kiro tiling WM reads "Kiro <Name>"
  with one capitalisation rule in the SDDM list.

### Technical Details
- `usr/share/wayland-sessions/kiro-labwc.desktop`: only the `Name=` line changed; the file name stays,
  so SDDM's remembered last session still matches.

### Files Modified
- `usr/share/wayland-sessions/kiro-labwc.desktop`

## 2026.12.03

### What Changed
- **The new ohmychadwm keys** (MASTER_TODO P2 "Wayland keybindings", twin first): 11 new binds, only where free, never overwriting: super+K cheatsheet, super+shift+F/B/N/M files, browser, editor, spotify; super+ctrl+A volume control; super+ctrl+shift+A AI agent (`claude` in alacritty); super+ctrl+L lock; alt+volume keys 1%; XF86AudioMicMute. `keybindings.txt` updated. Tested on picard with real key presses (a uinput keyboard, so through the compositor's own `us,be` keymap) as a second user: all 11 pass.
- New testing twin `kiro-labwc-nemesis` (opt-in, not on any ISO), cloned with full history from
  production `d3f3460`. First change: a user without the edition's config (made before it was installed, or a
  deleted folder) gets it at login; before, labwc then runs on its built-in defaults, without Kiro's config.

### Technical Details
- Keys: `<keybind>` entries after the super+ctrl+S cheatsheet bind; labwc binds by the first layout (`us,be`), the same as every existing key. Lock = `loginctl lock-session`, so hypridle runs its lock_cmd (hyprlock); mic and volume through `wpctl`, like the existing audio keys.
- its own session entry "Kiro labwc" (`usr/share/wayland-sessions/kiro-labwc.desktop` → `usr/bin/kiro-labwc-session`)
  seeds `.config/labwc .config/waybar/config-labwc.jsonc` with `kiro-seed-config`, exports `DESKTOP_SESSION=labwc` and execs labwc; the upstream entry
  is hidden (`kiro-labwc-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides on removal).

### Files Modified
- `etc/skel/.config/labwc/rc.xml`, `etc/skel/.config/labwc/keybindings.txt`
- `usr/bin/kiro-labwc-session`
- `usr/bin/kiro-labwc-hide-upstream-session`
- `usr/share/wayland-sessions/kiro-labwc.desktop`
- `usr/share/libalpm/hooks/kiro-labwc-hide-upstream-session.hook`
- `CLAUDE.md`, `README.md`, `CHANGELOG.md`

## 2026.11.01

### The waybar clock follows the system language

**What Changed.** The clock in the bar showed English day and month names ("Sun 01 Nov") on every system, whatever language was chosen. It now uses the system's date format, so a French system shows "dim. 01 nov.". Found in the KiroTux language test on a French and a Japanese install.

**Technical Details.** waybar formats the clock with C++ `std::format`, which ignores the locale for `%a`/`%b` unless the format carries the `L` flag: `{:%a %d %b  %H:%M}` → `{:L%a %d %b  %H:%M}`. waybar takes the language from `LC_TIME`, which Calamares writes from the region chosen at install. Tested live on a wayfire install: `L` + `LC_TIME=fr_FR.UTF-8` gave "dim. 01 nov.", either one alone stayed English. Only `/etc/skel` changes, so existing users keep their own `~/.config/waybar` (run `skell` or add the `L` by hand).

**Files Modified.** `etc/skel/.config/waybar/config-labwc.jsonc`, `CHANGELOG.md`

## 2026.10.23

### What Changed

- **Variety + recolour works on every wallpaper, with the right colours.** Same two fixes as kiro-wayfire 26.10-12:
  - The theme now uses **pywal16** (`python-pywal16`), the maintained fork of pywal. The old pywal 3.3 (archived
    upstream) gave up on flat wallpapers with few colours and then nothing was recoloured (about 1 in 25 Variety
    wallpapers). `set-theme.sh` is unchanged.
  - Alt+Shift+N, Alt+Shift+P, Alt+Shift+T and Alt+Shift+F wait 3 seconds instead of 1 before asking Variety for the
    new wallpaper: after 1 second Variety could still report the previous one, so the colours lagged one wallpaper
    behind. New installs only; existing users can change `sleep 1` to `sleep 3` in their `~/.config/labwc/rc.xml`.

### Technical Details

- pywal 3.3's imagemagick backend needs 16 distinct colours and exits 1 when it can't find them; `set-theme.sh` runs
  under `set -e`, so it stopped before waybar and the borders. The package dependency (KIRO-PKG-BUILD-APPS
  PKGBUILD) moves to `python-pywal16`, built from its AUR recipe into nemesis_repo. It `provides`/`conflicts`
  `python-pywal`, so an update replaces the old package. Both fixes were tested on wayfire on bare metal.

### Files Modified

- `etc/skel/.config/labwc/rc.xml`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-labwc` to `~/KIRO/kiro-labwc` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-labwc`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `labwc/rc.xml`: `<action name="Execute" command="kiro-screenshot region" />`. The old `sh -c` wrapper
  and its `&quot;` escaping are dropped — a single command needs no shell.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/labwc/rc.xml`
- `etc/skel/.config/labwc/keybindings.txt`

## 2026.07.09

### README: correct waybar file + drop shared files it no longer ships

**What Changed**
- "What it ships" listed waybar `config.jsonc`/`style.css`/`colors.css` and
  `etc/skel/.config/{mako,hypr}/`. This package ships only `waybar/config-labwc.jsonc`; the waybar
  `style.css`/`colors.css`, notifications (`mako`) and the hyprlock/hypridle lock come from the
  shared `kiro-wayland-dotfiles` base (2026.06.30 extraction). README corrected.

**Files Modified**
- `README.md`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `XKB_DEFAULT_LAYOUT` / `XKB_DEFAULT_OPTIONS` in `environment`.

**Files Modified**
- `etc/skel/.config/labwc/environment`

## 2026.07.02

### What Changed
- **Moved `/etc/dconf/profile/user` + `/etc/dconf/db/local.d/00-kiro.conf` to
  `kiro-wayland-dotfiles`.** All 9 Kiro Wayland editions had shipped identical copies of these
  files, which conflicted in pacman whenever two editions were installed on the same machine.
  Settings unchanged — now owned once in the shared package (already a dependency here).

### Files Modified
- `etc/dconf/` (removed, moved to `kiro-wayland-dotfiles`)

## 2026.07.01

### What Changed
- **Added Variety wallpaper-rotator autostart + keybinds.** `variety` (configured by
  `kiro-variety-config`) now autostarts alongside the existing static `swaybg` wallpaper. Ported
  the ohmychadwm `keybindings.txt` scheme (alt+N/P/T/F/arrows/Up/Down/W): next/previous/trash/
  favorite/pause/resume/selector, plus alt+shift+N/P/T/F/U combos that also trigger this edition's
  `set-theme.sh` pywal recolor (waybar + the Openbox titlebar `themerc`). `variety` +
  `kiro-variety-config` added to `depends=()`.

### Technical Details
- Verified no existing bare-Alt binds collided with alt+n/p/t/f/w/arrows before adding (only
  `super`/`W-` combos existed on those keys).
- **Added a waybar top-left app-launcher icon**, wired to `rofi -show drun` — the same command
  already bound to `SUPER+D`, not a new launcher backend (unlike kiro-wayfire, which got a
  fuzzel/nwg-drawer swap the same day; labwc keeps plain rofi for now).

### Files Modified
- [etc/skel/.config/labwc/rc.xml](etc/skel/.config/labwc/rc.xml)
- [etc/skel/.config/labwc/autostart](etc/skel/.config/labwc/autostart)
- [etc/skel/.config/labwc/keybindings.txt](etc/skel/.config/labwc/keybindings.txt)
- [etc/skel/.config/waybar/config-labwc.jsonc](etc/skel/.config/waybar/config-labwc.jsonc)
- [CLAUDE.md](CLAUDE.md)
- [../KIROTUX-PKG-BUILD/kiro-labwc/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-labwc/PKGBUILD)

## 2026.06.30

### What Changed
- **Moved shared dotfiles into the new `kiro-wayland-dotfiles` base** — mako, hyprlock/hypridle,
  and the waybar `colors.css`/`style.css` now come from that package (resolves the cross-edition
  file conflict, e.g. kiro-hyprland ↔ kiro-river both owning `~/.config/mako/config`). This edition
  now ships only its `waybar/config-<wm>.jsonc` and launches `waybar -c` against it.
- **Initial config package** for the Kiro labwc edition — the lightweight Openbox-style member of
  the KIROTUX Wayland line, and its **first stacking (non-tiling)** edition. Completes the named
  seven-edition lineup (hyprland · niri · sway · river · wayfire · dwl · labwc).
- Ships the same waybar + mako + swaybg shell as kiro-hyprland (look/feel match); the SUPER keybind
  grammar is ported onto labwc's Openbox vocabulary (snap-to-edge, desktops, right-click menu).
- **pywal theming, including the titlebars** — `set-theme.sh` regenerates the waybar palette **and**
  the Openbox `themerc-override`, then `labwc --reconfigure` applies the decoration colours live.
- **Right-click root menu** (`menu.xml`) — labwc's signature Openbox feature, Kiro-branded.

### Technical Details
- `etc/skel/.config/labwc/`: `rc.xml` (Openbox `<keybind key="W-…">` binds — CTRL+ALT launchers +
  SUPER+F1..F12 + snap-to-edge as the poor-man's tiling + GoToDesktop/SendToDesktop for the 9
  Openbox desktops + `kiro-keybindings` on Super+Ctrl+S), `menu.xml`, `autostart` (plain shell),
  `environment` (be,us + compose:caps), `themerc-override` (Tokyo Night decorations).
- **No tiling** — window management is Openbox-style (move/resize/snap/maximize); `keybindings.txt`
  is written in Openbox vocabulary, not the tiling template.
- **Shell ported from kiro-hyprland** — waybar uses `wlr/taskbar` (labwc has no native waybar
  workspace module, like wayfire); `GTK_A11Y=none waybar` in autostart avoids the ~25s at-spi login
  stall. `mako` + `style.css` Tokyo Night defaults, overwritten at login by pywal.
- **Lock** = hyprlock + hypridle (line-consistent).
- Everything from `extra` (`wlogout` optdepend from chaotic-aur) — **nothing built into
  `nemesis_repo`**; the cleanest packaging gate in the line.

### Files
- `etc/skel/.config/labwc/{rc.xml,menu.xml,autostart,environment,themerc-override,keybindings.txt,bg/kiro.jpg,scripts/{set-theme.sh,import-gsettings.sh}}`
- `etc/skel/.config/waybar/{config.jsonc,style.css,colors.css}`
- `etc/skel/.config/{mako/config,hypr/{hyprlock,hypridle}.conf}`
- `README.md`, `CLAUDE.md`, `up.sh`, `setup.sh`, `.gitignore`, `kiro.jpg`

### Not yet verified
- The labwc config is **not validated on a real labwc boot** (not installed on the build box) — run
  `labwc --reconfigure` / check against the 0.20 man pages (`labwc-config.5`, `labwc-actions.5`,
  `labwc-theme.5`) on a real session. In particular confirm `<desktops><number>`, `GoToDesktop
  to="N"`, `SendToDesktop`, and `SnapToEdge` against labwc 0.20.
- `kiro-keybindings` / `/kiro-create-keybindings` still need **labwc** added to their WM-detection
  table (known gap, same one the other editions hit).
