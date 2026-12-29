---
title: App, Scripts, and Backup Since pre-2614
description: A summary of the app, script, and backup changes since the pre-2614 build. This part covers the Library, Settings, History, the other scripts, storage, and backups.
categories:
    - Announcements
tags:
    - app
    - library
    - settings
    - scripts
    - storage
    - backup
    - changelog
date:
    created: 2026-12-07
---

# App, Scripts, and Backup Since pre-2614

This post is part 3 of a series about the changes since the `pre-2614` build. This part covers the Library, Settings, History, the other automation scripts, storage, and backup. [Part 1](battle-configs-and-scripts-since-pre-2614.md) covers battle configs and scripts. [Part 2](atlas-data-and-support-selection-since-pre-2614.md) covers Atlas data and support selection.

The main navigation bar now has **Home**, **Library**, **Teams**, **History**, and **Settings**. The Library and the Settings screen have new tools. The backup flows are separate now, and FGA can back up your configs automatically.

<!-- more -->

## Library

The Library is the main list of battle configs. It has new controls for large config lists.

### Server Tabs

The Library shows one tab for each game server: **Default**, **NA**, **JP**, **CN**, **TW**, and **KR**.

- The **Default** tab shows every config.
- A server tab shows the configs that select that server.
- BetterFGO variants use the tab of their base server.
- You can reorder the visible tabs and hide the tabs that you do not use.
- You cannot hide the **Default** tab.

### Sort, Search, and Select

- **Sort Configs** sets the list order. The options are name A-Z, name Z-A, recently used, oldest used, most used, and least used.
- The search field filters the list by config name.
- **Select** starts a selection. You can select all items on the page, select the inverse, or tap each item.
- **Delete** deletes the selected configs after a confirmation dialog.

### Favorites

Tap the pin icon in a config to mark it as a favorite. Favorite configs show first in the Library.

See [Library](../../app/library.md).

## Settings

Settings is now one screen with seven sections:

| Order | Section | Contents |
| ----- | ------- | -------- |
| 1 | **Appearance** | Theme, app language, date and time, and overlay options |
| 2 | **Battle** | Game server, story skip, boost items, exit exceptions, and screenshots |
| 3 | **Library** | Server tabs and config sorting |
| 4 | **Storage** | Storage location, support database reset, and backups |
| 5 | **GitHub Backup** | Battle config backup to a GitHub repository |
| 6 | **Fine-tune** | Timing, similarity, and scroll settings |
| 7 | **Advanced** | Game area, permissions, and debugging |

- A tab row stays above the list. Tap a tab to scroll to that section.
- The search field filters the list by setting name. Tap a result to jump to the row.
- Every switch and selector saves its value at once. The screen has no Save button.
- The last row shows the version. Tap it to copy the debug information to the clipboard.
- A few rows apply only to Android.

See [Settings](../../app/settings.md).

### Appearance

The Appearance section controls the theme, the app language, the date and time format, and the overlay.

| Setting | Options |
| ------- | ------- |
| **App Language** | English, Japanese, Korean, Chinese (Simplified), Chinese (Traditional), and Vietnamese |
| **Theme** | Light, Dark, and Auto |
| **Overlay dim timeout** | 15 to 180 seconds. The default is 20 seconds |
| **Use relative time** | Shows a time such as "5 minutes ago" |
| **Use 24-hour format** | Shows a time such as 14:30 |
| **Date-Time Format** | Default, MM/dd/yy, dd/MM/yy, yyyy-MM-dd, and dd MMM yyyy |

The overlay buttons dim to half opacity after the timeout. The buttons stay fully visible while a script runs.

See [Appearance](../../app/appearance.md).

### Server Clock

The Home screen shows a **Server Clock** section. It shows the time on each game server and the time until the daily reset.

Tap **Server Clock** in the Appearance section to select the visible servers and their order. A hidden server moves to the bottom of the list.

### Template Overrides

A template override changes the image that FGA uses for one game element on one server. FGA then uses the image of another server for that template.

- The JP server receives game updates first. An override to JP gives your scripts the new image at once.
- An override applies to its target server only.
- BetterFGO variants follow the overrides of their base server.
- FGA reads the overrides when a script starts.
- FGA deletes an override that no longer works.

See [Template Overrides](../../app/template-overrides.md).

### Update Check and APK Links

FGA checks its GitHub releases for a newer build. The check runs at most once every 8 hours. When a newer build is available, the Home screen shows a **New version available** banner.

