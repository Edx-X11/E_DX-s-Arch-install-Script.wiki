```text
   ███████╗    ██████╗ ██╗  ██╗
   ██╔════╝    ██╔══██╗╚██╗██╔╝   Arch install script v3 "Blood Moon"
   █████╗      ██║  ██║ ╚███╔╝    KDE Plasma · NVIDIA · Steam · VR · VRChat
   ██╔══╝      ██║  ██║ ██╔██╗
   ███████╗███╗██████╔╝██╔╝ ██╗   github.com/Edx-X11
   ╚══════╝╚══╝╚═════╝ ╚═╝  ╚═╝
```

# E_DX's Arch Install Script

One script that turns a fresh Arch Linux ISO into a riced **KDE Plasma** desktop that's ready for **gaming, VR and VRChat creation**. It checks your hardware first and picks the right graphics driver and audio tweaks for your machine.

## Start here

| I want to... | Page |
|---|---|
| Install it | [[Installation]] |
| Change the username, skip VR, pick a driver... | [[Options]] |
| Know what it does with my GPU and audio | [[Hardware Detection]] |
| See how it looks | [[Rice Preview]] |
| Understand or change the look | [[Blood Moon Rice]] |
| Play games, use VR, make VRChat content | [[Gaming, VR and VRChat]] |
| Put the installer on its own boot USB | [[Custom ISO]] |
| Fix something | [[Troubleshooting]] |
| Quick answers | [[FAQ]] |
| Know what's inside the script | [[How It Works]] |

## At a glance

- **Base:** UEFI, Btrfs with snapshots you can boot from GRUB, zram swap, `linux` + `linux-lts`
- **Desktop:** KDE Plasma 6 on Wayland, Plasma Login Manager, Dolphin, kitty, Brave, Spotify
- **Look:** the *Blood Moon* rice: rose and plum colours, floating top bar, side dock, desktop clock and CPU/RAM rings
- **Graphics:** NVIDIA (open driver for RTX 20-series and newer, 580xx for GTX 10/900), AMD, Intel, hybrid laptops
- **Gaming:** Steam, Gamemode, MangoHud, Gamescope, ProtonUp-Qt
- **VRChat:** ALCOM, Unity Hub, VRCX
- **VR:** SteamVR helper, Envision (Monado), WiVRn for wireless headsets
- **Extras:** [gromfetch](https://github.com/Edx-X11/Gromfetch) in every terminal, E_DX weather checker

> ⚠️ The installer **erases the disk you choose**. It asks you to type the disk name to confirm.
