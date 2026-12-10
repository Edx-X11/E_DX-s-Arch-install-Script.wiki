# Troubleshooting

## During the install

<details><summary><b>"Not booted in UEFI mode"</b></summary>

Turn on UEFI and turn off CSM / Legacy boot in your firmware settings, then boot the ISO again. In a VM, turn on EFI.
</details>

<details><summary><b>"No internet"</b></summary>

Wired: check the cable. Wi-Fi: connect with `iwctl` (see [[Installation]]). Then re-run `./archv3.sh`.
</details>

<details><summary><b>"is in use (is it the USB stick you booted from?)"</b></summary>

You picked the disk the ISO is running from. Pick your real drive instead (`lsblk` shows sizes).
</details>

<details><summary><b>Some packages were listed as failed at the end</b></summary>

Optional parts never stop the install. After booting, retry one by hand:

```bash
paru -S envision-xr-git        # or yay -S ...
```

All warnings are in `/var/log/edx-install-warnings.log`.
</details>

<details><summary><b>"The configuration stage stopped early"</b></summary>

Something essential failed. Your passwords are still set and nothing is unmounted, so you can finish by hand:

```bash
arch-chroot /mnt
bash /root/edx/chroot.sh
exit
reboot
```

The full log is `/tmp/edx-install.log` (also copied to `/mnt/root/`).
</details>

## After installing

<details><summary><b>Black screen after the login screen (NVIDIA)</b></summary>

At the GRUB menu choose *Advanced options → linux-lts*. If that works, the main kernel's driver module didn't build. Log in and run:

```bash
sudo pacman -S nvidia-open-dkms linux-headers
sudo mkinitcpio -P
```
</details>

<details><summary><b>An update broke something</b></summary>

Boot an older snapshot: GRUB menu → *Arch Linux snapshots* → pick one from before the update. Snapshots are taken hourly (Snapper). To make it permanent, see the [ArchWiki on Snapper](https://wiki.archlinux.org/title/Snapper#Restoring_/_to_its_previous_snapshot).
</details>

<details><summary><b>The rice didn't apply / panels look wrong</b></summary>

```bash
edx-apply-rice
```
</details>

<details><summary><b>No sound</b></summary>

Check what was detected: `cat /etc/edx/hardware.txt`. Then:

```bash
systemctl --user restart pipewire wireplumber
```

Laptop with Intel audio and still nothing? `sudo pacman -S sof-firmware alsa-ucm-conf` and reboot.
</details>

<details><summary><b>Spotify isn't in the dock</b></summary>

```bash
flatpak install flathub com.spotify.Client
```

Log out and back in.
</details>

<details><summary><b>SteamVR asks for superuser access</b></summary>

Run `edx-steamvr-fix` (again after every SteamVR update).
</details>

<details><summary><b>Wrong keyboard layout</b></summary>

System Settings → Keyboard → Layouts. For the console: `sudo localectl set-keymap uk`.
</details>

## Still stuck?

[Open an issue](https://github.com/Edx-X11/E_DX-s-Arch-install-Script/issues) and attach `/var/log/edx-install.log` and `/etc/edx/hardware.txt`.
