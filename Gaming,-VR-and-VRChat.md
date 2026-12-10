# Gaming, VR and VRChat

## Steam and games

Installed: **Steam**, **Gamemode**, **MangoHud**, **Gamescope** and **ProtonUp-Qt**.

- **Windows games:** Steam → Settings → Compatibility → *Enable Steam Play for all other titles*
- **GE-Proton** (often fixes games and VRChat video players): open **ProtonUp-Qt**, add the latest GE-Proton, restart Steam
- **Performance overlay:** add `mangohud %command%` to a game's launch options
- **Gamemode:** add `gamemoderun %command%`
- **Hybrid laptops:** add `prime-run %command%` so the game uses the NVIDIA card

## VRChat

VRChat runs through Proton.

1. Install VRChat from Steam
2. VRChat → Properties → Compatibility → tick *Force the use of a specific compatibility tool* → choose a recent **GE-Proton** (or Proton Experimental)
3. Start it once on desktop to check it works before trying VR

## Making VRChat content (ALCOM + Unity)

- **ALCOM** is a fast, open-source replacement for the VRChat Creator Companion. It's in your app menu, or at `/opt/alcom` if the AUR build failed and the installer fell back to the official AppImage.
- **Unity Hub** is installed. Install the Unity version VRChat currently requires (ALCOM shows it when you create a project) from Unity Hub, then point ALCOM at it.
- **VRCX** keeps track of friends, worlds and instances.

## VR with an HTC VIVE

There's no HTC-made VR software for Linux, so the installer sets up the Linux options:

| Headset | Use |
|---|---|
| Vive, Vive Pro, Vive Pro 2 (base stations) | **SteamVR**, or **Monado** through Envision |
| Vive Focus 3, XR Elite, Focus Vision (standalone) | **WiVRn** (wireless) |
| Valve Index, Bigscreen Beyond | SteamVR or Monado |

### SteamVR

1. Install SteamVR in Steam (or run `steam steam://install/250820`)
2. In a terminal:
   ```bash
   edx-steamvr-fix
   ```
   This lets SteamVR raise its own priority, which fixes the *"SteamVR requires superuser access"* prompt and stutter. **Run it again after each SteamVR update.**
3. Plug the headset into the **NVIDIA card** and start SteamVR

### Monado with Envision

**Envision** (app menu) builds and runs **Monado**, an open-source VR runtime that's often smoother than SteamVR on Linux. Pick the profile for your headset, click *Build*, then *Start*. It also sets up **xrizer**, so SteamVR games run on Monado.

### WiVRn (wireless)

1. Run `wivrn-server` on the PC (or start it from the app menu)
2. Install the WiVRn app on the headset
3. Connect from the headset (same network; 5 GHz or Wi-Fi 6 strongly recommended)

## Audio in VR

With a headset plugged in, the installer stops PipeWire putting audio devices to sleep, which avoids a silent or popping headset. See [[Hardware Detection]].
