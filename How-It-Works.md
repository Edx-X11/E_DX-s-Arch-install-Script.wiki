# How It Works

A tour of `archv3.sh` for anyone who wants to change it.

## Stages

1. **Preflight:** root, UEFI and internet checks, then makes sure `rice/` and `tools/` are present (downloads the repo if not)
2. **Hardware detection:** fills `GPU_DRIVER`, `HYBRID`, `IS_LAPTOP`, `AUDIO_*`, plus `HW_PKGS` / `HW_AUR` package lists (see [[Hardware Detection]])
3. **Questions:** disk, user, hostname, passwords, final confirmation
4. **Disk:** GPT with a 1 GiB EFI partition (FAT32, `/boot/efi`) and the rest as Btrfs, with subvolumes `@` `/`, `@home`, `@log`, `@pkg` (pacman cache) and `@snapshots`, mounted `noatime,compress=zstd:1`
5. **Base system:** reflector picks mirrors, multilib is enabled, `pacstrap` installs the base and both kernels
6. **Setup inside the new system:** settings are written to `/root/edx/edx.env` and a second script, `/root/edx/chroot.sh`, runs inside `arch-chroot`:
   - locale, time, hostname, keyboard
   - packages (with a fallback that skips anything renamed upstream)
   - GPU driver setup, audio tweaks, initramfs
   - GRUB (plus a fallback copy at the standard EFI path)
   - user, sudo, zram, services, Snapper
   - AUR helper (paru, falling back to yay), AUR packages one at a time
   - ALCOM fallback, Spotify Flatpak, gromfetch, weather checker
   - shell config, rice files and the first-login autostart
7. **Passwords:** piped into `chpasswd`, even if stage 6 failed, so you can still log in and fix things
8. **Finish:** copy the log, show warnings, reboot

## Error handling

- The main script uses `set -Eeuo pipefail`: anything essential that fails stops the install with the line number.
- Optional steps are wrapped: they log to `/var/log/edx-install-warnings.log` and carry on.
- If stage 6 fails, `/root/edx/` is kept so `chroot.sh` can be re-run.

## Repo layout

```
archv3.sh                 the installer
tools/install-weather.sh  weather checker installer
tools/steamvr-fix.sh      installed as edx-steamvr-fix
rice/                     Blood Moon look-and-feel, colours, wallpaper, kitty, starship, edx-apply-rice
iso/build-iso.sh          custom ISO builder
.gitattributes            keeps Linux (LF) line endings
```

## Contributing

Pull requests are welcome. Keep scripts LF (the `.gitattributes` handles it), run `bash -n archv3.sh` before committing, and test in a UEFI VM.
