---
title: Atlas Data and Support Selection Since pre-2614
description: A summary of the Atlas data and support changes since the pre-2614 build. This part covers Atlas browsing, preferred servants, Craft Essence slots, Grand Servants, friend requests, and stored support images.
categories:
    - Announcements
tags:
    - atlas
    - support
    - servants
    - craft essences
    - grand servants
    - changelog
date:
    created: 2026-12-07
---

# Atlas Data and Support Selection Since pre-2614

This post is part 2 of a series about the changes since the `pre-2614` build. This part covers Atlas data, preferred support, Grand Servants, friend requests, and stored support images. [Part 1](battle-configs-and-scripts-since-pre-2614.md) covers battle configs and scripts. [Part 3](app-scripts-and-backup-since-pre-2614.md) covers the app, the other scripts, and backup.

The support screen still selects a support servant from the support list. The data that drives that selection is now different. FGA reads servant, Craft Essence, and Mystic Code data from the Atlas snapshot. The support settings also moved from one shared set to a set for each preferred servant.

<!-- more -->

## Atlas Data

The Atlas data is a snapshot from `fga-data`. It holds data for every servant, Craft Essence (CE), and Mystic Code. It also holds the translations of the names and descriptions.

The app includes a copy of the Atlas data. You can download a new release when the game adds new entries.

### Browse the Atlas

Open the Atlas from the **Support** section on the Home screen. The Atlas has three kinds: **Servant**, **Craft Essence**, and **Mystic Code**.

The list has these controls:

- **Search** finds a name, an original name, an alternate form, or an entry number. The search ignores capital letters, accents, and punctuation. It also accepts small typing errors.
- **Display options** sets the view, the sort order, and the filters.
- **List view** lists one entry per row. **Grid view** puts one face image in each tile.
- **Sort by** sets the order by entry number, name, or rarity.
- **Filters** sets the rarity, class, and type. The filters apply only while the picker is open.
- **Pin** moves an entry to the top of every list of that kind.

Tap an entry to open its detail:

| Kind | Detail |
| ---- | ------ |
| **Servant** | Face images, alternate forms, Noble Phantasm, skills, and append skills |
| **Craft Essence** | Face image, stats, and effect |
| **Mystic Code** | Icon and skills |

A servant detail opens the newest version of a skill first. A Noble Phantasm opens the base version first. A stage gate gives the ascension or costume that unlocks a skill or NP.

The Mystic Code screen has a master-icon toggle. The toggle changes the master icon between male and female for the whole app.

### Update the Atlas Data

FGA checks for a new Atlas release. When a release is available, FGA puts a **New data available** banner on the Home screen.

- Tap **Download** to get the new data.
- Tap **Skip** to hide the banner until a later release.
- Tap the close icon to hide the banner for the current session.

> [!TIP]
> **Download the Atlas data after a game update**
>
> A new game release can add servants, CEs, and Mystic Codes. Download the new Atlas release to load the new entries.

### Where FGA Uses the Atlas

| Screen | Use |
| ------ | --- |
| **Home** → **Support** | Browse the Atlas data |
| **Teams** → servant slot | Select the servant |
| **Teams** → Mystic Code | Select the Mystic Code |
| **Script Maker** → party Mystic Code | Select the Mystic Code |
| **Preferred Support** → **Add Servant** | Select a preferred servant |
| **Preferred Support** → CE slot | Select a preferred CE |

An Atlas entry stores the entry id. The entry uses the current Atlas data when the script runs.

See [Atlas Data](../../app/atlas.md).

## Preferred Support

### Multiple Preferred Servants

A config can hold several preferred servants. Each servant now has its own settings. FGA reads each support entry and selects the first entry that meets all requirements.

- **Add Servant** opens the Atlas list. To use a stored image, tap **Open support images**.
- **Use this Servant?** enables or disables a servant. A disabled servant stays in the config.
- **Load Servant**, **Load CE**, and **Load Friend** open the saved Battle Defaults entries.
- The **Battle Defaults** screen saves a servant, CE, or friend configuration for other configs. You can also apply, overwrite, or delete a saved entry there.

