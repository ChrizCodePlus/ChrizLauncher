<p align="center">
  <img src="docs/images/chrizlauncher.png" alt="ChrizLauncher" width="400">
</p>

# ChrizLauncher

A desktop launcher for **Minecraft: Java Edition**. Keep separate game profiles, bring an existing installation over from another launcher, and start the game with the loader and files you chose for that profile.

[Download from GitHub Releases](https://github.com/ChrizCodePlus/ChrizLauncher/releases) · [Installation](docs/installation.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Release history](CHANGELOG.md)

## Choose a download

| Platform | Installer | Verification status for the 5.0 series |
| --- | --- | --- |
| Windows x64 | `ChrizLauncher-Setup.exe` | Installation, update progress and subsequent startup observed |
| Linux x64 | `ChrizLauncher-Setup.run` | Package built and inspected. Native installation and gameplay still need testing |

Select the installer for your platform from the same release. The launcher uses the two update ZIPs, manifest and signature internally. Keep those files together when maintaining a release.

## Start playing

1. Run the installer, then open ChrizLauncher from its shortcut.
2. Choose a local nickname. A local profile does not authenticate with Microsoft or grant access to Realms.
3. Under **Java Edition → Installations**, create a profile. Pick a Minecraft version and a compatible loader, or choose Vanilla.
4. Select that profile on the home screen and choose **Play**. The first launch may need to download game resources.

For a first test, launch a clean Vanilla profile before importing a large modpack. This makes it easier to tell a game setup issue from a mod dependency issue.

## Bring your existing game with you

In **Settings → Import data**, select ChrizLauncher, Launcher R or an existing Minecraft folder. Use **Profiles** for a batch import. Clear it to select one installation. Review the destination and any unresolved items before playing.

- **Profiles** keep game versions and loaders separate. Two profiles can both use 1.21.1 and still need different mods.
- **Loaders** include Fabric, Forge, NeoForge and OptiFine where compatible builds exist.
- **Game content** includes worlds, mods, resource packs, shaders and screenshots. Only import mods you trust.
- **Skins** support Classic and Slim models. Visibility in other clients depends on the game and server.
- **Managed updates** show download progress and verify the signed manifest and package before activation.

On Windows, the program lives in `%APPDATA%\.ChrizLauncher\.app` and game data in `%APPDATA%\.ChrizLauncher\.minecraft`. Back up worlds before changing loaders or game versions.

## Project documentation

| For | Read |
| --- | --- |
| Players | [Install and import](docs/installation.md) · [Common problems](TROUBLESHOOTING.md) |
| Reviewers | [Requirements and scope](docs/requirements.md) · [Use cases and interface sketches](docs/use-cases.md) |
| Developers | [Architecture](docs/architecture.md) · [Build instructions](BUILD.md) · [Contributing](CONTRIBUTING.md) |
| Testers | [Acceptance tests and evidence](docs/testing.md) · [Update protocol](docs/updates.md) |
| Everyone | [Security](SECURITY.md) · [Privacy](PRIVACY.md) · [Third-party notices](THIRD-PARTY-NOTICES.md) |

ChrizLauncher is an independent project. It is not affiliated with or endorsed by Mojang Studios or Microsoft. Use a valid game entitlement and follow the terms of the services you access.
