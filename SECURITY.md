# Security

## Report a suspected vulnerability

Use the repository’s private vulnerability reporting option if it is enabled. If no private channel is listed, open a public issue requesting a private contact method without disclosing sensitive details. Include affected versions, platform, impact and a minimal reproduction in the private report.

Never post private signing keys, passwords, session tokens, player certificates or complete user directories.

## Check a downloaded file

On Windows, use PowerShell from the download folder.

```powershell
Get-FileHash -LiteralPath .\ChrizLauncher-Setup.exe -Algorithm SHA256
```

On Linux, run the following command in the download folder.

```sh
sha256sum ./ChrizLauncher-Setup.run
```

Compare the result with a trusted digest for the exact installer and release, when available. Computing a hash alone does not identify the publisher. The ZIP digests in the manifest apply only to the named ZIPs.

## Trust boundaries

The updater checks the signed manifest and package integrity. If validation fails, stop and confirm that all assets belong to one release. Never bypass the check to finish an installation.

Mods can execute code. A valid launcher update signature says nothing about third-party mods, imported Java archives or shader packages. Keep backups and review sources before importing.

See the [update checklist](docs/updates.md) for release checks.
