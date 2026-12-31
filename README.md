# Variant Mod Organizer 1.0.8

By Dova

I built Variant Mod Organizer for my Variant servers and decided to share it with other ICARUS players. Use it to merge mods, save a setup for each server or switch back to your solo game.

[Download for Windows](https://github.com/VariantCreator/Variant-Mod-Organizer/releases/tag/v1.0.8) · [Report a problem](https://github.com/VariantCreator/Variant-Mod-Organizer/issues)

## What’s new in 1.0.8

- Pick a Nexus file, finish the download steps in your browser and allow it to open Variant. The file appears in the library you already have open.
- **Nexus download link** checks which program Windows actually opens. If you use another manager, you can keep it and add files manually.
- New links wait their turn while a download is running.
- For future updates, choose **Update now** in the notification. Portable users can download the ZIP there instead.

### Merge workspace

- **Merge workspace** automatically applies a matching settings menu patch during analysis.
- **Verify** flags known controller menu conflicts. The organizer blocks a build if it detects a known mismatch it can’t repair.
- To repair a previous merge, add the PAK to **Merge workspace** and analyze it. Review the result, save it under a new name and disable the old copy before playing.

### Game data

- **Create data mod** shows the ICARUS version, data revision and number of tables loaded from your game.
- If ICARUS updates while you’re editing, saving keeps the original build information. Reopen the project to review your edits against the new tables.
- **Verify** compares the data revision in newer PAKs with your installation. Older mods may still work if the revisions differ.

After an ICARUS update, reopen the project or analyze your mods again. Use the originals when possible so you can review every change.

### If 1.0.3 closes at startup

You can install the current version without opening the organizer.

- **Installed version** — [Download the 1.0.8 installer](https://github.com/VariantCreator/Variant-Mod-Organizer/releases/download/v1.0.8/Variant-Mod-Organizer-Installer.exe). Close the organizer if it’s running, then run setup in your existing installation folder.
- **Portable version** — [Download the 1.0.8 ZIP](https://github.com/VariantCreator/Variant-Mod-Organizer/releases/download/v1.0.8/Variant-Mod-Organizer-1.0.8-portable.zip). Extract the whole ZIP to a fresh folder and run `Variant-Mod-Organizer.exe` there.

Keep your mods, downloads, settings and profiles. You don’t need to uninstall or delete anything.

## Profile and update features

- Check downloads in **Build profile**, or choose **Add to profile** in Downloads. Review builds or extracts supported mods for you.
- Get a pop-up when a new organizer version is ready. You decide when to update.
- Follow a server pack to get a separate pop-up when its PAKs or profile change.
- Read release notes with headings, bold text and lists in the launcher.

Setup now uses the blue Variant icon for the Start menu and optional desktop shortcut. If you pinned an old portable copy, unpin it and pin the installed organizer from Start.

### Update reminders

The organizer checks GitHub at startup and every six hours while open. Turn off **Check for organizer updates automatically** in **Settings** if you prefer to check manually. Server pack alerts stay off until you opt in under **Server packs**.

**Remind me later** hides that notice until you reopen the organizer. **Skip this version** silences one organizer version. **Dismiss update** hides the current pack changes. You can still review either update manually.

## 🧭 Get started

Use 64-bit Windows 10 (1809 or later) or Windows 11. The .NET runtime is included.

- **Updating?** Open **Organizer updates** to check for a newer version. When one is available, choose **Download and open setup**.
- **First install**  Run `Variant-Mod-Organizer-Installer.exe` and open **Variant Mod Organizer** from Start.
- **Portable**  Extract the entire `Variant-Mod-Organizer-1.0.8-portable.zip` to a new folder and open `Variant-Mod-Organizer.exe`. Keep the extracted files together.

Close the organizer before installing. Your mods, profiles and settings stay in place.

Choose the ICARUS folder containing `Content` and `Binaries` with **Change folder**. Close the game, server and IMM before changing installed mods. If the Mods folder is missing, use **Create Mods folder** on the dashboard. Installing your first PAK also creates it.

While the organizer is open, the dashboard and **Manage installed** refresh when you add, remove, replace or rename a PAK. A short notice tells you what changed. Press **F5** on the dashboard to scan again.

## 🛠️ Create a data mod

1. Choose your game folder and open **Create a mod**. Search for a table, then select a row.
2. In **Fields**, choose a value and click **Set value**. You can also edit the row in **JSON**. Use **Copy as new** for a separate row with a unique name.
3. Review **Original** and **Changes**. Click **Stage row** for each edit. You can include rows from several tables.
4. Name the mod. **Save EXMOD** keeps an editable JSON project. **Open EXMOD** reopens projects saved by this editor.
5. **Build PAK** creates a standalone mod. **Send to Merge** adds your project to a merge. Keep the EXMOD so you can edit the mod after a game update.

The editor checks row names and value types. It reads the game’s tables without changing them. Check new references and gameplay in a separate world before sharing a mod.

## 🔀 Build a merged PAK

1. Open **Merge workspace** and choose **Downloads & installed**. For local mods, use **Add files** or drag them in. You can also start from **Merge selected files** in Downloads.
2. For multiple mods, set the order with **Move up** and **Move down**. The merge includes every row, top to bottom. **Remove from list** keeps the file on disk.
3. Choose **Analyze** or press **Ctrl+Enter** for **Quick build**, which pauses for warnings or conflicts.
4. Resolve conflicts and check **Merge details**. In **PAK details**, name your PAK and choose zlib or no compression. Anyone with the PAK can read its optional author, version and description.
5. Choose **Build merged PAK** and review the sources, warnings and decisions. **Quick build** also stops for this review. Choose a save location outside `Content`. To install the result, choose **Import built merge** and check only the originals it replaces. Use the same PAK on the server and each PC.

### Add to a merge you already have

Use **Add files** for a merged PAK, then add the new mods and analyze them together. The pack counts as one input. You can reuse the edits it contains, but you can’t recover choices discarded in the first merge. Save under a new name and keep the old pack until you’ve tried the replacement. Enable only one copy.

The organizer uses embedded EXMOD edits when available. For other tables it compares the file with your game. Missing fields and rows keep their current defaults. If an edit depends on removing those defaults or the EXMOD disagrees with the table, check the original mods before using the result.

### Audio, controls and menus

A PAK can include both game assets and audio settings. The organizer keeps unrelated INI keys together and asks about competing values. Check shared keys carefully. Keeping two actions on one button can trigger both.

Check the list of applied patches before you build. If no matching patch is available, choosing one compiled menu or gameplay asset can remove features from the other mod. Look for a matching author patch. File checks can’t confirm in-game behavior.

### UE4SS and mod packs

Choose **Open pack or UE4SS ZIP** and pick a folder outside ICARUS. Review the PAKs added to the list and remove alternate editions or server-only files before analyzing. Packs with several files can include different versions of the same mod.

For Lua mods, keep the named folder that contains `Scripts/main.lua`. Review the scripts first. Only copy trusted folders from the prepared `Mods` folder to your UE4SS installation. Follow the author’s steps to enable each one in your existing `mods.txt`. Keep your own settings. Loader files and native plugins need separate installation. The organizer never runs scripts or folds them into a PAK. Leave `LogicMods` files separate and check `Reference` for any included instructions.

### Share a PAK

Use **PAK details** to add installation notes in the README field. Choose **Create a distribution ZIP** to bundle the PAK with `README.txt`, including the author, version and your notes. Leave it off to save your notes beside the PAK as a separate `.README.txt` file. The ZIP choice is independent of PAK compression.

Choose **View embedded details** after building, or **View PAK details** in PAK utilities, to read the author, version and description inside the PAK.

### Choose what to keep

Independent edits combine automatically. In **Conflict choices**, **Ctrl+F** searches and **F8** jumps to the next unresolved choice.

- **Review suggestions** includes hidden rows. Check each reason. Suggestions compare values with installed game data and can combine changes to different named entries or to separate fields within the same entry.
- For compiled assets, suggestions consider missing parts and references. Keep one complete version or use **Auto patch** with a matching author patch. Combining Blueprint behaviors may require a custom patch. Suggestions can't guarantee compatibility.
- To favor one mod, filter the list and choose **Prefer mod** for pending conflicts in view. Decide uncertain cases individually. **Undo batch** reverses the last group. **Apply choices** checks the result again.

**Save list** creates a private `.vmo-list`. Keep the originals. **Open list** and **Analyze** restore choices when paths, order, files and game data still match.

### Merge preferences

The gear in **Merge workspace** lets you choose a starting folder for exports and the compression for new projects. You can hide suggestions, show only open conflicts or jump to the next unresolved conflict after applying choices. Clear **Unresolved** to see decisions you’ve already applied.

### Supported files

Add up to 100 inputs. Merges support 4 GiB unpacked in total and 512 MiB per item.

- Use IMM EXMOD or EXMODZ files, or version 11 PAKs stored uncompressed or compressed with zlib or gzip.
- Use **Add files** for one PAK, one EXMODZ or a loose mod in a ZIP. Use **Open pack or UE4SS ZIP** for several packaged mods.
- Related asset files stay together. Sound banks (`.bank`) and localization files (`.locres`, `.locmeta`) stay intact.

## 📦 Follow a server pack

Open **Server packs**. Choose the Variant repository or enter your server’s public GitHub repository as `owner/repository`. Use **Check now** for a one-time check. To get alerts, select **PAK updates**, **Server profiles** or both and choose **Save alerts**.

Alerts start off. When you subscribe, the organizer checks at startup and every six hours while open. **Dismiss update** hides that revision. **Stop following** turns off automatic checks.

1. **Not checked yet** means the organizer hasn't compared your files with this pack. Choose **Check local files** and look for the time of the last check. The summary covers the whole pack, even if you uncheck a file.
2. For **Not downloaded**, choose **Download selected**. This saves a verified copy in Downloads. If you see **Downloaded — not installed**, go straight to the next step. For a disabled mod, open **Manage installed** and enable it first.
3. Close ICARUS and IMM. Choose **Install selected** and review the filenames. If a PAK contains a merge, tick only the original mods it replaces. Leave other mods unchecked. Updates keep existing load-order numbers and back up replaced files.
4. Wait for **Installation complete**. The organizer checks every installed PAK against the release. If files are still missing, the summary names the remaining mods.
5. Review your profile and load order before joining. If the server published a profile, choose **Review profile** and save it. Use **Mod profiles** to check and apply it. Open **Load order** to match the server’s priorities.

### Prepare a weekly update

Anyone can prepare files. Publishing requires write access to the GitHub repository. Only share mods you have permission to redistribute. All attached files will be public.

1. Open **Server packs** and enter your repository. Choose **Prepare files**. You can also choose **Prepare release** after building a standalone mod or a merge.
2. Use **Add PAKs** or drop files into the list. **Downloads and installed** lets you search downloaded, enabled and disabled PAKs. Extract any archives first.
3. Include one standalone PAK, several standalone PAKs or a mix of merged and standalone files. A merge and a separate anti-cheat PAK can go in the same release. The organizer copies each file separately. Removing a selection leaves the original file alone.
4. Use a fresh tag such as `pack-week-263`. Tags starting with `merged-` also work. Keep the filenames consistent between releases. The optional `Server.vmo-loadout` lists every selected PAK and its checksum.
5. Choose **Prepare files** and pick a folder outside the game. Review the copies in **Open folder**. Names use letters A–Z, numbers, dots, dashes and underscores. The organizer strips its own load-order suffixes from the copies and records the original priorities in the profile.
6. Choose **New GitHub release**. Confirm the repository and tag. Drag the prepared files from the organizer into the attachment area on GitHub. Mark it as a **pre-release** and leave **Set as latest** unchecked. Review the attachments before you publish. The organizer never signs in or publishes for you.

Include the full current set in each release so new players can get everything at once. A release can contain up to 100 PAKs, each under 2 GiB, with a total of up to 4 GiB.

For a profile without bundled mods, use **Export list** in **Load order** and attach just the `.vmo-loadout` to a pack release. Players supply their own matching files. Profiles contain filenames, priorities, sizes and checksums. They exclude local paths and game saves.

## 🗺️ Interactive maps

Open **Interactive maps** to use the live Variant site in the organizer. Choose the ICARUS prospect on the map, jump to notes or tools, or open the Valheim world explorer. Adjust the scale or choose **Keep on top** to keep the map nearby.

The viewer needs an internet connection and Microsoft Edge WebView2 Runtime. Markers and notes in the launcher are separate from your regular browser. Use **Open in browser** for Google sign-in, shared maps and downloads.

## 🔢 Set load order

Lower rows take priority in **Load order**. **Check overlaps** finds enabled PAKs sharing file paths. Mods can still conflict in play even when no paths match. **Merge overlaps** opens them in the order shown.

The first preview proposes numbered filenames even if you leave the order alone. **Review renames** shows both filenames and the folder for every change. Choose **Cancel** to go back or **Apply order** to rename the files. Disabled mods stay disabled. Update any merge lists that use old paths. To undo, check **Restore original names** and review the changes again.

**Export list** saves enabled filenames and checksums. Use **Compare list** on another PC to spot differences.

## 👥 Build a profile

Check the box beside each mod in **Build profile**. You can also select files in **Downloads**, click **Add to profile** and choose a new or existing profile.

- Check a PAK or an installed copy to include it. Matching downloads use the installed file.
- Check a ZIP, 7z or RAR archive. If it contains several versions, choose the files you want when you review the profile.
- Check an EXMOD or EXMODZ to build a PAK from your game data during review. Use **Merge workspace** if you need to resolve conflicts or customize the build.

**Review profile** prepares copies without changing your enabled mods. Going back discards temporary files. **Save profile** puts new PAKs in Disabled until you apply the profile. Your downloads stay in place.

**Save current** saves copies of your enabled PAKs. Each saved profile has its own folder. Saving changes records the selected installed versions and keeps earlier copies, which takes extra disk space. Older profiles that only list filenames still work. Save them again to keep copies.

Check the preview before choosing **Apply profile**. If a saved PAK differs from an installed file with the same name, the preview shows the replacement. Applying the change backs up the installed file first.

## Check a PAK

**Verify** checks the PAK contents and compares available game version information with your installation. It also looks for files and table rows that may overlap with enabled mods. An older mod may still work. Unknown means there wasn't enough information to compare. A clean check can't rule out every conflict or confirm how the mod plays.

## 🔎 Find and manage mods

Search Nexus Mods or Jimk72 / IMM by name or author in **Browse mods**. Nexus also accepts mod IDs, links and `@author`. Connect a Nexus API key for file lists and downloads. Premium accounts can download directly.

For a free Nexus account, sign in to the same account in the browser and in Variant.

1. Under **Browse mods → Nexus Mods**, open **Nexus download link** and choose **Use this manager for Nexus links**. Windows uses one manager for all games. If you use another manager, you can keep it and use manual downloads instead.
2. If prompted, choose **Open default apps**, find **NXM** and select **Variant Mod Organizer**. Come back and choose **Check again**.
3. Select your file in Variant and continue on Nexus. Finish the download steps on the site and allow the browser to open Variant. Keep the library open to use your current connection.

If the site only offers **Manual Download**, save the file and use **Downloads → Add local files**. You can also paste a temporary ICARUS link into **Nexus download link**. Keep it private.

Use **Install PAK or ZIP** in Downloads or drag installed mods between Enabled and Disabled in **Manage installed**. **Delete permanently** in Downloads and **Delete selected** in Manage installed both erase files after confirmation. Neither can be undone.

## ⚙️ Settings and local tools

- Choose from six themes and eight accent colors. Adjust text size, spacing, dashboard rows, sorting and the starting catalog.
- English is the default. **Settings** also offers Spanish, French, German, Brazilian Portuguese, Simplified Chinese and Japanese. Some messages may still appear in English.
- **PAK utilities** verifies, compares and extracts PAKs. In **Diagnostics**, open **Anti-cheat actions** to search a local journal or a copy from your server's `Saved\Logs` folder. Player names, Steam IDs and event details stay hidden until you select **Show player details**.
- Merging, profiles and diagnostics run locally. Catalogs, previews, maps, downloads and update checks use the internet. Extract portable updates into a fresh folder.

[Support](https://github.com/VariantCreator/Variant-Mod-Organizer/issues) · [Variant website](https://variantinteractivemap.org) · [Compatibility patch format for mod authors](https://github.com/VariantCreator/Variant-Mod-Organizer/blob/main/COMPATIBILITY.md)
