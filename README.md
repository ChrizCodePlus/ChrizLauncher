<p align="center">
  <img src="docs/images/chrizlauncher.png" alt="ChrizLauncher" width="400">
</p>

<h1 align="center">ChrizLauncher 5.0.0</h1>

<p align="center">
  <strong>Spend less time setting up Minecraft and more time playing.</strong><br>
  Choose a profile, find compatible add-ons and launch Minecraft: Java Edition from one interactive menu.
</p>

<p align="center">
  <a href="https://github.com/ChrizCodePlus/ChrizLauncher/releases/tag/v5.0.0"><img alt="Download ChrizLauncher 5.0.0" src="https://img.shields.io/badge/Download-v5.0.0-237A42?style=for-the-badge&amp;labelColor=1D3025"></a>
</p>

<p align="center">
  <a href="#get-started">Get started</a> ·
  <a href="#find-your-way-around">Menu</a> ·
  <a href="#profiles-and-versions">Profiles</a> ·
  <a href="#mods-and-modpacks">Add-ons</a> ·
  <a href="#bring-your-game-with-you">Import</a> ·
  <a href="#follow-and-support">Community</a>
</p>

<p align="center">
  <img src="docs/images/welcome.webp" width="850" alt="ChrizLauncher welcome screen with language selection and local nickname entry">
</p>

## Why ChrizLauncher?

Say you play Vanilla with friends and a Fabric modpack on your own. Both use Minecraft 1.21.1, but they need different files. Save each setup once, give it a name and an icon, then switch between them from the selector beside **Play**. Your next session starts with a choice instead of a trip through folders.

ChrizLauncher 5.0.0 is a complete rewrite in **C# with Avalonia UI**. The redesigned menu keeps everyday actions close together. Start a game from Home, manage installations under Java Edition and find new content under Add-ons. The interface is available in **English, Spanish and French**.

## Get started

