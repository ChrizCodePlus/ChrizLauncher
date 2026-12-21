# Use cases and interface sketches

[Home](../README.md) · [Requirements](requirements.md) · [Acceptance tests](testing.md)

The wireframes illustrate the main decisions in each flow. English labels describe controls that may appear in another language in the application.

```mermaid
flowchart LR
  P[Player]
  subgraph CL[ChrizLauncher]
    A([UC-01 Create a profile])
    B([UC-02 Import installations])
    C([UC-03 Launch a game])
    D([UC-04 Update the launcher])
  end
  P --- A
  P --- B
  P --- C
  P --- D
  B --- F[Source folders]
  C --- J[GameHost and Java]
  D --- G[GitHub Releases]
```

![Four conceptual wireframes showing a profile editor, batch import, game launch and update progress](images/flows.svg)

## UC-01 · Create a profile

**Actor:** Player with a local session. **Trigger:** Choose Create profile in Installations.

1. Enter a name and select a game version.
2. Choose Vanilla or select a loader and a matching build.
3. Save, return to Installations and reopen the saved entry.

**Success:** The player can identify the installation by name, version and loader after restarting.  
**Alternative:** Vanilla has no loader build to select.  
**Failure:** If the chosen build is unavailable, explain what must change and preserve the entered name.

## UC-02 · Import installations

**Actor:** Player with a readable source folder. **Trigger:** Choose an import source in Settings.

1. Review detected installations and the selected folder.
2. Choose one installation or enable Profiles for the full batch.
3. Select content categories and confirm whether trusted executable mods should be included.
4. Follow transfer progress, review pending items and open Installations.

**Success:** Eligible profiles appear once, including profiles with zero mods. The original worlds remain unchanged.  
**Alternative:** If an installation has already been imported, identify it before adding another copy.  
**Failure:** A shared folder, unknown loader or unavailable version requires review. Preserve the unresolved item and explain the reason.

## UC-03 · Launch a game

**Actor:** Player with a saved profile. **Trigger:** Choose Play.

1. Check the active profile, game version and loader.
2. Prepare resources, reusing files that pass verification.
3. Start GameHost and the selected Java game process.
4. Check the game menu and return to the launcher after quitting.

**Success:** The game uses the intended profile directory.  
**Alternative:** A clean Vanilla profile can run without any mods.  
**Failure:** If Fabric reports missing dependencies, compare the imported profile with the working source before adding or removing files.

## UC-04 · Update the launcher

**Actor:** Player using the managed shortcut. **Supporting service:** GitHub Releases.  
**Preconditions:** An older working version is installed, automatic updates are enabled and a compatible newer release is available.

1. Start from the installed shortcut.
2. Observe progress while the updater downloads the package for the current platform.
3. Allow verification and activation to finish.
4. Check About, reopen the shortcut and inspect the same test profile.

**Success:** Both launches report the target version and the profile retains its content.  
**Alternative:** If there is no newer eligible release, open the current installation.  
**Failure:** On cancellation or failed verification, reject the incomplete candidate and check that the previous installation remains usable.

## Failure analysis

| Process | Expected outcome | Observable failure | Possible cause | First check |
| --- | --- | --- | --- | --- |
| Save profile | One persistent entry | Entry disappears | Save failed or list stayed stale | Reopen Installations and check the profile record |
| Import | Source and destination agree | Duplicate or incomplete entry | Repeated import or ambiguous shared directory | Compare source identity, loader and folder |
| Play | Correct game opens | Missing dependency screen | Library omitted or incompatible build | Read the first loader requirement |
| Update | New version opens twice | Signature failure or old version returns | Mixed assets, key mismatch or failed startup | Compare release tag, manifest, signature and active version |
