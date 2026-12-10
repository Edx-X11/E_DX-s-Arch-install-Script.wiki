# Installation

## What you need

- A PC that can boot in **UEFI** mode (almost anything from the last ten years). Legacy BIOS isn't supported.
- A USB stick (2 GB or more) for the Arch ISO
- An internet connection (wired is easiest)
- A disk you're happy to **erase completely**

> 💡 **Try it in a virtual machine first.** VirtualBox or QEMU/virt-manager work; turn on **EFI** in the VM settings and give it at least 40 GB of disk and 4 GB of RAM.

## 1. Make the boot USB

Download the latest ISO from [archlinux.org/download](https://archlinux.org/download/) and write it to the USB stick with [Rufus](https://rufus.ie) or [balenaEtcher](https://etcher.balena.io) on Windows, or `dd` on Linux.

Prefer an ISO with the installer already on it? See [[Custom ISO]].

## 2. Boot it

Boot from the USB (often F12, F8 or Esc at power-on), and pick the first menu entry. You land at a `root@archiso` prompt.

If the screen says the system isn't in UEFI mode, the script will stop. Turn on UEFI (and turn off CSM/Legacy) in your firmware settings and boot again.

## 3. Get online

Wired: it's automatic.

Wi-Fi:

```bash
iwctl
[iwd]# device list                      # find your device, e.g. wlan0
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect "Your Network"
[iwd]# exit
```

Check with `ping -c3 archlinux.org`.

## 4. Run the installer

```bash
pacman -Sy git
git clone https://github.com/Edx-X11/E_DX-s-Arch-install-Script
cd E_DX-s-Arch-install-Script
./archv3.sh
```

## 5. Answer the questions

1. **Hardware check:** it shows the CPU, GPU, driver and audio tweaks it picked. Press Enter if it looks right, or Ctrl+C and re-run with an override (see [[Options]]).
2. **Disk:** pick from the list, e.g. `/dev/nvme0n1` (just `nvme0n1` works too).
3. **Username and hostname**
4. **Passwords:** root, then your user. Typed twice, never saved to disk.
5. **Confirm:** type the disk name again. **This is the point of no return.**

## 6. Wait

The base system takes a few minutes. Then the long part: packages and AUR builds. Envision and Unity Hub take the longest. Expect **30 to 90 minutes** depending on your internet and CPU.

Anything optional that fails (an AUR package, the weather script) doesn't stop the install. It's listed at the end, and saved to `/var/log/edx-install-warnings.log`.

## 7. Reboot and log in

Press Enter to reboot and remove the USB. Log in at the Plasma login screen. The [[Blood Moon Rice]] applies itself on that first login, taking about ten seconds.

## Next steps

- [[Gaming, VR and VRChat]]: SteamVR, VRChat and ALCOM setup
- Weather checker: open **E_DX Weather** once, then add your OpenWeatherMap API key to the script in `~/.local/share/edx-weather/`
- If something's off, see [[Troubleshooting]]
