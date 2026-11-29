# Configuration and performance notes

**Guide document version:** 1.0 (29 November 2026)

This page records a working **Cyberpunk VR Port 0.2.5.9** installation on Arch Linux/Sway, AMD RX 9070 XT, Steam Frame, SteamVR Stable and GE-Proton11-14. It is not a published preset and does not claim that every setting is optimal.

## Game graphics

The following values were verified by reading Cyberpunk's **active** `UserSettings.json` file and changing the specific options:

| Game setting | Value | Status |
| --- | --- | --- |
| ResolutionScaling | FSR4 | Tested |
| FSR4 | Balanced | Tested |
| FSR4_FrameGeneration | False | Verified at time of inspection |
| FrameGeneration | Off | Changed and confirmed |
| FSR3_FrameGeneration | False | Changed and confirmed |
| TextureQuality | High | Changed and confirmed |
| LODPreset | High | Changed and confirmed |
| CrowdDensity | Low | Recorded, not investigated |

Low-detail NPCs at a short distance were observed when `LODPreset=Medium`. It was then set to `High`, along with texture quality, and the user reported that the setup was working well. This is **not proof** that LOD was the only cause.

The Proton-prefix file in the tested setup was:

```text
/mnt/linflux2/SteamLibrary/steamapps/compatdata/1091500/pfx/drive_c/users/steamuser/AppData/Local/CD Projekt Red/Cyberpunk 2077/UserSettings.json
```

Cyberpunk stores `LODPreset` and `TextureQuality` as both a text value and an index. `High` is index `2` in the inspected version. Prefer the game's own settings UI. If editing JSON by hand, close the game first and back up the file.

## VR Port settings

File: `<game>/cyberpunkvrport/config/vrport.ini`

Settings recorded during the most recent inspection:

```ini
xr_force_fov=0.000
xr_stereo_scale=0.970
xr_world_scale=0.900
xr_ipd_scale=1.000
xr_asym_projection=1
xr_engine_stereo=1
```

The `0.970` stereo scale and `0.900` world scale values were **manual experiments to compensate for perceived depth/eye alignment**. They are **not recommended defaults or a confirmed fix**. IPD scale `0.980` was proposed as a later test, but the test result has not been confirmed. The mod's default scale values were `1.000`.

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

**Frame-generation caveat:** The mod's log recorded `[fsr3] mode extrapolation`, but it also recorded refused frame-generation cycles. Since `xr_framegen=0` was present at inspection, successful generation of synthetic frames **has not been verified**. Do not use a perceived smoothness improvement alone as proof that mod frame generation is active.

The **game's** frame generation should remain **off**, as explicitly required by the upstream mod. Enable and configure the VR mod's frame generation only through its own settings once operation can be measured.

## Steam and VR runtime

The tested setup used:

- **SteamVR Stable**. A SteamVR Beta build caused severe judder, including in Half-Life: Alyx; reverting to Stable resolved that separate SteamVR-wide problem.
- SteamVR launch options: `env -u WAYLAND_DISPLAY SDL_VIDEODRIVER=x11 %command%`.
- **GE-Proton11-14** for Cyberpunk.
- `PROTON_FSR4_UPGRADE=1` with FSR 4 Balanced on RADV.
- Gamescope as an optional desktop compositor wrapper. Good performance was reported both with and without Gamescope.

Check CPU and GPU frame times in a VR overlay rather than relying only on desktop FPS, total CPU utilisation or GPU utilisation. An application's render thread can be a bottleneck even when overall CPU utilisation is low.

## Stereo comfort (unresolved)

The headset was comfortable in the SteamVR dashboard, while Cyberpunk caused a slight cross-eyed feeling and eye strain. This points toward the game's stereo presentation, **but does not prove an IPD calculation defect**. No change to `xr_ipd_scale`, `xr_stereo_scale`, `xr_world_scale` or `xr_asym_projection` has been confirmed to resolve it.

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
