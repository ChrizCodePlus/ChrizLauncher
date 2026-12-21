# Verification and acceptance

[Home](../README.md) · [Requirements](requirements.md) · [Update procedure](updates.md)

## Available evidence

These results summarize development reports for the 5.0 series. They are not a fresh run against every published binary.

| Evidence | What it establishes | Remaining limit |
| --- | --- | --- |
| Build 123 general suite | 47 passed, 0 failed across path checks, downloads, locking, planning and recovery | Network tests were skipped. This was an earlier build |
| Import check | Four profiles were detected, including one Vanilla and three Fabric entries with 91 mods each | Counts alone cannot distinguish intentional profiles from duplicates |
| Builds 125 and 126 | Windows and Linux packages were produced. The 5.0.1 report records RSA compatibility and package integrity checks | Native Linux execution remains unverified |
| Windows update session | Download progress was visible. The launcher recorded startup confirmation and six cached loader sources | The startup line says 5.0. Check the full version in About and verify a second launch |
| Console review | Earlier Java warnings appeared with error labels in a later session | Log severity and session isolation need regression coverage |

## Traceability matrix

Use disposable test profiles. Record a result for each case on the exact candidate being released. “Partial” means a related observation exists but at least one acceptance step remains open.

| Test | Requirement | Scenario | Status |
| --- | --- | --- | --- |
| T01 | FR-01, FR-02 | Create and reopen a local profile | Partial |
| T02 | FR-03, FR-04, FR-05, NFR-04 | Import individual and batch fixtures twice | Partial |
| T03 | FR-06, FR-07 | Launch the intended loader and retain a skin | Partial |
| T04 | FR-08, FR-09, FR-10 | Upgrade 5.0.0 to 5.0.1 and open twice | Partial |
| T05 | NFR-01 | Reject modified release data | Earlier checks passed. Repeat on candidate |
| T06 | NFR-02, NFR-06 | Cancel, contend and reuse verified resources | Earlier checks passed. Repeat on candidate |
| T07 | NFR-03 | Install, launch and upgrade on each OS | Windows partial. Linux pending |
| T08 | NFR-05 | Inspect a sanitized diagnostic sample | Pending |

## Reproducible test cases

1. **T01 — Persistence.** Start with an empty test account. Save a named Vanilla profile, restart and check the same name, version and directory.
2. **T02 — Import isolation.** Use two separate 1.21.1 directories, one Vanilla with no mods and one Fabric with a known dependency set. Include a test world, screenshot, shader and resource pack. Import Fabric alone, then both as a batch twice. Expect exactly two distinct fixture profiles. Compare relative paths and hashes of unmodified content against the sources. Repeat with a shared directory and inspect unresolved items.
3. **T03 — Runtime.** Launch each fixture. Verify the loader, world list and active mods in the game. Change the local skin, restart and check the selected model. Repeat separately for supported Forge, NeoForge and OptiFine builds.
4. **T04 — Update.** Follow the [upgrade checklist](updates.md). Repeat once with cancellation and once with no newer version available.
5. **T05 — Integrity.** In an isolated test fixture, change one byte of the manifest, signature and ZIP in separate runs. Each case must fail before activation. Keep production release assets untouched.
6. **T06 — Recovery.** Start two operations for the same destination. Confirm only one can publish. Cancel the active transfer, verify the prior file remains intact, then retry with an already verified resource and check that no new download occurs for it.
7. **T07 — Portability.** On clean Windows x64 and Linux x64 desktops, record OS, release tag, installer digest, initial launch, game launch, update and second shortcut launch. Record each outcome independently.
8. **T08 — Diagnostics.** Generate a warning and a controlled failure in separate sessions. Check timestamps and severity. Inspect the public excerpt for secrets and identifying paths before sharing.

## Test record

| Candidate and OS | Test ID | Expected outcome | Actual outcome | Pass, fail or blocked | Sanitized evidence |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

An update test is complete only after confirming the target version, reopening the shortcut and comparing saved data. A successful compilation cannot substitute for those checks.
