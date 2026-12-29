---
title: Atlas Data
description: Browse the FGA Preview atlas data for servants, Craft Essences, and Mystic Codes. Search, filter, pin entries, and select them in teams, scripts, and support settings.
tags:
    - app
    - atlas
    - servants
    - craft-essences
    - mystic-codes
    - support
    - images
---

# Atlas Data

## Overview

The app uses the atlas data to display game information and to select entries. The atlas data is a snapshot from `fga-data`. It holds data for every servant, Craft Essence (CE), and Mystic Code. It also holds the translations of the names and descriptions.

The app includes a copy of the atlas data. When a new release is available, you can download it. See [Update the atlas data](#update-the-atlas-data).

The atlas has two parts in the app:

| Part | Function |
| ---- | -------- |
| Atlas list | Search, filter, sort, and select entries. |
| Atlas detail | Display the data of one entry and let you pin it. |

You can use the atlas in two ways:

- Browse the data from the Home screen or the desktop navigation rail.
- Select an entry in Teams, Script Maker, or Preferred Support.

The app also keeps the older selection method. You can select a support servant or CE from support images on your device. See [Stored support images](#stored-support-images).

> [!NOTE]
> **Tap and click**
>
> This guide uses "tap" for a touch action. On the desktop app, use a mouse click.

## Open the atlas

### Android

1. Open **Home**.
2. Find the **Support** section.
3. Tap **Servant**, **Craft Essence**, or **Mystic Code**.

### Desktop

Use the **Servant**, **Craft Essence**, and **Mystic Code** items in the navigation rail.

### Layout

On a phone, tap an entry to open its detail. The detail covers the list. Tap the back button to return to the list.

On a wide window, the list and the detail are side by side. You do not need to return to the list.

## Browse the atlas list

The list displays one entry per row. In grid view, the list displays one face image per tile.

A row displays these items:

- The face image.
- The name.
- The original name, when it is different from the name.
- The entry number, as `No.<number>`.
- The class and rarity for a servant.
- The class icon for a servant.

### Search the list

The search field is in the top bar. The placeholder names the atlas kind, such as **Servant**. Tap the clear icon to delete the search text.

The search finds these items:

- The name.
- The original name.
- The name of an alternate form of a servant.
- The entry number. Type `100` or `No.100`.

The search ignores capital letters, accents, and punctuation. It also accepts small typing errors. For example, `scathach` finds `Scáthach`.

Pinned entries come first. Exact matches come before fuzzy matches.

### Change the view

1. Tap **Display options** in the top bar.
2. Select **List view** or **Grid view**.

The app saves the view for each atlas kind.

### Sort the list

Open **Display options** and select a sort order:

| Sort order | Result |
| ---------- | ------ |
| No. low to high | Lowest entry number first. |
| No. high to low | Highest entry number first. |
| Name A–Z | Names in alphabetical order. |
| Name Z–A | Names in reverse alphabetical order. |
| Rarity low to high | Lowest rarity first. |
| Rarity high to low | Highest rarity first. |

The app saves the sort order for each atlas kind. Mystic Codes have no rarity. They keep their natural order when you select a rarity sort.

### Filter the list

Open **Display options** and select the filter chips. The available filters depend on the atlas kind.

| Kind | Filters |
| ---- | ------- |
| Servant | **Rarity**, **Class**, and the **Extra** class groups. |
| Craft Essence | **Rarity** and **Type**. |
| Mystic Code | No filters. The panel has only **View** and **Sort by**. |

- The **All** class chip clears the class filter.
- The **Extra I**, **Extra II**, and **Extra** chips select or clear a group of classes.
- Tap **Clear All** in the **Filters** header to clear all filters.

The app does not save the filters. They apply only while the picker is open.

## Read the data of an entry

Tap an entry in the atlas list to open its detail.

### Servant detail

The servant detail displays these sections:

| Section | Content |
| ------- | ------- |
| Header | Face image, name, original name, entry number, class, and rarity. |
| Alternate forms | One tab for each linked form of the servant. |
| **Noble Phantasm** | The card type, name, stage gates, and description. |
| **Skills** | The skill icon, name, cooldown, stage gates, and description. |
| **Append Skills** | The append skill name, icon, and description. |

A stage gate gives the ascension or costume that unlocks the skill or NP.

- When the original name is different, the app displays it below the name.
- The app opens the newest version of a skill first.
- For a Noble Phantasm (NP), the app opens the base version first.
- A skill can have a choice or a transform line. The line gives the selectable options or the target servant.

### Craft Essence detail

The CE detail displays these sections:

| Section | Content |
| ------- | ------- |
| Header | Face image, name, original name, entry number, and rarity. |
| Stats | **COST**, **ATK**, and **HP**. |
| **Skills** | The effect name and description. |

### Mystic Code detail

The Mystic Code detail displays these sections:

| Section | Content |
| ------- | ------- |
| Header | Icon, name, original name, and entry number. |
| **Skills** | The skill icon, name, cooldown, and description. |

The top bar has a master-icon toggle. The toggle changes the master icon between male and female. The app saves the choice and applies it to every screen.

### Pin an entry

1. Open the entry in the atlas detail.
2. Tap the pin icon in the top bar.

The tooltip of the pin icon is **Favorite**. A pinned entry has the filled pin icon.

The app lists pinned entries first in every atlas list of that kind. The app keeps the pin after you close the screen.

## Where the app uses the atlas

The app uses the same atlas list in these screens:

| Screen | Function |
| ------ | -------- |
| **Home** → **Support** | Browse the atlas data. |
| **Teams** → servant slot | Select the servant for the slot. |
| **Teams** → Mystic Code | Select the Mystic Code for the team. |
| **Script Maker** → party Mystic Code | Select the Mystic Code for the script party. |
| **Preferred Support** → **Add Servant** | Select a preferred servant. |
| **Preferred Support** → CE slot | Select a preferred CE. |

- In Teams and in the script party, the current entry has a highlight.
- The preferred servant picker starts with the class filter of the selected support class.
- The preferred CE picker for slot 3 starts with the **Mana Prism/Advanced Quest** type filter.
- An atlas entry stores the entry id. The entry uses the current atlas data when the script runs.

## Update the atlas data

The app checks for a new atlas release. You can download it when it is available.

### Android

1. Open **Home**.
2. Find the banner **New data available**.
3. Tap **Download**.

The banner has two more actions:

| Action | Result |
| ------ | ------ |
| **Skip** | Hides the banner until a later release. |
| Close icon | Hides the banner for this session. The banner returns at the next app start. |

### Desktop

The app checks for a new atlas release in the background. It downloads the release automatically.

> [!TIP]
> **Update the atlas data after a game update**
>
> A new game release can add servants, CEs, and Mystic Codes. Download the new atlas release to display the new entries.

## Stored support images

Use the [Support Gallery](support-gallery.md) to manage images on your device.
You can combine these images with Atlas entries in one config.

The app has two parts for stored support images:

| Part | Function |
| ---- | -------- |
| Support image gallery | Browse, search, and manage stored support images. |
| Stored-image picker | Select stored support images in a preferred support configuration. |

### Open the stored support images

You can open the stored support images from these screens:

| Screen | Action |
| ------ | ------ |
| **Home** → **Support** → **Friend** | Open the stored friend images. |
| Atlas servant list | Tap **Open support images** in the top bar. |
| Atlas CE list | Tap **Open support images** in the top bar. |
| Preferred Support picker | Tap **Open support images** in the atlas top bar. |
| Desktop navigation rail | Select the servant, CE, or friend category under Support. |

Mystic Codes have no stored support images. The app does not display the **Open support images** action for Mystic Codes.

### Browse and select stored support images

The stored-image list has a search field in the top bar. The search matches the entry name.

In a picker, selected entries come first. Then entries that you marked as favorite. Then the entry name, in alphabetical order.

The result of a tap depends on the screen:

| Screen | Result |
| ------ | ------ |
| Support image gallery | Tap the row or the chevron to open the images of the entry. |
| Preferred Support, servant picker | Tap the row to add the servant. The app opens the servant detail. |
| Preferred Support, CE picker | Tap the row to toggle the CE selection. |
| Preferred Support, friend picker | Tap the row to toggle the friend selection. |

- The list marks an added servant as disabled. The app does not add the same servant again.
- Tap the chevron to open the stored image view. Tap the back button to return to the picker.
- When the list has no entry, the app displays **No supports found**.

> [!TIP]
> **Create the images first**
>
> The stored-image list is empty until you capture support images. Use the [Support Image Maker](../scripts/support-image-maker.md) to capture them.

### Manage stored support images

Open an entry in the support image gallery to manage it.

| Control | Result |
| ------- | ------ |
| Favorite switch | Sorts the entry above entries that are not favorite. |
| Image row | Displays one stored image of the entry. |
| Delete icon | Deletes one image. The app asks for confirmation. |
| Edit icon | Renames a Friend entry and its image file. |

- An entry can hold more than one image.
- The app deletes the entry when you delete its last image. The screen returns to the list.
- Only a Friend entry has a name that you can change.

### Make stored support images

1. Open the **Support Selection** screen or the friend list in the game.
2. Start the **Support Image Maker** script.
3. Tap each support servant, CE, or friend that you want to save.
4. Enter a name for each image.
5. Select **Save**.

The app stores the images in the support images folder:

| Kind | Folder |
| ---- | ------ |
| Servant | `support/servant/` |
| Craft Essence | `support/ce/` |
| Friend | `support/friend/` |

For more information, see [Support Image Maker](../scripts/support-image-maker.md).

> [!WARNING]
> **Capture the image again after an artwork change**
>
> A new ascension or costume can change the servant artwork. The old image can then fail the match. Capture the servant again after the change.

### Use both ways together

You can use atlas entries and stored support images in one preferred support configuration.

- In the atlas picker, tap **Open support images** to change to the stored-image picker.
- Tap the back button in the stored-image picker to return to the atlas picker.
- The app saves the type of each entry: atlas data or stored support image. An atlas entry uses the atlas images. A stored-image entry uses the images on your device.
- Your friend selection always uses stored friend images. The atlas data has no friend category.

### Compare the two ways

| Question | Atlas data | Stored support images |
| -------- | ---------- | --------------------- |
| Do you need your own image? | No. The app loads the atlas image. | Yes. Capture the image first. |
| Do the images change after a game update? | Yes. Download the new atlas release. | No. Capture the image again. |
| Can you select a friend? | No. | Yes. |
| Which filters are available? | Rarity, class, and type. | Search by name only. |
| What data does the detail display? | Skills, NP, append skills, and stats. | The stored images. |
| Does it work without a network? | FGA stores Atlas data locally. It needs a connection for images that it has yet to download. | Yes. The images are on your device. |

## Troubleshooting

| Problem | Solution |
| ------- | -------- |
| The atlas list is empty | Download the atlas data. Then check the search text and the filters. Tap **Clear All**. |
| A face image does not load | Check the network connection. The app loads face images from the atlas server. |
| An atlas entry is missing | The atlas release can be older than the game. Download a new atlas release. |
| A servant has no alternate-form tabs | The atlas data has no linked alternate forms for that servant. |
| The update banner is gone | The close icon hides the banner for this session. **Skip** hides it until a later release. |
| The stored-image list is empty | Create the images with the [Support Image Maker](../scripts/support-image-maker.md). |
| A stored image does not match | Capture the image again. You can also change the matching threshold in the config. |
| The list disables a stored servant | The servant is already in the preferred support configuration. |
| I cannot rename a stored entry | Only Friend entries have a name that you can change. |
| **Open support images** is not visible | Mystic Codes have no stored support images. The button appears only when the screen offers stored support images. |

## Related Documentation

- [Support Selection](../battle-setup/support.md) - Configure preferred servants, CEs, and friends
- [Preferred Servant](../scripts/in-battle/support/preferred-servant.md) - Servant filters in detail
- [Preferred CE](../scripts/in-battle/support/preferred-ce.md) - Craft Essence filters in detail
- [Preferred Friend](../scripts/in-battle/support/preferred-friend.md) - Friend filters in detail
- [Support Image Maker](../scripts/support-image-maker.md) - Create stored support images
- [Appearance](appearance.md) - Set the app language
- [Storage](storage.md) - Storage location, support database reset, and backup
