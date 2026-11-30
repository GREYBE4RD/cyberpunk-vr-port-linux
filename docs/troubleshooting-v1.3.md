# Troubleshooting and known issues

**Guide document version:** 1.3 (30 November 2026)

These notes come from my Linux setup, currently working well with **v0.2.6**. I distinguish between problems I observed in earlier versions, problems I resolved and possible causes I could not confirm.

## Game launches flat instead of VR

**Observed:** Earlier versions sometimes opened as a normal monitor game.

Check the loader corresponding to your mod version:

| VR Port | Loader | Proton override |
| --- | --- | --- |
| 0.2.5.x | `bin/x64/powrprof.dll` | `powrprof=n,b` |
| 0.2.6 | `bin/x64/XINPUT9_1_0.dll` | `xinput9_1_0=n,b` |

For 0.2.6, upstream explicitly requires `WINEDLLOVERRIDES="xinput9_1_0=n,b"` under Proton/Wine. Check the game-folder ZIP extraction and make sure SteamVR has started.

The developer says an earlier `powrprof.dll` can remain when upgrading to 0.2.6. Do not remove a file merely because it is from an older release without first checking current upstream instructions.

**Note:** An OpenXR session being created does not prove stereo rendering is working.

## Game freezes after loading a save

**Observed on 0.2.5.9:** The VR lobby loaded and the mod logged `Stereo.VRCAM gameplay ready`, but entering a save could freeze. The logged XR session state also changed during this sequence. Process inspection and debugger attachment did **not** establish a root cause.

The issue stopped occurring and I reached playable VR using GE-Proton11-14, but I did **not isolate the exact cause**.

Check one variable at a time:

1. Confirm the installed game/mod version and Proton selection.
2. Try a clean run without the Steam Overlay as an **unproven diagnostic**, not a documented fix.
3. Record the mod log and whether the freeze happens before or after entering gameplay.
4. Compare with the known working baseline before changing stereo rendering.

Avoid assuming that every `xrEndFrame` failure or session transition explains a freeze.

## Giant flat display, mono rendering or invalid pose

**Observed on 0.2.5.9:** A huge virtual flatscreen appeared. Log output repeatedly contained:

```text
OpenXRManager: xrEndFrame mono submit failed (res=-39)
```

The return value corresponds to `XR_ERROR_POSE_INVALID` in OpenXR. It shows that at least those submitted poses were invalid; it does not by itself identify why.

Settings `xr_hud_panel=0` and `xr_engine_stereo=0` were tried during diagnosis. Neither is established as the solution. **Do not present disabling engine stereo as a required Linux workaround.** The later working configuration reported `xr_engine_stereo=1`.

## Black flickering or slideshow in headset

**Observed on v0.2.45:** The monitor could report roughly 72 FPS while the headset showed severe black flickering and intermittent frames. A similar report from another GPU/platform was filed in [upstream issue #243](https://github.com/dariulone/cyberpunk-vr-port/issues/243).

A previous **SteamVR Beta** build caused judder even in Half-Life: Alyx. Switching to **SteamVR Stable** resolved that problem at the time. My current working v0.2.6 setup uses **SteamVR Beta and Steam Frame Beta**; this older Beta regression should not be treated as a problem with all Beta builds.

**Do not infer headset performance from monitor FPS.** Measure application and compositor frame times in the headset where possible.

## NPCs become low detail too close to the player

**Observed:** The active game file had `LODPreset=Medium` and `TextureQuality=Medium` while the mod already had `xr_fix_lod=1`. I changed both settings to High and verified the file. The game then performed well, although I did not isolate the cause. My newer v0.2.6 setup uses mostly Medium settings and a few High settings; I have not recorded which individual settings are High.

Try the game's Level of Detail **High** setting first. Texture Quality **High** can improve textures but consumes additional VRAM. Check results before attributing the issue to a broken VR Port LOD patch.

## Slight cross-eyed feeling or eye strain

**Not yet rechecked on v0.2.6:** With an earlier version, the SteamVR dashboard was comfortable, but the game caused mild eye strain and a need to converge the eyes. The earlier mod configuration included:

```ini
xr_asym_projection=1
xr_engine_stereo=1
xr_ipd_scale=1.000
xr_stereo_scale=0.970
xr_world_scale=0.900
```

I manually changed the last two values while investigating the problem. They did not resolve it. A later 2% IPD-scale reduction was **considered but not confirmed effective**.

First compare against another known-good VR title and record the current mod settings. Do not make large or simultaneous adjustments to IPD, world scale or projection. Stop playing if it causes eye strain. If repeatable on current releases, file an upstream issue with the OpenXR runtime, headset, settings and log.

## Frame generation appears configured but does not generate frames

**Observed on an earlier v0.2.5.9 configuration:** The log showed `[fsr3] mode extrapolation` and some refused cycles, while `xr_framegen=0` was present in the inspected INI. I could not confirm from that older log that generated frames were working.

The base game's FSR 3 frame generation was initially enabled. I disabled it with `FrameGeneration=Off` and `FSR3_FrameGeneration=False`, consistent with upstream requirements. On v0.2.6, I have **VR Port FSR 3 extrapolation enabled** with **FSR 4 upscaling enabled** (Quality was my previous preset). It works well, although I have not separately measured synthetic-frame output.

Do not enable both the game's built-in frame generation and the VR Port's frame generation. Check the VR mod's own overlay and log to establish what is actually active.

## Getting logs

The upstream log is in `<game>/cyberpunkvrport/log/cyberpunkvrport.log`. On the tested installation:

```bash
GAME="/mnt/linflux2/SteamLibrary/steamapps/common/Cyberpunk 2077"; tail -n 120 "$GAME/cyberpunkvrport/log/cyberpunkvrport.log" 2>&1 | tee >(wl-copy)
```

The `tee >(wl-copy)` part copies the output to the Wayland clipboard if `wl-clipboard` is installed. Otherwise omit that suffix.

The launcher offers a **DEBUG** switch for detailed logs. Enable it only for a targeted reproduction; logs may be much larger.

Report problems in the [upstream issues tracker](https://github.com/dariulone/cyberpunk-vr-port/issues), with exact game/mod/Proton/SteamVR versions, GPU/driver, headset, launch options, steps to reproduce and relevant logs.
