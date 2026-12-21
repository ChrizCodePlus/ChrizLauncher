# Installation and import guide

[Home](../README.md) · [Update checks](updates.md) · [Troubleshooting](../TROUBLESHOOTING.md)

## Before installing

Use an x64 system with a graphical desktop, an internet connection for initial downloads and space for both the game and temporary update files. Java requirements vary with Minecraft and the loader. The bundled .NET runtime runs launcher components. It does not replace the Java runtime used by Minecraft.

## Windows

1. Open [Releases](https://github.com/ChrizCodePlus/ChrizLauncher/releases) and choose the intended version.
2. Download and run `ChrizLauncher-Setup.exe`.
3. Complete installation and open the installed shortcut.
4. Check the version under **About**. Close the launcher and test the shortcut again.

Use the managed shortcut when testing updates. A development executable opened from a build folder can follow a different startup path.

| Location | Purpose |
| --- | --- |
| `%APPDATA%\.ChrizLauncher\.app` | Managed application files |
| `%APPDATA%\.ChrizLauncher\.minecraft` | Game data and profile content |

If an earlier build left data under Local AppData, keep that copy until the current profiles and worlds have been checked. The unified layout does not require automatic startup migration.

## Linux x64

Native installation is pending validation. From a terminal in the directory containing the downloaded installer, run the following commands after checking its source.

```sh
chmod +x ./ChrizLauncher-Setup.run
./ChrizLauncher-Setup.run
```

Record the distribution, desktop environment, actual data path and any error when reporting results. A successful cross-build alone cannot establish desktop compatibility.

## Import an installation

1. Close Minecraft and any launcher using the source. Back up important worlds.
2. Open **Settings → Import data**. Check the source folder, especially when a launcher uses a custom game directory.
3. For Launcher R on Windows, a common source is `%APPDATA%\.launcher-remastered\minecraft`. For a standard Minecraft installation, check `%APPDATA%\.minecraft`.
4. Enable **Profiles** for a batch or clear it and choose a single installation. Review the content types before importing.
5. Read the summary, including skipped and pending items. Open **Installations**, check each loader and launch one imported profile before discarding any backup.

**Example.** A Vanilla 1.21.1 profile and a Fabric 1.21.1 profile can coexist. Keep the Fabric libraries with the Fabric installation. If both profiles point to one shared folder, check the actual source configuration before assigning mods.
