# Cyberpunk VR Port on Linux

A community installation and troubleshooting guide for running [Cyberpunk VR Port](https://github.com/dariulone/cyberpunk-vr-port) with Steam, Proton and SteamVR on Linux.

**Guide version:** 1.3 (30 November 2026)

> This is an independent community guide, not a fork or modified build of Cyberpunk VR Port. The original mod is developed by [dariulone and contributors](https://github.com/dariulone/cyberpunk-vr-port). Use the [official releases](https://github.com/dariulone/cyberpunk-vr-port/releases). The mod is experimental. Back up your game saves and working configuration.

## Test status

I have tested **Cyberpunk VR Port 0.2.6** successfully on the setup below. It works very well and performs better for me than 0.2.5.9. This is a report from my system, not a compatibility guarantee.

| Component | Tested setup |
| --- | --- |
| Game | Cyberpunk 2077 **2.5**, Steam |
| VR Port | **0.2.6, tested and working**; 0.2.5.9 was the previous working version |
| Linux | Arch Linux, Sway (Wayland) |
| CPU / GPU | Ryzen 7 5800XT / Radeon RX 9070 XT (RADV) |
| Headset | Steam Frame, **Beta** software branch |
| VR runtime | **SteamVR Beta**, OpenXR |
| Proton | **GE-Proton11-14** |
| Upscaling | FSR 4 enabled (Quality was previously selected; current preset not rechecked) |
| Frame generation | VR Port FSR 3 extrapolation enabled; game's built-in FG disabled |
| Graphics quality | Mostly Medium, with selected High settings |
| Display wrapper | Gamescope **1280×720 windowed**, working with the game's menus |

**Previously reported issue:** I experienced slight eye strain and apparent stereo/IPD misalignment in the earlier build, while the SteamVR dashboard remained comfortable. I have not yet confirmed whether v0.2.6 resolves this. Do not continue playing if VR causes eye strain.

## Quick installation

1. Install Cyberpunk 2077 on Steam and launch it **once without the mod**. Reach the main menu, then exit.
2. Install SteamVR, set up your headset/streaming connection and verify a normal SteamVR game works first. My current tested setup uses **SteamVR Beta** and **Steam Frame Beta**. These are update channels; I have not recorded specific build numbers.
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

Only run the extraction command with Cyberpunk closed. **Back up an existing installation before upgrading**. See [updates and rollback](docs/updates-v1.3.md).

### Steam launch options

**v0.2.6 with the XInput loader (tested):**

```text
WINEDLLOVERRIDES="xinput9_1_0=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun %command% --launcher-skip -skipStartScreen
```

**v0.2.5.9 with the older powrprof loader (previous setup):**

```text
WINEDLLOVERRIDES="powrprof=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun %command% --launcher-skip -skipStartScreen
```

The extra Microsoft C/C++ runtime overrides are from my working setup, not universal requirements. I omitted the FSR 4 upgrade environment variable from these commands: the game already offers FSR 4, and the VR mod does not require the variable. The v0.2.6 configuration below ran successfully without that variable. The upstream mod documents `WINEDLLOVERRIDES="xinput9_1_0=n,b" %command%` for v0.2.6. If you use other mods with their own DLL loader, handle their overrides separately.

**Gamescope 1280×720 windowed, tested on Sway with v0.2.6:**

```text
WINEDLLOVERRIDES="xinput9_1_0=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun gamescope -W 1280 -H 720 -- %command% --launcher-skip -skipStartScreen
```

Without Gamescope I couldn't reliably use the game's regular settings menus under Sway. The 1280×720 Gamescope window lets me use them without taking up a whole monitor. The size controls the **desktop window**, not the Steam Frame's per-eye render resolution. Removing Gamescope is possible on other desktops; I have not compared the effect of changing the mod and window mode independently.

**SteamVR Beta launch options on my tested Sway/Wayland system:**

```text
env -u WAYLAND_DISPLAY SDL_VIDEODRIVER=x11 %command%
```

This causes SteamVR to use the X11 route under this setup. It is a tested workaround, not a general requirement for all Wayland systems.

## Required game options

Follow the [upstream installation notes](https://github.com/dariulone/cyberpunk-vr-port#installation). In particular, **disable the game's built-in frame generation**. The VR mod has its own frame-generation system. Also disable the visual post-effects, dynamic resolution scaling, VSync, FPS cap, HDR and low-latency options that the upstream README specifies for VR.

My current **v0.2.6** configuration is:

| Setting | Current report |
| --- | --- |
| Graphics quality | Mostly Medium, with a few High settings |
| Resolution scaling | FSR 4 enabled |
| FSR 4 quality | Quality was selected earlier; not rechecked after the latest changes |
| Cyberpunk built-in frame generation | Disabled in the last verified game settings |
| VR Port frame generation | Enabled, FSR 3 extrapolation mode |

The exact current Medium/High split and synthetic-frame output have not been independently checked. These are the settings that work on my system, not a general preset. See [configuration and tuning](docs/configuration-v1.3.md).

## Other Cyberpunk mods

I installed a **non-REDMOD** mod distributed as a `.archive` file alongside Cyberpunk VR Port 0.2.6, and it worked. For this type of mod, place the `.archive` file in:

```text
<game>/archive/pc/mod/
```

Create the directory if needed. An archive-only mod does not normally need an additional Proton DLL override. Mods that include scripts, `red4ext/`, `r6/` or `bin/` files may require separate frameworks and Proton settings. One working archive mod does **not** establish compatibility for every mod.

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

- [Configuration, graphics and VR settings](docs/configuration-v1.3.md)
- [Troubleshooting and known issues](docs/troubleshooting-v1.3.md)
- [Upgrading, backups and rollback](docs/updates-v1.3.md)

## Scope and sources

This repository provides documentation only. It does not distribute game files, the VR mod's binaries or modified Proton builds.

- [Original Cyberpunk VR Port project](https://github.com/dariulone/cyberpunk-vr-port)
- [Official installation and controls](https://github.com/dariulone/cyberpunk-vr-port#installation)
- [v0.2.5.9 release notes](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.2.5.9)
- [v0.2.6 release notes](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.2.6)

**Guide status:** 0.2.6 works on my Linux setup with SteamVR Beta and Steam Frame Beta. My earlier v0.2.5.9 results remain documented for reference.
