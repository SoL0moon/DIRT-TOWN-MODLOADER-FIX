<h1 align="center">DIRT TOWN MODLOADER FIX 1.0</h1>

<h2 align="center"><a href="https://github.com/SoL0moon/DIRT-TOWN-MODLOADER-FIX/releases/latest/download/ModloaderFix-1.0-installer.zip"><b>&gt;&gt;&gt; CLICK HERE TO DOWNLOAD THE MODLOADER FIX INSTALLER &lt;&lt;&lt;</b></a></h2>

<p align="center"><sub>(the download starts right away - unpack the zip, double-click <b>CLICK HERE TO INSTALL.bat</b>, type <b>YES</b>, done)</sub></p>

<p align="center"><b>Playing GRAVELGENERATOR? You don't need this separately - the <a href="https://github.com/SoL0moon/GRAVELGENERATOR/releases/latest/download/GRAVELGENERATOR-1.6.0-installer.zip">GRAVELGENERATOR installer</a> already includes the fix.</b></p>

> **Unofficial Modloader Fix 1.0** (Dirt Town Mod Loader 4.0.6 for game build `8bc760ee0dcf`). All credit to veilednet (original author) and Fabinext (8bc760ee0dcf port, [PR #10](https://github.com/veilednet/DirtTownModLoader/pull/10)). It adds public build `8bc760ee0dcf` (Steam 27535554) plus a ground height fix for that build. It will be obsolete once the official release supports `8bc760ee0dcf`. Official loader: https://github.com/veilednet/DirtTownModLoader · This fix: https://github.com/SoL0moon/DIRT-TOWN-MODLOADER-FIX

## Install Modloader Fix 1.0 in 3 steps

1. Download **[ModloaderFix-1.0-installer.zip](https://github.com/SoL0moon/DIRT-TOWN-MODLOADER-FIX/releases/latest/download/ModloaderFix-1.0-installer.zip)** and unpack it (right-click > Extract All).
2. Close Dirt Town, then double-click **CLICK HERE TO INSTALL.bat** and type YES.
3. Start the game. Done – your mods load on the December 20 update (game build `8bc760ee0dcf`).

Your old `version.dll` is kept as `version.dll.bak`. To undo: delete `version.dll` and rename `version.dll.bak` back to `version.dll`. Windows says "Windows protected your PC"? Click **More info > Run anyway**.

Everything below is the original Mod Loader documentation (for mod authors and builders; the SDK is in `sdk/`, `examples/` and `docs/` of this repo).

---

# Dirt Town Mod Loader (original documentation)

**4.0.6** for Windows x64 supports staging3 `6b14b4017d86` (Steam 27489676), public `25c710534b58` (Steam 27366926) and staging2 `3c3449b46d64` (Steam 27345207). The loader handles file replacements, text edits, packaged sites and native plugins. Check [game builds](docs/GAME_VERSIONS.md) for older versions and plugin compatibility.

**Making a machine?** Start with Dirt Town's [own mod format](docs/OFFICIAL_MODS.md). The game loads the machine, runs its standard Luau scripts and lists it at the station. Use the game's MODS page, Reload and Workshop for native content. None of those features requires this DLL.

| What you're doing | What to use |
| --- | --- |
| Adding a vehicle, implement, cab script or other supported machine feature | The game's tools and MODS folder |
| Replacing a picture, editing a stock machine or combining prop entries | [Data mod](docs/QUICKSTART.md) |
| Shipping a site with its assets | [Site package](docs/MAKING_MODS.md) |
| Adding in-game behavior that needs native events | [Plugin SDK](docs/CODE_MODS.md) on a supported build |
| Opening a machine menu anywhere | Optional F10 spawner |
| Accessing the world from a trusted script | Optional [extended Luau](docs/LUAU.md) |
| Inspecting a site or rebuilding a plugin while testing | [Modder mode](docs/MODDER_MODE.md) |

## Players

Use the **player ZIP**. Close the game, back up your profiles and existing loader, then copy only `version.dll` next to `dirttown.exe`. Put trusted loader mods in `mods/` beside the executable and restart. Use one ZIP or one folder per mod. Prefix it with `_` to disable it.

Read [installation and rollback](INSTALL.txt) before upgrading. The first launch creates `mod_configs/mod_loader.ini`. F10, extended Luau and developer tools default to off. Existing settings are preserved. [Changes from v3](docs/COMPATIBILITY.md) and [troubleshooting](docs/TROUBLESHOOTING.md) cover older packs.

## Authors

Unpack the **SDK ZIP** in a work folder. [Choose a format](docs/README.md), try an example, then ship only your own mod. Leave the DLL and player settings out of your release. SDK API v5 is unchanged.

## Building the loader from source

Use the repository checkout, Visual Studio with Desktop development with C++ (x64) and Python 3.11+. From the repository root run

```bat
build.bat
tests\run.bat
python -B tools\package.py
```

The build stays under `build/v4/`. Packaging writes separate player and SDK ZIPs to `build/v4/release/`. See [runtime and test notes](docs/HOW_IT_WORKS.md) for additional local checks.

[License](LICENSE)
