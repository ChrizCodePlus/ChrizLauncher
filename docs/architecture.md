# Architecture and design decisions

[Home](../README.md) · [Build](../BUILD.md) · [Updates](updates.md)

## Component responsibilities

```mermaid
flowchart TD
  S[Managed installer and updater] -->|starts| L[Avalonia launcher]
  S -->|fetches release assets| R[GitHub Releases]
  S -->|maintains| A[Application files]
  L -->|uses| C[Core services]
  C -->|reads and writes| F[Profile and game files]
  L -->|requests launch| H[GameHost]
  H -->|starts| J[Java game process]
```

| Project | Responsibility | Example review point |
| --- | --- | --- |
| ChrizLauncher | Avalonia views, view models and user actions | Refresh Installations after import |
| ChrizLauncher.Core | Shared paths, resource preparation and validation | Keep resolved paths inside the intended destination |
| ChrizLauncher.GameHost | Game startup and process communication | Verify the published host works on a clean x64 machine |
| ChrizLauncher.Setup | Installation, update checks and desktop integration | Confirm the installed shortcut launches the active version |

This is a logical runtime view. An arrow describes an interaction, not necessarily a project reference.

## Profile data model

| Concept | Data needed for the workflow | Relationship |
| --- | --- | --- |
| Installation | Persistent identity, display name, game version and directory | Selects a runtime configuration |
| Runtime configuration | Vanilla or loader family, compatible build and Java requirements | Can be shared conceptually by several installations |
| Content | Relative path, category and file identity | Belongs to a resolved installation or awaits review |
| Release | Version and platform packages | Each package has a runtime identifier, filename, length and SHA-256 digest |

This describes the information used in the workflows. It does not prescribe field names in a saved profile.

## Design decisions

- **Separate application files from game data.** Replacing an application version should leave worlds and profile content untouched. Test both paths after an upgrade.
- **Keep profile identity independent of Minecraft version.** A Vanilla profile and two different Fabric packs can all use 1.21.1. Deduplication must preserve that distinction.
- **Publish the game host for each target.** A working launcher can still fail to start a framework-dependent child process. Test the packaged host on a clean system.
- **Track startup separately from download completion.** A progress bar can reach the end before a new executable has opened. Confirm the active version on the next launch.
