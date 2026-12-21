# Software requirements

[Home](../README.md) · [Use cases](use-cases.md) · [Test matrix](testing.md)

## Problem and objective

Players moving between launchers can lose the relationship between a game version, its loader, the mods it needs and the folder that holds its worlds. An import can copy dozens of files and still leave a profile unable to start.

The project aims to let a player create, import, launch and update installations while keeping the original data recoverable. A successful import should leave a usable entry in Installations and explain any unresolved content.

## Stakeholders and boundaries

| Stakeholder | Need | Decision informed by that need |
| --- | --- | --- |
| Player | Find the correct game quickly | Show profile identity, game version and loader together |
| Modpack user | Preserve compatible files | Resolve content per source installation and report ambiguity |
| Maintainer | Distribute updates predictably | Publish versioned packages with a signed manifest |
| Tester | Reproduce failures safely | Record platform, version, loader and session time |

The scope covers desktop launch, local profiles, imports, game resources and managed updates. Microsoft account sign-in, entitlement management, mod author support and guaranteed compatibility across every mod combination are outside this local-account edition.

## Requirements analysis

The following questions capture decisions raised during development. They are a review checklist, not a survey of users.

| Question | Design decision |
| --- | --- |
| What identifies an installation? | Preserve source identity and game directory alongside version, loader and build. Version alone is insufficient. |
| What should happen when a folder is shared? | Report ambiguous content for review. Never guess which unrelated profile owns it. |
| Should an empty profile be imported? | A valid installation with zero mods is still a profile. |
| What happens if a download fails? | Keep the working installation available and offer a safe retry. |

## Functional requirements

These criteria describe expected behavior. See the test matrix for the evidence available for each one.

| ID | Priority | Required behavior | Acceptance criterion |
| --- | --- | --- | --- |
| FR-01 | Must | Start a local session | A valid nickname opens the home screen |
| FR-02 | Must | Manage installations | A saved profile reappears after restart with the same game version and loader |
| FR-03 | Must | Import one installation or a batch | Individual mode affects only the chosen installation. Batch mode includes eligible profiles without mods |
| FR-04 | Must | Preserve profile identity | Repeating the same import creates no extra copy. Different installations using the same game version remain separate |
| FR-05 | Must | Keep game content associated with its source | An unambiguous fixture retains its worlds, mods, resource packs, shaders and screenshots. Ambiguous files are reported |
| FR-06 | Must | Launch the selected game | GameHost starts the intended game directory and loader, or reports a specific failure |
| FR-07 | Should | Apply a local skin | The selected model and texture remain selected after restart |
| FR-08 | Must | Check for managed updates | A newer eligible release starts an update. The same version does not trigger a reinstall |
| FR-09 | Must | Present update progress | Downloaded bytes increase during transfer. Cancellation leaves the previous version usable |
| FR-10 | Must | Confirm startup after updating | The expected version opens twice from the shortcut and retains the test profile |

## Non-functional requirements

| ID | Quality | Measurable acceptance criterion |
| --- | --- | --- |
| NFR-01 | Integrity | Reject a modified manifest, modified signature and incorrect package digest before activation |
| NFR-02 | Reliability | A concurrent operation cannot publish the same destination. Cancellation leaves zero partial files at the final destination |
| NFR-03 | Portability | Run installation, launch and update tests separately on Windows x64 and Linux x64 |
| NFR-04 | Usability | A tester can distinguish individual and batch mode by selector visibility. Import results include unresolved items |
| NFR-05 | Privacy | A public diagnostic sample contains zero tokens, private keys, passwords or absolute user paths |
| NFR-06 | Efficiency | Reuse an already verified test resource with zero additional transfers for that resource |

## Delivery and maintenance

The recorded work progressed through storage changes, packaging, profile import and update testing. Treat each subsequent change as a small increment. Link it to a requirement, reproduce the failure, implement the change, retest the affected flow and record remaining risks. This is a maintenance workflow, not a claim that a formal process was audited.
