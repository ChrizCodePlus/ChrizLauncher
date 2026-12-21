# Managed updates

[Home](../README.md) · [Security](../SECURITY.md) · [Test matrix](testing.md)

## Release contents

| Asset | Purpose |
| --- | --- |
| `ChrizLauncher-Setup.exe` | Windows x64 installer |
| `ChrizLauncher-Setup.run` | Linux x64 installer |
| `update-win-x64.zip` | Windows application payload |
| `update-linux-x64.zip` | Linux application payload |
| `update-manifest.json` | Release version and package metadata |
| `update-manifest.sig` | Detached RSA signature over the manifest bytes |

A package record contains `rid`, `fileName`, `bytes` and `sha256`. The signed manifest lists the update ZIPs. Its signature does not establish a separate operating-system code signature for the installer executables.

## Upgrade checklist for 5.0.0 → 5.0.1

1. Record the installed version in About and the path used by the shortcut. Back up a test world and record the profile name, loader, mod count and skin.
2. With automatic updates enabled, start the installed shortcut while the newer release is eligible.
3. Check that the updater shows transfer progress. Record any cancellation or verification error.
4. Let the new application open. Look for `[UPDATE] Startup confirmed.` and verify **5.0.1** in About.
5. Close and reopen the same shortcut. Confirm the version again and launch the test profile. Compare the world, loader, mods and skin with the baseline.

The installed updater controls the first transition. A feature introduced only in the new application cannot change the earlier updater while it downloads that application.

## Maintainer checklist

- Build both platforms from the same revision. Verify the internal versions and the platform-specific GameHost executables.
- Compare archive entries with the publish output. Check for newly required files and obsolete entries when reusing an earlier package layout.
- Generate hashes and lengths from the final ZIPs. Sign the final manifest with the key trusted by the installed version. Keep signing material outside the repository.
- Validate the signature, negative tests and downloaded assets before announcing a release. Preserve historical version tags and publish fixes under a new version.
- Document native test results per platform and list any checks that remain open.
