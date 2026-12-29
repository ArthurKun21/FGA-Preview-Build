---
title: Library
description: Find, create, import, export, and delete battle configs. Change the server tabs and review scan results.
tags:
    - app
    - library
    - settings
    - backup
---

# Library

The **Library** lists your battle configs. Select **Create config** to add a config.
Select an existing config to open the [battle config editor](../battle-setup/config.md).

## Find a config

Select a server tab. Use **Search** to enter part of the config name.
Search ignores capitalization. **Clear search** restores the list for the tab.

- A config appears on each visible tab for a server in its **Server** setting.
- **Default** includes configs without a server and configs with at least one hidden server.
- A config can appear on **Default** and a visible server tab at the same time.
- Better FGO uses the tab of its base server.

For example, assign a config to NA and JP. If you hide JP, the config appears on **NA** and **Default**.

## Change the server tabs

1. Open **Settings → Library → Library Tabs**.
2. Use the visibility button to hide or restore NA, JP, CN, TW, or KR.
3. Drag a visible row to change the order.
4. Use **Back** to return to Settings.

You cannot hide **Default**. To move a hidden server, make it visible first.

Use **Sort Configs** in Settings or the sort control in the Library.
You can sort by name, time of last use, or number of uses, in either direction.
The Library keeps the sort order across tabs.

## Import configs

1. Open the Library menu.
2. Select the import action for the file format.
3. Select one or more files.
4. Review **Results** when the operation finishes.

| Action | Files to select |
| --- | --- |
| **Import (PB)** | Current battle configs with the `.pb` extension |
| **Import (Legacy JSON)** | Older config files. The file picker accepts `.json`, `.fga`, and `.bin`. |

Extract `.pb` files from a [backup archive](storage.md#configure-auto-backup) before you import them.
Use **Settings → Storage → Restore backup** for an app settings backup.

## Select and export configs

1. Press and hold a config to start selection mode.
2. Select each additional config.
3. Check the selection count.
4. Select **Export**.
5. Choose a destination folder.

**Select All** adds the current page of results to the selection.
**Select inverse** reverses the selection on that page. Selections can include other tabs.
Use **Cancel** to clear the selection.

> [!NOTE]
> If you use **Export** outside selection mode, FGA exports all configs. A search or server tab does not limit this export.

## Scan the folder again

Select **Rescan Battle Configs** after you change config files outside FGA.
Review **Results** for errors, additions, and removals.
If FGA detects a corrupt config when you open it, FGA deletes its Library entry but keeps the file for recovery.
Keep a copy of the file before you attempt a repair.

## Delete configs

> [!WARNING]
> A config can appear on several tabs. Deleting it affects every tab. Export a copy first if you need it later.

1. Press and hold a config.
2. Select the other configs that you want to delete.
3. Select **Delete**.
4. Check the count in the dialog.
5. Approve the deletion or cancel the operation.

See also [GitHub Backup](github-backup.md) and [History](history.md).
