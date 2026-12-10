# Options

Every setting can be changed by putting it in front of the command:

```bash
INSTALL_VR=0 MIRROR_COUNTRY=DE ./archv3.sh
```

## Settings

| Variable | Default | What it does |
|---|---|---|
| `DISK` | *ask* | Disk to install to, e.g. `/dev/nvme0n1`. **It is erased.** |
| `USERNAME` | `edx` | Your user (you're also asked) |
| `HOSTNAME_OVERRIDE` | `gr0m` | Computer name (you're also asked) |
| `TIMEZONE` | `Europe/London` | Any name from `/usr/share/zoneinfo`, e.g. `America/New_York` |
| `LOCALE` | `en_GB.UTF-8` | System language |
| `KEYMAP` | `uk` | Console keyboard layout |
| `XKB_LAYOUT` | `gb` | Desktop keyboard layout, e.g. `us`, `de` |
| `MIRROR_COUNTRY` | `GB` | Country for the fastest download mirrors |
| `BOOT_NAME` | `Redacted Linux` | Name shown in the GRUB boot menu |
| `GPU_DRIVER` | `auto` | Force a driver: `nvidia`, `nvidia-legacy`, `amd`, `intel`, `nouveau`, `none` |

## What to install

All default to `1` (on). Set to `0` to skip.

| Variable | Installs |
|---|---|
| `INSTALL_GAMING` | Steam, Gamemode, MangoHud, Gamescope, ProtonUp-Qt |
| `INSTALL_VRC` | ALCOM, Unity Hub, VRCX |
| `INSTALL_VR` | xr-hardware, Envision, WiVRn, `edx-steamvr-fix` |
| `INSTALL_RICE` | The [[Blood Moon Rice]] |
| `INSTALL_GROMFETCH` | [gromfetch](https://github.com/Edx-X11/Gromfetch) |
| `INSTALL_WEATHER` | E_DX weather checker |

## Examples

```bash
# US user, no VR, no VRChat tools
XKB_LAYOUT=us KEYMAP=us TIMEZONE=America/Chicago LOCALE=en_US.UTF-8 MIRROR_COUNTRY=US \
  INSTALL_VR=0 INSTALL_VRC=0 ./archv3.sh

# Plain desktop: no gaming, VR or rice
INSTALL_GAMING=0 INSTALL_VR=0 INSTALL_VRC=0 INSTALL_RICE=0 ./archv3.sh

# Hardware detection got it wrong: force the AMD driver
GPU_DRIVER=amd ./archv3.sh
```
