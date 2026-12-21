# Data and privacy

[Home](README.md) · [Security](SECURITY.md)

## Local data

The launcher works with a local nickname, preferences, profiles, selected skins and game files. A game directory can also contain worlds, screenshots, server addresses and mod configuration. Treat a backup of that directory as personal data.

The Windows layout separates application files in `%APPDATA%\.ChrizLauncher\.app` from game content in `%APPDATA%\.ChrizLauncher\.minecraft`. Check custom profile directories and earlier installations before removing data.

## Network activity

Update checks contact GitHub Releases. Game setup and loader synchronization can contact game distribution services, loader repositories and content providers. These requests can expose connection information such as an IP address and requested versions to the receiving service. Minecraft, servers and third-party mods can make independent requests.

This overview describes observed workflows. It is not a complete network traffic or retention audit.

## Sharing diagnostics

Share only the lines needed to reproduce a problem. Remove usernames, home paths, server addresses, private world names, account identifiers, tokens and authentication headers. Check timestamps because the console may include entries from older sessions.
