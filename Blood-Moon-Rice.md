# Blood Moon Rice

A dusky rose-and-plum look for KDE Plasma 6, inspired by a blood-moon wallpaper.

👀 **See it:** [[Rice Preview]]

## What you get

- **Top bar** (floating): blood-moon app launcher, clock, moon-phase desktops **🌒 I · 🌓 II · 🌔 III · 🌕 IV**, now playing with a scrolling title and controls, system tray
- **Side dock** (floating, left): Dolphin, Spotify, Brave, Steam, kitty
- **Desktop:** the *Blood Moon Clock*: outlined time with the day in a script font across it and the date in serif capitals, plus CPU and RAM rings
- **Colours:** the *Blood Moon* colour scheme, Papirus-Dark icons, blur behind panels
- **Terminal:** kitty with matching colours and a JetBrains Mono Nerd Font, plus a starship prompt with a ☾ moon
- **Wallpaper:** an original blood-moon-over-misty-forest image, also on the **login** and **lock** screens
- **Boot splash:** the blood moon fades in with "E_DX" underneath
- **Apps:** Konsole and btop themes, capitaine cursors, and GTK apps (Firefox, Steam) follow the colours

## How it's installed

The files live in the [`rice/`](https://github.com/Edx-X11/E_DX-s-Arch-install-Script/tree/main/rice) folder of the repo. The installer copies them to:

| From `rice/` | Installed to |
|---|---|
| `look-and-feel/com.edx.bloodmoon` | `/usr/share/plasma/look-and-feel/` (panels, dock, widgets) |
| `colors/BloodMoon.colors` | `/usr/share/color-schemes/` |
| `wallpaper/EdxBloodMoon` | `/usr/share/wallpapers/` |
| `apply-rice.sh` | `/usr/local/bin/edx-apply-rice` |
| `kitty/kitty.conf` | `~/.config/kitty/` |
| `shell/starship.toml` | `~/.config/` |
| `plasmoids/com.edx.bloodmoon.clock` | `/usr/share/plasma/plasmoids/` (the desktop clock) |
| `icons/edx-bloodmoon.png` | `/usr/share/pixmaps/` (launcher icon) |
| `konsole/BloodMoon.*` | `/usr/share/konsole/` |
| `btop/bloodmoon.theme` | `/usr/share/btop/themes/` |
| `login/plasmalogin.conf` | added to `/etc/plasmalogin.conf` (login screen wallpaper) |

The now-playing widget is [PlasMusic Toolbar](https://github.com/ccatterina/plasmusic-toolbar) from the AUR (`plasma6-applets-plasmusic-toolbar`). If it, or the Blood Moon Clock, isn't available, Plasma's own widgets are used instead.

Plasma isn't running during the install, so the rice is applied **on your first login** by an autostart entry that removes itself afterwards.

If `archv3.sh` is run without the `rice/` folder next to it, it downloads the repo to get it.

## Commands

```bash
edx-apply-rice                                  # re-apply everything (resets panels and widgets)
edx-apply-rice --wallpaper ~/Pictures/art.png   # same, with your own wallpaper
```

Blood Moon also shows up in **System Settings → Colors & Themes → Global Theme** as *E_DX Blood Moon*, and its colours under **Colors** as *Blood Moon*.

## Customising

- **Wallpaper only:** right-click the desktop → *Desktop and Wallpaper*
- **Login screen:** System Settings → *Login Screen*
- **Brave:** Settings → Appearance → Theme → *GTK* or *Qt* to follow the colours (it doesn't by default)
- **Desktop names:** right-click the desktop pager → *Configure Virtual Desktops*
- **Dock apps:** right-click an icon → *Pin to Task Manager* / *Unpin*
- **Colours:** edit `/usr/share/color-schemes/BloodMoon.colors` (or copy it to `~/.local/share/color-schemes/` under a new name)
- **Layout:** `rice/look-and-feel/com.edx.bloodmoon/contents/layouts/org.kde.plasma.desktop-layout.js` sets up the panels and widgets

### Palette

| Role | Hex |
|---|---|
| Background | `#1B1418` |
| Surface | `#241A20` |
| Text | `#E8D3D6` |
| Muted text | `#9C8590` |
| **Accent (moon rose)** | `#D98A8F` |
| Link / highlight | `#E6A3A0` |
| Red | `#C9545D` |
| Green | `#8FAE8B` |
| Amber | `#D8A66A` |
| Mauve | `#B88CAA` |

The same palette is used by [gromfetch](https://github.com/Edx-X11/Gromfetch)'s Windows Terminal scheme.
