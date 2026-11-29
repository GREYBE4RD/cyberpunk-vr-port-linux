# Cyberpunk VR Port on Linux

A community installation and troubleshooting guide for running [Cyberpunk VR Port](https://github.com/dariulone/cyberpunk-vr-port) with Steam, Proton and SteamVR on Linux.

**Guide version:** 1.1 (29 November 2026)

> This is an independent community guide, not a fork or modified build of Cyberpunk VR Port. The original mod is developed by [dariulone and contributors](https://github.com/dariulone/cyberpunk-vr-port). Use the [official releases](https://github.com/dariulone/cyberpunk-vr-port/releases). The mod is experimental. Back up your game saves and working configuration.

## Test status

I reached playable VR with good performance on the setup below. This is a record of my experience, not a compatibility guarantee.

| Component | Tested setup |
| --- | --- |
| Game | Cyberpunk 2077 **2.5**, Steam |
| VR Port | **0.2.5.9**, working; **0.2.6**, documented but **not yet tested** here |
| Linux | Arch Linux, Sway (Wayland) |
| CPU / GPU | Ryzen 7 5800XT / Radeon RX 9070 XT (RADV) |
| Headset | Steam Frame |
| VR runtime | SteamVR **Stable**, OpenXR |
| Proton | **GE-Proton11-14** |
| Upscaling | FSR 4 Quality (in-game setting) |
| Display wrapper | Gamescope optional; known working with and without it |

**Known remaining issue:** Slight eye strain and an apparent stereo/IPD mismatch in Cyberpunk VR Port. The SteamVR dashboard looks comfortable. Changes to scale or IPD have **not** been verified as a fix. Do not keep playing through eye strain.

## Quick installation

1. Install Cyberpunk 2077 on Steam and launch it **once without the mod**. Reach the main menu, then exit.
2. Install SteamVR, set up your headset/streaming connection and verify a normal SteamVR game works first.
3. Select **GE-Proton11-14** for Cyberpunk under Steam → Properties → Compatibility (or test another recent Proton version; only this one is verified here).
4. Download the official mod ZIP from [Cyberpunk VR Port releases](https://github.com/dariulone/cyberpunk-vr-port/releases). **Version 0.2.6 uses a different loader than 0.2.5.9.**
5. In Steam, open Cyberpunk → Properties → Installed Files → Browse to find the game directory. Extract the ZIP **into that directory**, the directory containing `bin/` and `archive/`, not into a nested folder.
6. Configure Steam's launch options as shown below. Start SteamVR first, then launch Cyberpunk. In the mod launcher, select the Steam Frame and an appropriate resolution, then start the game.

**Example installation path from the tested system:**

```text
/path/to/SteamLibrary/steamapps/common/Cyberpunk 2077
```

If extracting using a terminal, substitute your own paths:

```bash
GAME="/path/to/Cyberpunk 2077"; ZIP="/path/to/CyberpunkVRPort-0.2.6.zip"; unzip -o "$ZIP" -d "$GAME"
```

Only run the extraction command with Cyberpunk closed. **Back up an existing installation before upgrading**. See [updates and rollback](docs/updates-v1.1.md).

### Steam launch options

**v0.2.6 and later with the XInput loader:**

```text
WINEDLLOVERRIDES="xinput9_1_0=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun %command% --launcher-skip -skipStartScreen
```

**v0.2.5.9 with the older powrprof loader (tested):**

```text
WINEDLLOVERRIDES="powrprof=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun %command% --launcher-skip -skipStartScreen
```

The extra Microsoft C/C++ runtime overrides are from my working setup, not universal requirements. I omitted the FSR 4 upgrade environment variable from these commands: the game already offers FSR 4, and the VR mod does not require the variable. **I have not separately tested the setup after removing the variable.** The upstream mod documents `WINEDLLOVERRIDES="xinput9_1_0=n,b" %command%` for v0.2.6. If you use other mods with their own DLL loader, handle their overrides separately.

**Optional Gamescope for v0.2.6:**

```text
WINEDLLOVERRIDES="xinput9_1_0=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun gamescope -W 1920 -H 1080 -f -- %command% --launcher-skip -skipStartScreen
```

Without gamescope I was unable to select the regular Cyberpunk menu items, e.g. changing graphical settings. This fixed it for me with my Sway/Wayland setup, may not apply to other DEs. The Gamescope `1920x1080` size is a **desktop window size**, not the Steam Frame's per-eye render resolution. It is optional, not a proven performance fix.

**SteamVR launch options on the tested Sway/Wayland system:**

```text
env -u WAYLAND_DISPLAY SDL_VIDEODRIVER=x11 %command%
```

This causes SteamVR to use the X11 route under this setup. It is a tested workaround, not a general requirement for all Wayland systems.

## Required game options

Follow the [upstream installation notes](https://github.com/dariulone/cyberpunk-vr-port#installation). In particular, **disable the game's built-in frame generation**. The VR mod has its own frame-generation system. Also disable the visual post-effects, dynamic resolution scaling, VSync, FPS cap, HDR and low-latency options that the upstream README specifies for VR.

My graphics configuration, using the latest settings I selected:

| Setting | Recorded value |
| --- | --- |
| Resolution scaling | FSR 4 |
| FSR 4 quality | Quality |
| Game frame generation | Off |
| Game FSR 3 frame generation | False |
| VR Port frame generation | FSR 3 extrapolation (selected in mod) |
| Texture quality | High |
| Level of detail | High |

These are my chosen settings, not a blanket recommendation for every GPU. I selected FSR 4 Quality and VR Port FSR 3 extrapolation after the last graphics-file inspection; actual synthetic-frame output has not been independently measured. Higher texture quality increases VRAM use. See [configuration and tuning](docs/configuration-v1.1.md).

## Where files are stored

| Purpose | Path relative to the game installation |
| --- | --- |
| VR Port settings | `cyberpunkvrport/config/vrport.ini` |
| VR Port log | `cyberpunkvrport/log/cyberpunkvrport.log` |
| v0.2.5.9 loader | `bin/x64/powrprof.dll` |
| v0.2.6 loader | `bin/x64/XINPUT9_1_0.dll` |

For Steam's Cyberpunk app ID `1091500`, the game's own graphics settings are usually inside the selected Steam library's `steamapps/compatdata/1091500/pfx/drive_c/users/steamuser/AppData/Local/CD Projekt Red/Cyberpunk 2077/UserSettings.json`.

The file at `cyberpunkvrport/config/UserSettings.json` is **not necessarily the active graphics settings file**. On the tested installation, the active file was in the Proton prefix.

## Documentation

- [Configuration, graphics and VR settings](docs/configuration-v1.1.md)
- [Troubleshooting and known issues](docs/troubleshooting-v1.1.md)
- [Upgrading, backups and rollback](docs/updates-v1.1.md)

## Scope and sources

This repository provides documentation only. It does not distribute game files, the VR mod's binaries or modified Proton builds.

- [Original Cyberpunk VR Port project](https://github.com/dariulone/cyberpunk-vr-port)
- [Official installation and controls](https://github.com/dariulone/cyberpunk-vr-port#installation)
- [v0.2.5.9 release notes](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.2.5.9)
- [v0.2.6 release notes](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.2.6)

**Guide status:** 0.2.5.9 is the last mod version I confirmed working on this system. I will update the baseline after testing a newer version on Linux.