Preferred mode needs at least one criterion:

- One enabled preferred servant
- One configured default Craft Essence slot

Friend settings alone do not start a search. If the config has no criterion, the battle script stops with `SupportSelectionPreferredNotSet`. The config editor also reports an error and warns when you leave the config.

### Per-Servant Settings

Each preferred servant has its own settings:

| Setting | Behavior |
| ------- | -------- |
| **Auto Send Friend Request** | Sends a friend request after a battle when FGA selects this servant |
| **Max-ascended** | Accepts only a servant with the golden ascension star |
| **Skills** | Sets which of the three skills must be at level 10 |
| **Check Append Skills** | Enables the append skill level check |
| **Minimum NP Level** | Sets the minimum NP level from 1 to 5 |
| **Servant tags** | Sets the Grand servant requirement |
| **Image Template Matching** | Sets the matching method and threshold for this servant |

An Atlas servant lists each skill by name. The app opens the newest skill version first. All versions of one skill share the same requirement setting.

An Atlas servant also gives the Noble Phantasm data. The minimum NP level applies to every NP version.

> [!WARNING]
> **NP level detection works on English and Japanese only**
>
> FGA reads the NP level from the support screen. The read currently works on the English and Japanese servers. A failed read returns level 1. The read fails only when you require level 2 or higher.

### Craft Essence Slots

The preferred CE screen has three slots:

| Slot | Applies to | Contents |
| ---- | ---------- | -------- |
| **Slot 1** | Every support | One or more preferred CEs |
| **Slot 2** | Grand servants only | A bond CE requirement |
| **Slot 3** | Grand servants only | One or more preferred CEs |

Slot 2 options are **Skip**, **Any**, **Bond CE**, and **NP Charge**.

In the normal layout, a support entry with a blank CE does not match. This rule applies even when you do not configure slot 1. In the Grand layout, the blank CE check does not apply.

Each CE entry has its own **Max-limit broken** switch. The switch applies to that CE in slot 1 and slot 3.

The slot 3 picker starts with the **Mana Prism/Advanced Quest** type filter. The picker never offers bond CEs or Valentine's CEs, because the game does not accept them in slot 3.

### Image Matching

Each preferred servant and each preferred CE has its own image matching controls:

| Setting | Behavior |
| ------- | -------- |
| **Matching method** | Grayscale or color |
| **Override matching threshold** | Enables a custom threshold for that entry |
| **Matching Threshold** | Sets the threshold |

The saved threshold applies only to that entry. Other entries keep the global threshold from the Fine-tune settings.

### Default and Custom Pages

Each servant has a **Default** page and a **Custom** page for CEs and friends.

- The **Default** page uses the global preferred CEs or friends.
- The **Custom** page applies the CEs or friends to one servant only.

Your custom data stays when you return to the **Default** page.

## Grand Servant Support

Grand servants can equip three CEs. FGA handles the three slots in the preferred CE settings.

- **Slot 2** sets the bond CE requirement.
- **Slot 3** sets the third CE. Use Mana Prism shop CEs in this slot.
- **Grand Servant CE Match** sets how FGA combines the slot 1 and slot 3 results. **Match Both** requires both slots. **Match Either** requires one slot.

The control stays disabled until you configure CEs in slot 1 and slot 3.

The **Servant tags** setting sets the Grand servant requirement:

| Option | Behavior |
| ------ | -------- |
| **Any Servant** | Accepts any servant |
| **Any Grand Servant** | Accepts a Grand servant at level 100 or higher |
| **Only Grand Servant Above Level 100** | Accepts a Grand servant above level 100 |

> [!WARNING]
> **Grand Duels only**
>
> The Grand servant tag works in Grand Duels only. Use in a normal quest can return no match. FGA checks the Grand requirement on the JP server only.

See [Grand Servant Selection](../../scripts/in-battle/support/grand-servant.md).

## Friend Requests

