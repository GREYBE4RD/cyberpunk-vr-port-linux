# Configuration and performance notes

**Guide document version:** 1.1 (29 November 2026)

This page records my working **Cyberpunk VR Port 0.2.5.9** installation on Arch Linux/Sway, AMD RX 9070 XT, Steam Frame, SteamVR Stable and GE-Proton11-14. These are my settings, not a universal performance preset.

## Game graphics

I verified the original values from Cyberpunk's **active** `UserSettings.json` and later changed several settings. I subsequently selected FSR 4 Quality in-game; that last selection has not been rechecked in the file:

| Game setting | Value | Status |
| --- | --- | --- |
| ResolutionScaling | FSR4 | Tested |
| FSR4 | Quality | Final in-game selection; earlier file inspection showed Balanced |
| FSR4_FrameGeneration | False | Verified at time of inspection |
| FrameGeneration | Off | Changed and confirmed |
| FSR3_FrameGeneration | False | Changed and confirmed |
| TextureQuality | High | Changed and confirmed |
| LODPreset | High | Changed and confirmed |
| CrowdDensity | Low | Recorded, not investigated |

I noticed low-detail NPCs at short distances when `LODPreset=Medium`. After changing LOD and texture quality to `High`, the game ran well. I did not isolate which setting caused the improvement.

The Proton-prefix file in the tested setup was:

```text
/mnt/linflux2/SteamLibrary/steamapps/compatdata/1091500/pfx/drive_c/users/steamuser/AppData/Local/CD Projekt Red/Cyberpunk 2077/UserSettings.json
```

Cyberpunk stores `LODPreset` and `TextureQuality` as both a text value and an index. `High` is index `2` in the inspected version. Prefer the game's own settings UI. If editing JSON by hand, close the game first and back up the file.

## VR Port settings

File: `<game>/cyberpunkvrport/config/vrport.ini`

Settings recorded during my last inspection:

```ini
xr_force_fov=0.000
xr_stereo_scale=0.970
xr_world_scale=0.900
xr_ipd_scale=1.000
xr_asym_projection=1
xr_engine_stereo=1
```

I changed stereo scale to `0.970` and world scale to `0.900` manually to see whether they corrected the eye-alignment problem. **Neither is a recommended default or a confirmed fix.** I also considered testing IPD scale at `0.980`, but have not recorded a test result. The mod's default scale values were `1.000`.

Other observed mod settings:

```ini
xr_fix_lod=1
xr_framegen=0
xr_framegen_overlay=0
xr_framegen_pace=1
xr_framegen_backend=5
xr_framegen_quality=2
xr_framegen_flow_scale=50
```

**My current selection is VR Port FSR 3 extrapolation, paired with FSR 4 Quality upscaling.** An earlier log contained `[fsr3] mode extrapolation` and some refused frame-generation cycles. The INI then contained `xr_framegen=0`. I have not rechecked that key since selecting extrapolation or independently measured generated-frame output. These older values are retained as diagnostic history, not as my current frame-generation preset.

The **game's** frame generation should remain **off**, as explicitly required by the upstream mod. Enable and configure the VR mod's frame generation only through its own settings once operation can be measured.

## Steam and VR runtime

The tested setup used:

- **SteamVR Stable**. A SteamVR Beta build caused severe judder, including in Half-Life: Alyx; reverting to Stable resolved that separate SteamVR-wide problem.
- SteamVR launch options: `env -u WAYLAND_DISPLAY SDL_VIDEODRIVER=x11 %command%`.
- **GE-Proton11-14** for Cyberpunk.
- FSR 4 Quality selected in the game's graphics settings. The documented launch commands omit the separate FSR 4 upgrade variable; I have not verified its removal in a new run.
- Gamescope as an optional desktop compositor wrapper. Performance was good with and without Gamescope. On my Sway setup, Gamescope was useful because the game's regular settings menus were difficult to use without it.

Check CPU and GPU frame times in a VR overlay rather than relying only on desktop FPS, total CPU utilisation or GPU utilisation. An application's render thread can be a bottleneck even when overall CPU utilisation is low.

## Stereo comfort (unresolved)

My headset was comfortable in the SteamVR dashboard, while Cyberpunk caused a slight cross-eyed feeling and eye strain. This suggests a game-specific stereo problem, **but does not prove an IPD calculation defect**. I have not confirmed a fix through `xr_ipd_scale`, `xr_stereo_scale`, `xr_world_scale` or `xr_asym_projection`.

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
