# Compatibility patches

## Icarus Voice and GamePad Support

Add the full Voice PAK alongside GamePad Support or a previous merge containing its menu. Choose **Auto patch** if the settings menu and dependencies match a supported Classic or Controller build. The patch works in either order. Review other conflicts separately. A different player state or UI may need a patch from the mod authors.

## Apply a patch

Add your mods and any separate patch package to **Merge workspace**, then choose **Analyze**. If the files match a patch, click **Auto patch**. Dova Locks 1.1.6 and Pickup and Move 1.0 are recognized in either order. The original files stay in place.

Use **Conflict choices** for any remaining overlaps. Choose the data value or complete asset version you want, then click **Apply choices**. Choosing one compiled version can leave out features from the other. Combining two Blueprint behaviors requires an author patch.

If a patch is unavailable, check the exact mod versions. Two patches that replace the same file differently or break each other's dependencies can't run together. Keep the patch that fits your loadout and analyze the list again.

## Package a patch for your mod

Include the compiled replacements in a PAK with an EXMOD descriptor, or in an EXMODZ. Add a `VariantAssetPatches` object to the descriptor. Keep normal EXMOD data changes in `Rows`.

| Field | What to include |
| --- | --- |
| `Schema` | The number `1`. |
| `Patches` | An array of up to 32 patch definitions. |
| `Name` | A name of 1 to 120 characters for each patch. |
| `Files` | An array of 1 to 128 replacements per patch. Each entry contains `Path`, `Sha256` and `Replaces`. |
| `Path` | The asset path relative to `Icarus/Content`, using forward slashes. |
| `Sha256` | The lowercase SHA-256 hash of the replacement file in your package. |
| `Replaces` | An array of 1 to 16 SHA-256 hashes identifying the original file revisions this replacement supports. |
| `Requires` | An optional array of up to 128 dependencies per patch. Each entry gives the `Path` and `Sha256` of a file that must be present in the finished merge. Another selected mod can supply it. |

Keep each `.uasset` or `.umap` with its companion files, including `.uexp`, `.ubulk` and `.uptnl` where present. Include changed companions in `Files` and list unchanged ones in `Requires`. Sound banks (`.bank`) and localization files (`.locres`, `.locmeta`) are separate whole files.

Use each path only once per list. Update the hashes whenever the file contents change. Include the supported mod versions and credits with your download.

The organizer checks the replacement files, the original revisions involved in each conflict and the required dependencies. It keeps matching patch declarations in the merged EXMOD descriptor so the patch remains available when you merge that PAK again.
