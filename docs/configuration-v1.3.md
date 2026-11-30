# Configuration and performance notes

**Guide document version:** 1.3 (30 November 2026)

This page records my current working **Cyberpunk VR Port 0.2.6** installation on Arch Linux/Sway, AMD RX 9070 XT, Steam Frame Beta, SteamVR Beta and GE-Proton11-14. It works better for me than v0.2.5.9. These are my settings, not a universal performance preset.

## Game graphics

In v0.2.6, I use **mostly Medium graphics settings with a few on High**, FSR 4 upscaling, and **VR Port FSR 3 extrapolation frame generation**. Earlier, I selected FSR 4 Quality, but I have not rechecked the exact current FSR 4 mode or the precise Medium/High settings in `UserSettings.json`.

The following table records settings that I checked **before these latest changes**, not an exact export of my present v0.2.6 preset:

| Game setting | Value | Status |
| --- | --- | --- |
| ResolutionScaling | FSR4 | Tested |
| FSR4 | Quality | Previously selected; exact current v0.2.6 value not rechecked |
| FSR4_FrameGeneration | False | Verified at time of inspection |
| FrameGeneration | Off | Changed and confirmed |
| FSR3_FrameGeneration | False | Changed and confirmed |
| TextureQuality | High | Previously confirmed; current v0.2.6 value unknown |
| LODPreset | High | Previously confirmed; current v0.2.6 value unknown |
| CrowdDensity | Low | Previously recorded; current value unknown |

I noticed low-detail NPCs at short distances when `LODPreset=Medium`. After changing LOD and texture quality to `High`, the game ran well. I did not isolate which setting caused the improvement.

The Proton-prefix file in the tested setup was:

```text
/mnt/linflux2/SteamLibrary/steamapps/compatdata/1091500/pfx/drive_c/users/steamuser/AppData/Local/CD Projekt Red/Cyberpunk 2077/UserSettings.json
```

Cyberpunk stores `LODPreset` and `TextureQuality` as both a text value and an index. `High` is index `2` in the inspected version. Prefer the game's own settings UI. If editing JSON by hand, close the game first and back up the file.

## VR Port settings

File: `<game>/cyberpunkvrport/config/vrport.ini`

Settings recorded during my earlier v0.2.5.9 inspection; I have not rechecked them on v0.2.6:

```ini
xr_force_fov=0.000
xr_stereo_scale=0.970
xr_world_scale=0.900
xr_ipd_scale=1.000
xr_asym_projection=1
xr_engine_stereo=1
```

I changed stereo scale to `0.970` and world scale to `0.900` manually to see whether they corrected the eye-alignment problem. **Neither is a recommended default or a confirmed fix.** I also considered testing IPD scale at `0.980`, but have not recorded a test result. The mod's default scale values were `1.000`.

Other settings observed in the earlier v0.2.5.9 file, **not** a recommended v0.2.6 preset:

```ini
xr_fix_lod=1
xr_framegen=0
xr_framegen_overlay=0
xr_framegen_pace=1
xr_framegen_backend=5
xr_framegen_quality=2
xr_framegen_flow_scale=50
```

**My current v0.2.6 setup has VR Port FSR 3 extrapolation frame generation enabled and FSR 4 upscaling enabled.** I had previously selected FSR 4 Quality; the precise current mode has not been rechecked. An older v0.2.5.9 log contained `[fsr3] mode extrapolation` and some refused frame-generation cycles, and the INI then had `xr_framegen=0`. These older keys are historical, **not** an indication that frame generation is disabled in my current v0.2.6 setup. Actual synthetic-frame output has not been separately measured.

The **game's** frame generation should remain **off**, as explicitly required by the upstream mod. Enable and configure the VR mod's frame generation only through its own settings once operation can be measured.

## Steam and VR runtime

The tested setup used:

- **SteamVR Beta** and **Steam Frame Beta** are my current working branches with VR Port v0.2.6. I have not recorded their exact build numbers.
- **Historical problem:** An earlier SteamVR Beta build caused severe judder, including in Half-Life: Alyx. Switching to Stable resolved the problem at that time. This earlier regression does **not** describe my current working Beta setup.
- SteamVR launch options: `env -u WAYLAND_DISPLAY SDL_VIDEODRIVER=x11 %command%`.
- **GE-Proton11-14** for Cyberpunk.
- FSR 4 enabled, with Quality previously selected. v0.2.6 worked without the separate `PROTON_FSR4_UPGRADE=1` launch variable.
- Gamescope at **1280×720 windowed** (`gamescope -W 1280 -H 720 --`), with the game's regular menus usable under Sway. This sizes the desktop window, not the headset image.

Check CPU and GPU frame times in a VR overlay rather than relying only on desktop FPS, total CPU utilisation or GPU utilisation. An application's render thread can be a bottleneck even when overall CPU utilisation is low.

## Stereo comfort (not retested after the upgrade)

My headset was comfortable in the SteamVR dashboard, while the earlier VR Port build caused a slight cross-eyed feeling and eye strain. I have not reported a follow-up comparison on v0.2.6, so the issue's current status is unknown. The earlier symptoms suggested a game-specific stereo problem, **not proof of an IPD calculation defect**.

Suggested diagnostic order:

1. Stop if vision becomes strained. Confirm other SteamVR content still looks normal.
2. Record and back up current VR Port settings.
3. Return manual scale experiments to defaults **one at a time**, comparing the same scene.
4. If needed, test a *small* IPD-scale adjustment, with a rollback after each test. Do not change several projection variables together.
5. Collect version, headset, render path and logs before filing an [upstream issue](https://github.com/dariulone/cyberpunk-vr-port/issues).

## Upstream game requirements

The mod's README says these game features must be disabled for VR:

- Built-in frame generation of any type.
- Lens Flare, Chromatic Aberration, Film Grain, Motion Blur, Depth of Field and Vignette.
- Dynamic Resolution Scaling.
- VSync, Maximum FPS, HDR and vendor low-latency modes.

See [official requirements](https://github.com/dariulone/cyberpunk-vr-port#game-settings-that-must-be-off-in-vr) because these can change between releases.
