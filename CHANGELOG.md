# Changelog

This history covers the documented 5.0 release builds. Earlier development candidates reused version labels, so older test hashes are omitted.

## 5.0.1 · Build 126

- Published build outputs for Windows x64 and Linux x64 with an internal version target of 5.0.1.
- Generated compressed update packages and verified the manifest signature against the signing identity used for the 5.0.0 baseline.
- Observed download progress and startup confirmation during the Windows upgrade exercise.

The update display was already visible during the transition from 5.0.0. No separate interface change is attributed to this build. Native Linux testing and complete profile preservation checks remain open.

## 5.0.0 · Build 125 baseline

- Established the Windows application and game layout under Roaming.
- Included local profiles, loader selection, skins and game startup through GameHost.
- Included individual and batch imports with an installation list and an import summary.
- Prepared Windows and Linux x64 installers and signed update metadata.

See [verification evidence](docs/testing.md) for limitations and outstanding checks.