- Tap **Download** to open the release page. FGA does not download the update for you.
- Tap **Skip** to hide the banner for that release.
- Tap the close icon to hide the banner for the current session.

The Home screen also has an FGO APK download section. The links refresh at most once a day.
The list includes the official regional APKs and the BetterFGO links. FGA warns you about changes to the BetterFGO APKs.

## History and Session Screens

### History

**History** is a new main destination. FGA records completed automation runs, including
stops and failures. Play Button Detection and Support Image Maker do not create entries.

If you used an earlier preview with database-backed History, save any run details you
need before updating. The upgrade deletes those records and starts a new history.

| Field | Content |
| ----- | ------- |
| **Server** | The game server of the run |
| **Script** | The script that ran |
| **Start and end** | The start time and the end time |
| **Duration** | The length of the run |
| **Result** | The exit reason |

- Tap a row to open the details of the run.
- Filter the list by server and by script. You can select more than one script.
- Delete one run, the selected runs, the filtered runs, or all runs. FGA asks for confirmation.
- If History cannot read the file, tap **Retry** after resolving the storage issue. FGA
  keeps the unreadable file. While it remains unreadable, new results appear at the end
  of a run but cannot be added to History.

### Pause and Exit Screens

The pause screen and the exit screen are separate.

- The pause screen shows the session statistics and the remaining skill commands for each wave and turn.
- The exit screen shows the exit reason and the session summary.
- Both screens show the start time, the duration, and the game server. The exit screen also shows the end time.
- The session summary shows these values, among others:
    - The run count, the refills, the CE drops, the materials, and the support picks.
    - The teapots, the storm pods, the withdraw count, and the turn statistics.

See [Exit Reasons and Session Statistics](../../scripts/in-battle/script-control/auto-battle-exit-reasons.md).

## Other Scripts

### Gift Box

The Gift Box script now collects the item types that you select. The setup screen shows one card for each item type:

- Silver XP
- Gold XP
- 5-star Gold XP

The default selection is all item types. The screen keeps at least one item type selected. **Reset to default** selects all item types again. The selection is a per-server preference.

The script uses OCR to read the stack sizes. It selects only the stacks that fit your size and count limits.

See [Auto Gift Box](../../scripts/gift-box.md).

### Lottery

The Lottery settings screen uses the same item selection as the Gift Box script. **Move to Sell After Present Box** opens the sell menu when the present box fills again.

You select the spin gesture for each server: **Multi-Click**, **Long Press**, or **Mixed**. The spin click count and the long press time are global settings in the Fine-tune screen or the Lottery setup screen.

See [Auto Lottery](../../scripts/lottery.md).

### Friend Point Gacha

The script uses the 10x and 100x summon buttons. It counts each summon press as one roll.

- It handles the first summon and the daily free summon.
- It retries a connection error.
- It checks whether you have enough Friend Points before it opens the sell menu.
- When the inventory is full, it can create a CE bomb, open the sell menu, or stop.

See [Friend Point Gacha](../../scripts/friend-point-gacha.md).

### Leveling Scripts

The servant and CE leveling scripts use the game's **Auto Select** button on all servers.

- **Auto Level Servant** selects the embers and enables auto-fill when the game offers it.
- **Auto Level CE** sets the fodder filter one time and reuses it. It enables auto-fill when the game offers it.
- **Auto CE EXP Bomb** uses the same Auto Select flow and then selects the next target CE.
- **Auto Level Skills** and **Auto Level Append** monitor the materials and QP. Auto Level Append also checks the servant coins for an unlock. Both scripts stop with a report when a resource is not enough.

Auto Level Append supports append skills 4 and 5 on all servers.

See [Auto Level Servant](../../scripts/auto-level-servant.md), [Auto Level CE](../../scripts/auto-level-ce.md), [Auto CE EXP Bomb](../../scripts/auto-ce-exp-bomb.md), [Auto Level Skills](../../scripts/auto-level-skills.md), and [Auto Level Append](../../scripts/auto-level-append.md).

## Storage and Backup

The Storage section holds four parts: the storage location, the support database reset, the settings backup, and the automatic config backup.

### Storage Location

Tap **Storage Location** to select a folder. The default is the internal storage. You can select an SD card or a folder that a cloud service syncs.

When you select a new folder, FGA moves the current data to that folder. FGA disables the controls while the move runs.

### Reset the Support Database

