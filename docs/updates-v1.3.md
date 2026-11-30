# Upgrading and rollback

**Guide document version:** 1.3 (30 November 2026)

**Cyberpunk VR Port 0.2.6 is my current confirmed working build on Linux with SteamVR Beta and Steam Frame Beta.** I upgraded from 0.2.5.9 with my existing mod configuration preserved, and it works very well. I have not recorded exact Beta build numbers.

## Upgrade checklist: 0.2.5.9 to 0.2.6

1. Close Cyberpunk. Record the currently working Steam launch options, SteamVR channel and Proton version.
2. Back up the mod folder, its INI and the old loader before extracting anything. Back up saves separately as appropriate.
3. Download the archive from [official v0.2.6](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.2.6).
4. Extract the ZIP over the **game root**, containing `bin/` and `archive/`.
5. Change the Proton DLL override to include `xinput9_1_0=n,b` for the new loader.
6. Start SteamVR and test the launcher, game loading, stereo, hand tracking and performance. My tested setup uses **SteamVR Beta** with **Steam Frame Beta**.
7. After verifying gameplay and performance, keep the previous backup in case a regression appears. This upgrade was successful on my setup.

### Back up the existing mod

Set `GAME` to your actual Cyberpunk installation. Use a **new backup version number** if an archive already exists.

```bash
GAME="/path/to/Cyberpunk 2077"; mkdir -p "$HOME/vrmod-backups"; tar -czf "$HOME/vrmod-backups/cyberpunkvrport-backup-v1.0.tar.gz" -C "$GAME" cyberpunkvrport bin/x64/powrprof.dll
```

The command above targets the **0.2.5.9 installation**, where `powrprof.dll` exists. Keep this archive outside the game directory. Verify its contents before changing files:

```bash
tar -tzf "$HOME/vrmod-backups/cyberpunkvrport-backup-v1.0.tar.gz" | head -n 30
```

Also back up the game's active settings file from the relevant Steam library's `steamapps/compatdata/1091500/pfx/drive_c/users/steamuser/AppData/Local/CD Projekt Red/Cyberpunk 2077/UserSettings.json`. This is separate from the VR Port INI.

### Install v0.2.6

```bash
GAME="/path/to/Cyberpunk 2077"; ZIP="/path/to/CyberpunkVRPort-0.2.6.zip"; unzip -o "$ZIP" -d "$GAME" -x 'cyberpunkvrport/config/*'
```

The `-x 'cyberpunkvrport/config/*'` exclusion preserves existing mod configuration files during an upgrade. It is not needed for a clean installation where no configuration exists.

Check the new loader exists:

```bash
GAME="/path/to/Cyberpunk 2077"; test -f "$GAME/bin/x64/XINPUT9_1_0.dll" && echo "v0.2.6 loader found"
```

Use the new loader in Steam launch options:

```text
WINEDLLOVERRIDES="xinput9_1_0=n,b;msvcp140,msvcp140_1,vcruntime140,vcruntime140_1,concrt140=b" gamemoderun gamescope -W 1280 -H 720 -- %command% --launcher-skip -skipStartScreen
```

The Microsoft runtime overrides come from my working setup, but are not a universal requirement. The FSR 4 upgrade variable is omitted because Cyberpunk already offers FSR 4 and the VR mod does not require the variable. My v0.2.6 setup worked with the new launch command. The **required change for v0.2.6** is the `xinput9_1_0` DLL override. Upstream says the old `powrprof.dll` can remain installed.

### Why update?

The developer reports in v0.2.6:

- A new loader that starts on the first launch after install/update.
- Ahead-of-time shader variants and a persistent compiled-pipeline cache.
- A fix for periodic frame-generation freezes after dropped pairs.
- Approximately **17–20% lower render CPU time** for engine single-pass stereo in the developer's measurements.
- More effective GPU-saving features under engine stereo.

These are **upstream release claims**, not Linux benchmark results. I observed improved performance after upgrading, but also switched to a 1280×720 windowed Gamescope presentation, so I cannot attribute the entire improvement to the mod alone. The release notes **do not list a confirmed fix** for the IPD/eye-strain issue, which I have not specifically retested.

Source: [v0.2.6 release notes](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.2.6).

## Roll back if the update fails

Do **not** simply unpack a backup over a newer version and assume it removes added files. The new `XINPUT9_1_0.dll` may remain after an over-the-top restore.

For rollback from 0.2.6 to 0.2.5.9:

1. Close Cyberpunk.
2. Preserve the new version's logs and updated settings separately if needed.
3. Remove only the **new v0.2.6 loader** `bin/x64/XINPUT9_1_0.dll` after confirming that it belongs to this mod and not another mod.
4. Restore the backed-up `cyberpunkvrport/` folder and `powrprof.dll`. Ensure you are not mixing new and old mod files.
5. Restore the **old** `powrprof=n,b` Steam launch option.
6. Launch and confirm that the old working version is restored.

A safer alternative is to restore a **complete game-folder snapshot** made before upgrading, if available. Do not delete shared files from other mods.

## Future releases

Before updating this guide, check the [upstream release notes](https://github.com/dariulone/cyberpunk-vr-port/releases) for changes to DLL loading, file layout, mod dependencies and configuration keys. Label each release as **untested**, **tested** or **known broken** on Linux. Keep benchmark comparisons at the same headset refresh rate, in-game location and graphical settings.
