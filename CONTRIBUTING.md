# Contributing

Start with the [requirements](docs/requirements.md), [build instructions](BUILD.md) and [test matrix](docs/testing.md). For sensitive reports, follow [Security](SECURITY.md).

## Report a bug

Include the launcher version, OS and architecture, installation method, expected result, actual result and minimal reproduction steps. For game issues, add Minecraft version, loader family and build. For imports, explain whether the source folder was shared. Attach only a short sanitized log excerpt from the affected session.

## Propose a change

1. Identify the affected requirement or describe a new acceptance criterion.
2. Reproduce the problem using a disposable fixture.
3. Keep the patch focused and explain any change to saved profiles, update trust or file layout.
4. Run relevant tests and record failures, skipped checks and platform limits.
5. Include before and after images for UI changes, with personal information removed.

## Pull request checklist

- [ ] The change has a clear user-facing outcome.
- [ ] Existing profiles and backups survive the affected workflow.
- [ ] New dependencies and their redistribution terms have been reviewed.
- [ ] No signing materials, personal logs, game files or generated packages are included.
- [ ] Documentation and test evidence reflect the change.