Choose your installer from the [5.0.0 release](https://github.com/ChrizCodePlus/ChrizLauncher/releases/tag/v5.0.0). You only need the installer for your platform.

| Platform | What to do |
| --- | --- |
| Windows x64 | Open `ChrizLauncher-Setup.exe`, follow the prompts and start the launcher from its shortcut. |
| Linux x64 | Download `ChrizLauncher-Setup.run`. In the file's properties, allow execution as a program, then select **Run** if available. Desktop behavior varies, and native Linux testing is pending. |

<details>
<summary>Linux fallback if your file manager cannot run the installer</summary>

Open a terminal in the download folder and run the following commands.

```sh
chmod +x ./ChrizLauncher-Setup.run
./ChrizLauncher-Setup.run
```

</details>

1. Choose your language and enter a local nickname. Turn on **Remember nickname** to save time next time.
2. Pick **Latest release** for a quick start, create a custom profile or [import an existing installation](#bring-your-game-with-you).
3. Select the profile on Home and press **Play**. Keep your connection active while the game downloads the resources it needs.

Local accounts do not sign in to Microsoft. Realms and servers that require authenticated accounts may be unavailable.

## Find your way around

| Menu | What you can do |
| --- | --- |
| **Home** | Browse the carousel, choose an installation and press Play. |
| **Java Edition** | Search and manage installations, switch skins and check the game console. |
| **Add-ons** | Explore Modrinth content and import compatible CurseForge modpacks. |
| **Settings** | Personalize the interface, import game data and manage updates and notifications. |
| **About** | Check the installed version and find project information. |

*The screenshots show the Spanish interface at different stages of development. Some labels and controls may differ in your installation.*

## Profiles and versions

<p align="center">
  <img src="docs/images/profile.webp" width="810" alt="Profile editor with Minecraft version, loader, Java runtime and memory controls">
</p>

- **Create, edit or duplicate** an installation. Use names, icons and favorites to find a setup quickly. Open its folder directly when you need to inspect game files.
- **Choose a release or snapshot.** Keep an experimental world in a separate profile and back up important saves before trying a new version.
- **Pick a compatible setup.** Play Vanilla or choose Fabric, Forge, NeoForge or OptiFine when available for the selected version. The launcher refreshes its catalogs and reuses cached results.
- **Tune each profile.** Use automatic Java selection or choose a runtime. Adjust RAM, performance preferences and advanced Java options for demanding packs.

## Mods and modpacks

<p align="center">
  <img src="docs/images/modrinth.webp" width="810" alt="Modrinth browser with search results and filters for installation, Minecraft version and loader">
</p>

**Modrinth** lets you browse mods, modpacks, resource packs, shaders and maps. Choose the destination installation first, narrow the results by game version and loader, then select the content you want. This saves you from searching through files for each profile.

**CurseForge** lets you import a compatible modpack archive. Review its required Minecraft version and loader before playing. Some files may require additional access or manual review.

## Skins and personalization

<p align="center">
  <img src="docs/images/skins.webp" width="740" alt="Skins gallery with Steve and Alex, the active skin and controls to add or activate a skin">
</p>

Add a custom skin, choose the **Classic** or **Slim** model and switch appearances from your gallery. Your local selection follows your account across compatible profiles. What other players see depends on their client and the server.

In Settings, adjust animations and the home carousel, remember the last section or installation, and choose how the launcher behaves while you play. You can also manage startup, background behavior and notifications for downloads, updates and errors.

## Bring your game with you

Open **Settings → Import data** and choose **ChrizLauncher**, **Launcher R** or **.minecraft**. Close the game and the source launcher first. Keep a backup of important worlds.

| Import one installation | Import a collection |
| --- | --- |
| Clear **Profiles** and select the installation you want. | Enable **Profiles** to process eligible installations together, including those without mods. |

Select the content you want to keep, including worlds, trusted mods, resource packs, shaders, screenshots and versions. Follow the progress indicator, then review the summary for skipped or unresolved items. Open **Installations** to check the result.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/images/import.webp" width="380" alt="Launcher R import with content categories and file progress"></td>
    <td width="50%" align="center"><img src="docs/images/update.webp" width="380" alt="Launcher update window with download size, progress and cancellation"></td>
  </tr>
  <tr>
    <td align="center"><strong>Import progress</strong><br>Choose the content that belongs in your installation.</td>
    <td align="center"><strong>Automatic updates</strong><br>Track the download and cancel if needed.</td>
  </tr>
</table>

## Downloads and updates

The launcher reuses game files that are already available and verified. You can enable automatic updates or check manually in Settings. During an update, the progress screen shows the download size and percentage. Once the launcher opens again, check **About** for the installed version.

## Quick help

<details>
<summary><strong>Why are two profiles listed for the same Minecraft version?</strong></summary>

A version can belong to multiple installations. Check the name, loader, game folder and worlds before removing either profile.

</details>

<details>
<summary><strong>Why does an imported modpack ask for a missing mod?</strong></summary>

Compare the selected loader and enabled mods with the original installation. Read the first missing dependency in the game message. For example, Fabric Loader and Fabric API are separate components. Check pending import items before downloading another copy.

</details>

<details>
<summary><strong>Where can I check a launch problem?</strong></summary>

Open the console in Java Edition. Match the time to your latest attempt because older messages can appear in the log. For memory errors, check the profile’s RAM setting and try launching without heavy shaders.

</details>

## Follow and support

<p align="center">
  Follow <strong>@chriscodeplus</strong> for videos and project updates.<br>
  If ChrizLauncher helps you enjoy Minecraft, you can support development through PayPal.
</p>

<p align="center">
  <a href="https://www.youtube.com/@chriscodeplus"><img src="https://img.shields.io/badge/YouTube-D71920?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Watch ChrisCodePlus on YouTube"></a>
  &nbsp;
  <a href="https://www.tiktok.com/@chriscodeplus"><img src="https://img.shields.io/badge/TikTok-151515?style=for-the-badge&amp;logo=tiktok&amp;logoColor=white" alt="Follow ChrisCodePlus on TikTok"></a>
  &nbsp;
  <a href="https://www.paypal.com/paypalme/chrizinho"><img src="https://img.shields.io/badge/Support%20via%20PayPal-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white" alt="Support ChrizLauncher on PayPal"></a>
</p>

---

ChrizLauncher is an independent project. It is not affiliated with or endorsed by Mojang Studios or Microsoft. Minecraft and related names belong to their respective owners.