Tap **Reset Support Database** to clear the support database and build it again. Use this control when support images do not load after a game update.

The reset runs in the background. You can use other parts of FGA while the work runs.

### Settings Backup

Tap **Create backup** to write your app settings into one JSON file. Tap **Restore backup** to apply the settings from a file.

- A backup file holds a part of your settings.
- A restore writes over the settings in the file.
- A setting that the file does not contain stays unchanged.

> [!IMPORTANT]
> **The settings backup does not include battle configs**
>
> Use the automatic config backup, GitHub Backup, or a `.pb` export for your battle configs.

### Auto Backup

Auto backup writes a zip archive with all battle configs to the `configs` folder of the storage location.

- Set the interval to **Daily**, **Every 2 days**, or **Weekly**. Select **Off** to stop the automatic backups.
- FGA keeps the last 4 archives and deletes older archives.
- FGA skips a config file that it cannot read. One damaged file does not stop the backup.
- Auto backup needs a storage location. FGA disables the controls while the location is the internal storage.
- The **Last auto backup** row shows the date and time of the last successful backup.

To restore the configs, unzip an archive and import the `.pb` files in the Library.

### GitHub Backup

GitHub Backup stores your battle configs in a GitHub repository. The configs stay on your device, and the repository holds a copy.

- Set the account name, the repository name, and a personal access token with the `repo` scope.
- FGA stores the token encrypted on the device.
- **Test connection** checks the values before the first sync.
- **Sync battle configs** compares the device with the repository. For each difference, you select a resolution. Then tap **Apply**.
- FGA does not sync in the background. A sync starts only when you open the sync screen and tap a button.
- Use a private repository. The battle configs are your own data.

See [GitHub Backup](../../app/github-backup.md).

### Config Import and Export

- **Export** writes one config as a `.pb` file.
- **Import** accepts `.pb` files, old JSON backups, and old `.fga` files.
- A rescan in the Library repairs the list after you change the files outside the app.

See [Storage](../../app/storage.md) and [Battle Config](../../battle-setup/config.md).

## Changed Behavior

| Change | Old behavior | New behavior |
| ------ | ------------ | ------------ |
| Settings backup | One JSON file with settings and configs | One JSON file with settings only |
| Config export | JSON file | `.pb` file |
| Config import | JSON files | `.pb`, JSON, and `.fga` files |
| Library | Tabs and sort only | Tabs, sort, search, and selection |
| Settings | Separate option lists | One screen with sections, tabs, and search |
| Storage location | Select a folder | Select a folder and move the current data |
| Support images | Extract the bundled images | Reset the support database or use the Atlas data |
| Gift Box | Embers only | The item types that you select |

## No Longer Available

- **JSON config export.** Use a `.pb` export. FGA still imports your old JSON backups.
- **One backup file with settings and configs.** Use the settings backup for the app settings and auto backup, GitHub Backup, or a `.pb` export for the configs.
- **Extract Default Support Images.** Use the Atlas data for default images. See [Part 2](atlas-data-and-support-selection-since-pre-2614.md).
- **The manual command editor.** See [Part 1](battle-configs-and-scripts-since-pre-2614.md).

## Tips for Best Results

1. Hide the server tabs that you do not use.
2. Set the storage location before you enable auto backup.
3. Keep one backup outside the device. Use a cloud service or a computer.
4. Check the History list after a failed run. The exit reason shows the cause.
5. Use template overrides after a game update on your server.
6. Select the item types for Gift Box and Lottery before an event.
7. Set the Auto Select filter once. Later enhancements reuse it.

## Related Documentation

- [Library](../../app/library.md) - Tabs, sorting, and config list
- [Settings](../../app/settings.md) - Settings sections and search
- [Appearance](../../app/appearance.md) - Theme, language, overlay, and date format
- [Template Overrides](../../app/template-overrides.md) - Per-server template images
- [Storage](../../app/storage.md) - Storage location and backups
- [GitHub Backup](../../app/github-backup.md) - Config backup to GitHub
- [Exit Reasons and Session Statistics](../../scripts/in-battle/script-control/auto-battle-exit-reasons.md) - Pause and exit details
- [Auto Gift Box](../../scripts/gift-box.md) - Item selection and stack filter
- [Auto Lottery](../../scripts/lottery.md) - Spin gestures and present box flow
- [Friend Point Gacha](../../scripts/friend-point-gacha.md) - Summon limits and redirects