The config-level **Auto Accept Friend Request** switch is gone. FGA now decides from the support that it picked.

FGA sends a friend request when one of these conditions is true:

- The selected servant has **Auto Send Friend Request** enabled.
- The selected CE matches the default CE configuration and you enable **Send Friend Request on Default CE Match**.

FGA rejects the request in all other cases. The default CE switch applies only when the selected servant uses the default CE configuration. A custom CE disables this path for that selection.

FGA also rejects the request when your friend list is full.

The Battle Launcher has a **Send Friend Request** override for the current server:

| Option | Behavior |
| ------ | -------- |
| **Default** | Follow the settings of the battle config |
| **Always** | Send a request on every friend request screen |
| **Never** | Reject every request |

See [Preferred Friend](../../scripts/in-battle/support/preferred-friend.md) and [Support Selection](../../battle-setup/support.md).

## Stored Support Images

The Atlas data is now the main source of support images. You do not need your own image to select a servant or CE. FGA loads the Atlas image when it needs it.

The app still supports the images that you capture on your device:

- The **Support image gallery** browses and manages stored images.
- The **Stored-image picker** selects stored images in a preferred support configuration.
- The **Support Image Maker** script captures new images from the support screen.
- You can mix Atlas entries and stored images in one preferred support configuration.
- A friend selection always uses stored friend images. The Atlas data has no friend category.

To open the stored images, tap **Open support images** in the Atlas top bar, or open the friend list from the Home screen.

A stored image can fail to match after an artwork change. Capture the servant again after the change.

> [!TIP]
> **The stored-image list is empty until you capture images**
>
> Run the [Support Image Maker](../../scripts/support-image-maker.md) before you select a stored image.

See [Atlas Data](../../app/atlas.md#stored-support-images).

## Changed Behavior

| Change | Old behavior | New behavior |
| ------ | ------------ | ------------ |
| Support images | You captured every servant and CE image | The Atlas data supplies the image |
| Skill and NP data | You read the game screen | The Atlas detail gives the data |
| Preferred servants | One shared settings set | One settings set for each servant |
| CEs and friends | One shared selection | Default and custom pages for each servant |
| Append skills 4 and 5 | JP server only | All servers |
| Friend requests | One config-level switch | One switch for each servant and one switch for the default CE |
| Support class | A **None** option | Tap the selected class again to clear it |
| CE matching | One global threshold | A threshold for each servant and CE |

The append skill read uses the Japanese server positions on every server. FGA skips the check for an entry that has the **Follow** indicator, because a follow entry uses your own append skills.

## No Longer Available

- **Extract Default Support Images.** The settings button is gone. Use the Atlas data for default images. Use **Reset Support Database** when support images do not load.
- **Auto Accept Friend Request.** Use the per-servant switch, the default CE switch, or the Battle Launcher override.
- **The support image requirement.** You can now select a servant or CE from the Atlas data without a stored image.

## Tips for Best Results

1. Download the new Atlas data after a game update.
2. Use the Atlas search and filters to find an entry fast.
3. Pin the servants and CEs that you use often.
4. Set the default CE slots before you add a servant with a custom CE.
5. Check the **Servant tags** setting for Grand Duels.
6. Capture a stored image again after an artwork change.
7. Keep the default CE friend request switch off until you need it.

## Related Documentation

- [Atlas Data](../../app/atlas.md) - Browse, search, filter, and pin entries
- [Support Selection](../../battle-setup/support.md) - Preferred support settings
- [Preferred Servant](../../scripts/in-battle/support/preferred-servant.md) - Servant filters in detail
- [Preferred CE](../../scripts/in-battle/support/preferred-ce.md) - Craft Essence slots and matching
- [Preferred Friend](../../scripts/in-battle/support/preferred-friend.md) - Friend filters
- [Grand Servant Selection](../../scripts/in-battle/support/grand-servant.md) - Grand servant detection
- [Support Image Maker](../../scripts/support-image-maker.md) - Capture stored images
- [Storage](../../app/storage.md) - Reset the support database
