# Troubleshooting

[Home](README.md) · [Installation](docs/installation.md) · [Security](SECURITY.md)

## The installer displays CryptographicException

Check that the installer, manifest, signature and update ZIPs came from the same release. Retry with a fresh download from the intended release. A mismatch is one possible cause. The exception name alone cannot identify it. If it persists, report the tag, platform and failing step without sharing private keys.

## The progress bar finished but the version looks unchanged

Use the installed shortcut, open About and check the full version. A startup message showing only “5.0” cannot distinguish 5.0.0 from 5.0.1. Check the shortcut again after closing the launcher.

## Fabric reports missing dependencies after import

Compare the working source profile and destination. Check the exact Minecraft version, loader build, game directory, active JARs and dependency versions. A matching mod count alone does not prove that the two sets are identical. Use the dependency requirements displayed by the loader. Avoid copying unrelated mods across profiles.

## Two profiles have similar names

Compare their original directories, loader builds, worlds and configuration before removing anything. Two installations using the same version may be intentional. Back up both before resolving a duplicate.

## GameHost asks for Microsoft.NETCore.App x64

Confirm that the correct platform package was installed. A log listing only x86 runtimes does not satisfy a framework-dependent x64 host. Reinstall the complete matching package. Maintainers should verify the packaged GameHost on a clean machine.

## Java reports an error

| Message | What to check |
| --- | --- |
| Java heap space | Confirm the timestamp and profile, check available RAM and retest without heavy shader or resource packs |
| HTTP 401 for Realms or profile certificates | A local session cannot authenticate to those services |
| Missing model or unknown shader variable | Check mod, resource pack and shader compatibility |
| Native workspace cleanup deferred | Close the game and check whether cleanup succeeds on the next start |

If the console labels a line as an error but its inner message says WARN, read the original severity and time. Older entries can appear in a newer session. Start with the first failure from the launch you are investigating.
