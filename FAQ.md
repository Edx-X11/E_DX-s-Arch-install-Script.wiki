# FAQ

**Will it wipe my Windows install?**
It erases the **whole disk you pick**. Dual-booting on one disk isn't supported. Install to a separate drive, and choose which to boot from your firmware's boot menu.

**Does it work without NVIDIA?**
Yes. AMD and Intel graphics are detected and get Mesa and Vulkan drivers.

**My NVIDIA card is old. Will it work?**
GTX 10 and 900 cards get the 580xx driver from the AUR. GTX 700 and older get the open-source driver, which is fine for the desktop but not for VR. See [[Hardware Detection]].

**Do I need the rice?**
No: `INSTALL_RICE=0 ./archv3.sh`. You get stock Plasma.

**Can I re-run it on an installed system?**
No. It's a fresh-install script and it erases the disk. To re-apply just the look, use `edx-apply-rice`.

**Why Btrfs?**
Snapshots. If an update breaks something, you boot yesterday's system from the GRUB menu.

**Why no swap partition?**
zram (compressed swap in RAM) is faster and needs no disk space. It's up to half your RAM, max 8 GB.

**Is my password stored anywhere?**
No. It's piped straight into `chpasswd` and never written to a file or the log.

**Where's the log?**
`/var/log/edx-install.log`, plus `/var/log/edx-install-warnings.log` for anything optional that failed.

**What was wrong with v2?**
It had Windows line endings, so bash couldn't run it. Its `passwd` call swallowed the rest of the setup, and it never enabled networking or a login screen. It also only worked on `/dev/sda`.

**Can I use it on another distro?**
No. It's Arch-only (pacman, pacstrap, archiso).
