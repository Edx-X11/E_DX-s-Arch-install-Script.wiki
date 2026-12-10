# Hardware Detection

Before anything is installed, the script looks at your hardware, shows you what it found, and waits for you to confirm. Everything it found is saved to **`/etc/edx/hardware.txt`** on the new system.

## Graphics

The installer reads your GPU's chip name from `lspci` (e.g. `AD107 [GeForce RTX 4060]`, where `AD` means Ada Lovelace) and picks the driver:

| Your card | Chip codes | Driver |
|---|---|---|
| RTX 50 / 40 / 30 / 20, GTX 16 | GB, AD, GA, TU | `nvidia-open-dkms` (Arch's main NVIDIA driver) |
| GTX 10 / 900, Titan V | GP, GM, GV | `nvidia-580xx-dkms` from the AUR (Arch's main driver dropped these) |
| GTX 700 and older | GK, GF | open-source `nouveau` (VR won't be usable) |
| AMD Radeon | | Mesa + RADV Vulkan |
| Intel | | Mesa + ANV Vulkan + media driver |

**NVIDIA extras:** early modesetting (no flicker at boot, needed for Wayland), and the suspend and resume fixes so sleep doesn't lose your desktop.

**Older NVIDIA cards:** the AUR driver is built *before* Steam is installed, because Steam would otherwise pull in the newer driver's libraries and the two clash. If the AUR driver fails to build, you get the open-source driver and a warning, and the install carries on.

### Laptops vs desktops

- **Laptop with CPU graphics + NVIDIA** (Optimus): set up as hybrid. The CPU graphics run the desktop and you launch games or VR on NVIDIA with `prime-run <program>`.
- **Desktop with CPU graphics + NVIDIA:** *not* hybrid. Plug your monitor and headset into the NVIDIA card. The CPU graphics drivers are installed too, but nothing is routed through them.

A battery in `/sys/class/power_supply` is what makes it count as a laptop.

## Audio

| Found | Tweak |
|---|---|
| **Intel Smart Sound** (most laptops since 2019) | Installs `sof-firmware` + UCM profiles. Without them these laptops have no sound at all. |
| **Onboard audio on a desktop** (Realtek etc.) | Turns off codec power-saving, which causes pops and clicks when sound starts |
| **Desktop, or a VR headset plugged in** | Audio devices never go to sleep: no cut-off first second, no silent Vive headset |
| **USB audio interface** (Focusrite, Rode, Shure, Elgato Wave, MOTU, Behringer, Audient, RME, Universal Audio, PreSonus, Schiit, FiiO, Native Instruments...) | Realtime priority (`realtime` group) and a low-latency 48 kHz PipeWire setup, good for VRChat voice and music |
| **GoXLR** | `goxlr-utility` |
| **Anything else** | PipeWire switches between 44.1 and 48 kHz to match what's playing |

USB interfaces are recognised by their USB vendor ID, and only if the device really has an audio function. A Stream Deck or a webcam won't trigger the low-latency profile.

### Where the audio settings live

| File | Purpose |
|---|---|
| `/etc/modprobe.d/edx-audio.conf` | codec power-save off |
| `/etc/wireplumber/wireplumber.conf.d/51-edx-no-suspend.conf` | devices never sleep |
| `/etc/pipewire/pipewire.conf.d/51-edx-lowlatency.conf` | low-latency profile |
| `/etc/pipewire/pipewire.conf.d/50-edx-rate.conf` | 44.1/48 kHz switching |

Delete a file and reboot to undo that tweak.

## CPU

`intel-ucode` or `amd-ucode` (CPU microcode security and bug fixes) is installed to match your CPU.
