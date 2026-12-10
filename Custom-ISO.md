# Custom ISO

`iso/build-iso.sh` builds your own Arch live ISO with this installer already on it: no `git clone` needed on the target machine.

It starts from the **official Arch live ISO profile** (`archiso`'s *releng*), so you always get the current Arch base. Rebuild whenever you want a newer one.

## Build it

On an existing Arch install:

```bash
git clone https://github.com/Edx-X11/E_DX-s-Arch-install-Script
cd E_DX-s-Arch-install-Script
sudo ./iso/build-iso.sh
```

The ISO ends up in `out/edx-arch-YYYY.MM.DD-x86_64.iso`. Building needs a few GB of free space in `/var/tmp`. Change it with `WORK=/some/other/dir`.

## Use it

Write it to a USB stick like any ISO, boot it, and type:

```bash
edx-install
```

Options work the same way: `INSTALL_VR=0 edx-install`. See [[Options]].

## What's different from the official ISO

- Named **E_DX Arch** (`EDX_ARCH_YYYYMM` label)
- The installer is in `/root/ArchScript`, with an `edx-install` shortcut
- `git`, `jq` and `rsync` added
- A login message telling you to type `edx-install`

Everything else is the stock Arch live environment.
