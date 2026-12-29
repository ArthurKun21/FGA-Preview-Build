---
title: Support Selection
description: Configure the Preferred support screen in FGA Preview. Select servants, Craft Essences, NP levels, append skills, and friends for automated farming.
tags:
    - battle
    - support
    - servants
    - configuration
---

# Support

This page describes the **Preferred** support screen. FGA uses these settings to select a support servant from the support list in the game.

## Overview

The **Preferred** screen holds the requirements for a support. FGA reads each support entry. It selects the first entry that meets all requirements.

The requirements come from three groups:

| Group | What it controls |
|-------|------------------|
| **Servants** | The servants that you accept, and the filters for each servant. |
| **Craft Essences** | The CEs that the support must equip. |
| **Friends** | The friend names that you accept. |

You can add servants and CEs from the atlas data, or from the support images on your device. An atlas entry needs no image on your device. FGA downloads the atlas images when it needs them.

The atlas data comes from the `fga-data` snapshot. The app includes a bundled copy of the snapshot. You can also download a newer release.

### Main Screen

The main screen has these controls:

- The **Support Class** picker.
- One summary card for each preferred servant.
- A **Default Preferred Craft Essences** summary card.
- A **Default Preferred Friends** summary card.
- The add button. It opens **Add Servant**, **Load Saved Servant**, **Load Saved Craft Essence**, and **Load Saved Friend**.
- The **Battle Defaults** icon in the top bar.

If you specify only a default Craft Essence, **Preferred Servants** displays **Any**.
If both lists are empty, tap **Add Servant** to open Atlas.
You can also select a default Craft Essence. Friend names alone cannot start a preferred search.

## How to Open

1. Open a **Battle Config** from the main app.
2. Tap **Support Selection**.
3. Select **Preferred** mode.
4. Tap **Preferred Support**.

> [!NOTE]
> **Preferred mode needs one criterion**
>
> Preferred mode needs at least one of these items:
>
> - One enabled servant.
> - One configured default Craft Essence slot.
>
> Friend settings only narrow an existing search. They do not start a search. If you set no servant and no CE, the battle script stops. The exit reason is `SupportSelectionPreferredNotSet`.

---

## Support Class Selection

Select the class tab that FGA searches. Tap a class icon. Tap the selected icon again to clear the class requirement. In that state, FGA searches the current tab.

| Class | Description |
|-------|-------------|
| **All** | Searches the "All" tab. |
| **Saber** | Searches only Saber supports. |
| **Archer** | Searches only Archer supports. |
| **Lancer** | Searches only Lancer supports. |
| **Rider** | Searches only Rider supports. |
| **Caster** | Searches only Caster supports. |
| **Assassin** | Searches only Assassin supports. |
| **Berserker** | Searches only Berserker supports. |
| **Extra** | Searches the Extra class (Ruler, Avenger, and similar classes). |
| **Mix** | Searches the Mix or Event tab. |

The picker does not display a **None** icon. To clear the class requirement, tap the selected class again.

### Also check the All class

When you enable **Also check the All class** and you select a class, FGA also searches the "All" tab. It opens the "All" tab after it finds no match in the class tab.

> [!NOTE]
> This option does not apply when you clear the class, **All**, or **Mix**.

### Atlas Class Filter

When you tap **Add Servant**, the atlas list starts with the class filter for the selected support class. You can change the filter in the **Display options** screen.

### Friend Requests After Battle

After a battle, FGO can display the friend request screen. FGA then sends or rejects the request:

- FGA sends the request when the selected servant has **Send Friend Request** enabled.
- FGA also sends the request when the selected CE matches the default CE configuration and you enable **Send Friend Request on Default Craft Essence Match**.
- Otherwise, FGA rejects the request.

FGA always rejects the request when your friend list is full.

The **Send Friend Request** setting in the Battle Launcher can override this behavior for the current server. See [Battle Launcher](launcher.md).

---

## Preferred Servants

### Add a Servant From the Atlas

1. Tap the add button.
2. Tap **Add Servant**. The atlas list opens.
3. Find the servant in the list.
4. Tap the servant. The app adds the servant and opens its detail screen.

The atlas list contains the servants from the `fga-data` snapshot.

### Atlas List Options

The top bar of the atlas list has a search field and two action icons.

| Control | Function |
|---------|----------|
| Search field | Filters the list by name. |
| **Display options** | Opens the view, sort, and filter options. |
| **Open support images** | Opens the support images that you stored on your device. |

The **Display options** screen has three sections.

| Section | Options |
|---------|---------|
| **View** | **List view** or **Grid view**. |
| **Sort by** | **No. low to high**, **No. high to low**, **Name A–Z**, **Name Z–A**, **Rarity low to high**, or **Rarity high to low**. |
| **Filters** | Rarity chips, class chips for servants, and type chips for Craft Essences. Tap **Clear All** to clear every filter. |

- The search text applies to the current picker.
- The filters are in memory only. The app does not save them.
- The view mode and the sort order persist for each kind.

### Add a Servant From Stored Support Images

1. Tap the add button.
2. Tap **Add Servant**. The atlas list opens.
3. Tap **Open support images** in the top bar.
4. Tap a servant entry. The app adds the servant and opens its detail screen.

- The app disables an entry after you add it. The app does not add it a second time.
- Tap the chevron at the end of an entry to open its stored image view.
- Tap the back button to return to the atlas list.

> [!TIP]
> **Image source**
>
> For a stored image, capture the servant with **Support Image Maker** first.
> For an Atlas entry, FGA obtains the images from Atlas.

### Servant Detail Screen

The app opens the servant detail screen after it adds a servant.

- An atlas servant has a carousel of face images. The app loads these faces from the atlas data. The settings also include skill, Noble Phantasm, and append skill data from the atlas snapshot.
- An image servant has a carousel of your stored support images.

The top bar has two actions:

- The **Battle Defaults** icon. It opens the battle defaults screen for this servant.
- The delete icon. It deletes the servant from this config.

### Servant Settings

Each servant has its own settings. Open the servant card to change them. Some settings depend on the servant type.

| Setting | Behavior |
|---------|----------|
| **Use this servant** | Enables or disables this servant. A disabled servant stays in the config. FGA does not search for it. |
| **Send Friend Request** | Sends a friend request after a battle when FGA selects this servant. |
| **Max Ascension** | Accepts only servants with the golden ascension star. |
| **Skills** | Sets which of the three skills must be at level 10. An atlas servant displays each skill by name. A stored-image servant displays the row as **Max Skills**. |
| **Check Append Skills** | Enables the append skill level check. |
| **Minimum NP Level** | Sets the minimum NP level from 1 to 5. |
| **Servant tags** | Sets the Grand servant requirement. This setting appears only on servers that support Grand servants. |
| **Image Template Matching** | Sets the image matching mode and threshold for this servant. |

#### Skills

Set which of the three skills must be at level 10. The layout depends on the servant type.

- An atlas servant displays one row for each skill. The row displays the skill icon, the skill name, and the skill description from the atlas data. Tap the row to change the requirement for that skill.
- A stored-image servant displays one row with a button for each of the three skills. Tap a button to change the requirement for that skill.

| Display | Meaning |
|---------|---------|
| **10** | The skill must be maxed at level 10. |
| **X** | The skill level does not matter. |

For example, `10 / X / 10` means that skills 1 and 3 must be maxed. Skill 2 can be at any level.

> [!NOTE]
> **Skill versions**
>
> A servant can have more than one version of the same skill. FGO upgrades skills in rank-up quests.
>
> An atlas servant displays each version as a tab. The tab name is the skill name. The app opens the newest version first.
>
> All versions of one skill share the same 10 or X setting.

The summary badge has the same value. For example, the badge is `X / X / X` when you set no skill requirement.

#### Check Append Skills

Enable **Check Append Skills** to check append skill levels. The editor has five append skill rows. Tap a row to require that append skill at level 10.

- An atlas servant displays the append skill name and description from the atlas data.
- A stored-image servant displays a generic name and description for each row.
- The row displays `10` when you require that append skill.
- The row displays `X` when you do not require that append skill.
- The summary badge displays **Any** when the switch is off.

> [!NOTE]
> **How FGA reads append skills**
>
> The support list displays either the skill levels or the append skill levels.
>
> FGA switches the list to the append display, reads the levels under one screen snapshot, and then switches back to the skill display.
>
> FGA reads the five append skill level icons at the Japanese server positions on every server.
>
> FGA skips the check for an entry that has the **Follow** indicator. A follow entry has your own append skills, which do not apply.

#### Minimum NP Level

Set the minimum NP level. FGA accepts a servant when its NP level is equal to or above this value.

The layout depends on the servant type:

- An atlas servant displays the NP data from the atlas snapshot. Each NP row displays the card icon, the NP name, and the NP description. A servant can have more than one NP version. The app displays each version as a tab and opens the newest version first. The **Minimum NP Level** selector below the tabs applies to every version.
- A stored-image servant displays the selector only.

FGA checks the NP level with these rules:

- Level 1 accepts any servant. FGA does not read the NP text.
- FGA reads the NP level from a different region in the Grand layout.
- A failed text read returns level 1. A failed read fails only when you require level 2 or higher.

> [!NOTE]
> **The NP level matches the setting but FGA did not select the servant**
>
> Optical character recognition (OCR) can read the NP level incorrectly.
>
> The move from Tesseract to PaddleOCR improved the read accuracy.

> [!WARNING]
> **NP text format**
>
> FGA looks for a level marker such as `Lv.` followed by a number.
> The text format can vary by server. Test the filter before you start a long session.
>
> If the game uses a different format, [report the problem](https://github.com/ArthurKun21/FGA-Preview-Build/issues/new?template=feature_request.yml).

#### Grand Servant

The selector title is **Servant tags**.

| Option | Behavior |
|--------|----------|
| **Any Servant** | Accepts any servant. |
| **Any Grand Servant** | Accepts a Grand servant at level 100 or higher. |
| **Only Grand Servant Above Level 100** | Accepts a Grand servant above level 100. |

> [!WARNING]
> The Grand servant tag currently works in **Grand Duels** only. Use in a normal quest can return no match.

FGA treats an entry as a Grand servant when it finds the Grand CE logo on that entry. FGA also treats an entry as a Grand servant when you set this option, or when the CE configuration uses a Grand slot.

- On a server without Grand support, this option has no effect.
- FGA checks the Grand requirement on the JP server only.

### Default and Custom CE and Friend Pages

Each servant has a **Default** page and a **Custom** page for CEs and friends. Tap the toggle at the top to change the page. The app saves your choice. Your custom data stays when you return to the **Default** page.

- The **Default** page uses the global preferred CEs or friends.
- The **Custom** page applies the CEs or friends to this servant only.

---

## Preferred Craft Essences

### Default CE and Custom CE

- **Default Preferred Craft Essences** - The app applies these CEs to every servant.
- **Custom Preferred Craft Essences** - The app applies these CEs to one servant only.

### CE Slots

| Slot | Applies to | Contents |
|------|------------|----------|
| **Slot 1** | Every support | One or more preferred CEs. |
| **Slot 2** | Grand servants only | A bond CE requirement. |
| **Slot 3** | Grand servants only | One or more preferred CEs. |

On a server without Grand support, slot 1 has no heading. Slot 2, slot 3, and **Grand Servant CE Match** do not appear.

When a slot has CEs, the button text changes from **Add Preferred Support** to **Update Preferred Support**.

#### Slot 1

1. Tap **Add Preferred Support** in slot 1.
2. Select a CE from the atlas list. To use a stored image, tap **Open support images**.
3. Tap the CE.

- In the normal layout, a support entry with a blank CE does not match.
- This rule applies even when you do not configure slot 1.
- In the Grand layout, the blank CE check does not apply.

#### Slot 2 (Bond CE)

| Option | Behavior |
|--------|----------|
| **Skip** | Does not check slot 2. |
| **Any** | Accepts any bond CE. |
| **Bond CE** | Accepts a regular bond CE only. |
| **NP Charge** | Accepts an NP charge bond CE only. |

#### Slot 3

1. Tap **Add Preferred Support** in slot 3.
2. Select a CE from the atlas list. To use a stored image, tap **Open support images**.
3. Tap the CE.

Use [Mana Prism shop CEs](https://fategrandorder.fandom.com/wiki/Category:Shop_Craft_Essences) in slot 3.

When you open the atlas list from slot 3, the app applies the **Mana Prism/Advanced Quest** type filter first.

- The **Mana Prism/Advanced Quest** chip starts selected in the **Display options** screen.
- The list contains only CEs of the selected types. You can change the types in the **Display options** screen.
- The list never offers bond CEs or Valentine's CEs. The game does not accept these CEs in slot 3.
- The pre-applied filter is not persistent. The slot 1 atlas list starts with no type filter.

### Max Limit Break (MLB)

Each CE entry has its own **Max Limit Break** switch. Enable the switch to require the MLB star for that CE.

- The switch applies to that CE only.
- The switch applies to that CE in slot 1 and in slot 3.

### CE Matching

Each CE entry has its own **Image Template Matching** controls.

| Setting | Behavior |
|---------|----------|
| **Matching method** | Sets the matching mode for that CE. |
| **Override matching threshold** | Enables a custom matching threshold for that CE. |
| **Matching Threshold** | Sets the threshold. Tap the reset control to return to the mode default. |

See [Image Matching](#image-matching) for the mode and threshold details.

### Grand Servant CE Match

This setting decides how FGA combines the slot 1 result and the slot 3 result. The setting applies to the default CE and to each custom CE.

| Option | Behavior |
|--------|----------|
| **Match Both** | Slot 1 and slot 3 must both match your preferred CEs. |
| **Match Either** | Slot 1 or slot 3 must match your preferred CEs. |

> [!NOTE]
> The control stays disabled until you configure CEs in slot 1 and slot 3. An empty slot always matches. So **Match Either** with an empty slot would pass without a real match.

### Send Friend Request on Default Craft Essence Match

This switch is in the default CE screen. It controls the friend request that follows a default CE match.

- The switch is off by default.

When FGA selects a support that uses the default CE, and the selected CE matches your default configuration, FGA sends the friend request. When the selected servant uses a custom CE, this switch has no effect on that selection.

---

## Friend Selection

### Default Friend and Custom Friend

- **Default Preferred Friends** - The app applies these friend settings to every servant.
- **Custom Preferred Friends** - The app applies these friend settings to one servant only.

Each servant has a **Default** page and a **Custom** page for friends, the same as the CE pages.

### Friends Only

Enable this switch to accept only supports from players on your friends list. FGA then rejects every support that is not from a friend.

> [!NOTE]
> The friend names apply only when **Friends Only** is on. When the switch is off, FGA ignores the stored names and accepts any player.

### Preferred Friends

1. Tap **Add Preferred Support** in the friend section. When the list has names, the button text is **Update Preferred Support**.
2. Select one or more friend names. Each tap adds or deletes the friend name.
3. Tap the back button to return to the friend editor.

FGA requires a match on one of these names. When you set no name, FGA applies the **Friends Only** gate only.

- To delete a friend from the config, tap the X on the friend row.
- To open the stored image view, tap the friend row.
- In the stored image view, you can mark an image as a favorite, rename a friend image, or delete an image.

---

## Battle Defaults

Battle Defaults is a shared store of preferred support configurations. The app stores the entries outside the battle config. Every battle config can use them.

The store has three groups: servants, Craft Essences, and friends. The browser titles them **Saved Servants**, **Saved Craft Essences**, and **Saved Friends**. The settings are the same as on the preferred support pages.

### Open the Defaults Screens

| Entry point | Result |
|-------------|--------|
| Top bar icon on the servant detail screen | Opens the defaults screen for that servant. |
| Top bar icon on the default CE screen | Opens the defaults screen for the default CEs. |
| Top bar icon on the default friend screen | Opens the defaults screen for the default friends. |
| Top bar icon on the Preferred Support screen | Opens the browser with every group. |
| **Load Saved Servant**, **Load Saved Craft Essence**, or **Load Saved Friend** in the add menu | Opens the browser with one group only. |

### Save a Configuration

1. Configure the servant, the default CEs, or the default friends.
2. Open the matching defaults screen.
3. Tap **Save to Battle Defaults**.

The app stores the configuration as a new entry.

- You can save more than one entry for the same servant or selection. The entries become variations of one configuration.
- When an exactly equal entry is already stored, the app saves nothing and reports a duplicate.

> [!TIP]
> **Reuse a configuration in another battle config**
>
> Save the configuration once. Open the same defaults screen from another battle config. Tap **Apply**.

### Apply, Overwrite, and Delete an Entry

The defaults screens offer three actions on each entry of your current configuration.

| Action | Behavior |
|--------|----------|
| **Overwrite** | Replaces the saved entry with your current configuration. The app asks for confirmation. The entry keeps its position. |
| **Apply** | Applies the entry to this battle config. The app then opens the detail screen of the configuration. |
| **Delete** | Deletes the entry. The app asks for confirmation. |

- For a servant, **Apply** replaces the settings of the configured servant with the entry.
- For CEs or friends, **Apply** replaces the default configuration with the entry.
- **Overwrite** appears only on the variations of your current configuration. On the CE and friend screens, **Overwrite** appears only when you set a current configuration.
- The CE and friend defaults screens also list **Other Saved Configurations**. These entries offer **Apply** and **Delete** only.

### The Defaults Browser

The browser lists every saved entry. Tap an entry to load it into this battle config.

- When you set a current CE or friend configuration, the app first asks for confirmation.
- A servant that is already in the config has the note **Already in this battle configuration**. The app does not add it a second time.
- Each entry also has a **Delete** action.

> [!NOTE]
> **Images are not part of an entry**
>
> The app saves names and settings only. An atlas entry loads its images from the atlas data. An entry from your stored support images loads its images from your device.

---

## Image Matching

Each servant and each CE entry has its own matching settings. The settings apply to that entry only. The screen displays these settings as **Image Template Matching**.

### Matching Mode

| Mode | How it works | Default similarity |
|------|--------------|--------------------|
| **Grayscale** | Converts both images to grayscale and uses normalized correlation. A higher score is better. | 80 percent |
| **Colored** | Keeps both images in color and uses normalized squared difference. A lower difference is better. | 95 percent |

- The slider sets a similarity value as a percent.
- The **Grayscale** range is 50 to 100 percent.
- The **Colored** range is 80 to 100 percent.
- A higher value requires a closer match in both modes.

### Threshold Override

Enable **Override matching threshold** to set a custom threshold. Then drag the slider.

- The slider range depends on the mode.
- Tap the reset control to return to the default similarity of the mode.
- A mode change resets the threshold to the default of the new mode.
- The summary badge displays the custom threshold when the override is on.

> [!TIP]
> **When to change the threshold**
>
> Lower the threshold when FGA cannot find an entry that you can see on the screen.
>
> Raise the threshold when FGA selects the wrong entry.
>
> Test a change on one quest before you start a long farming run.

---

## Manage stored images

Use the [Support Gallery](../app/support-gallery.md) to inspect images, mark favorites, rename friends, or delete files.
In a selector, use the arrow to inspect the entry before you select it.
If the entry no longer exists, return to the list. For a temporary load error, tap **Retry** when available.

## Support Image Maker

Entries from the atlas data need no image on your device. Entries from your stored images do.

### Create Support Images

1. Navigate to the **Support Selection** screen in FGO.
2. Start the **Support Image Maker** script.
3. Tap each servant, CE, or friend that you want to save.
4. The app saves the images on your device.

### Image Storage Location

The app stores the images in your FGA support images folder:

- Servants: `support/servant/`
- Craft Essences: `support/ce/`
- Friends: `support/friend/`

---

## How Support Selection Works

```mermaid
flowchart TD
    A[Start support selection] --> B[Preload support images]
    B --> C[Open the selected class tab]
    C --> D[Scan the visible support list]
    D --> E{Entry meets every requirement?}
    E -->|Yes| F[Add the entry to the match list]
    E -->|No| G[Read the next entry]
    F --> G
    G --> H{More entries?}
    H -->|Yes| E
    H -->|No| I{Match list empty?}
    I -->|No| J[Run the append-skill check once]
    J --> K{Match remains?}
    K -->|Yes| L[Select the first match]
    K -->|No| M[Continue the search]
    I -->|Yes| M
    M --> N{At the bottom of the list?}
    N -->|No| O[Scroll down]
    O --> D
    N -->|Yes| P{Also check the All class applies?}
    P -->|Yes| Q[Open the All tab]
    Q --> D
    P -->|No| R{Refresh limit reached?}
    R -->|No| S[Refresh the list]
    S --> D
    R -->|Yes| T[Fallback selection or exit]
```

### Image Preloading

FGA loads the support images once at the start of a run. This includes the atlas images for atlas entries. The load happens before FGA opens the support screen, so a load error appears early.

### Append Skill Check

FGA reads each entry under one screen snapshot. It collects the matches that need an append skill check, and then it checks those entries in one pass. It switches the list to the append display once, reads every level, and switches back.

---

## Matching Priority

FGA collects matches in screen order from top to bottom. The first match wins.

- The servant order in your config only decides which servant an entry belongs to.
- When more than one servant can match the same entry, the first servant in your config wins.

### Match Requirements

A support must meet all of these conditions before FGA selects it:

1. **Friend gate** (when **Friends Only** is on)
2. **Grand servant check** (on a JP server, when you set a Grand option)
3. **Servant image match** (when you configure servants)
4. **Max Ascension** (when enabled for that servant)
5. **Skills** (when you set a skill requirement for that servant)
6. **NP level** (when you set a minimum NP level above 1 for that servant)
7. **Craft Essence match** (slot 1, and slots 2 and 3 in the Grand layout)
8. **Friend names** (when **Friends Only** is on and you set names)
9. **Append skills** (when **Check Append Skills** is on and you set rows)

---

## Tips for Effective Configuration

### For Faster Matching

1. **Use specific class tabs** - A class reduces the search space.
2. **Enable Also check the All class** - This option gives a fallback when the class tab has no match.
3. **Do not over-specify** - Each extra requirement reduces the number of matches.

### For Reliable Matching

1. **Use clear images** - Use atlas entries, or make sharp support images with the Support Image Maker.
2. **Update images after ascension** - Capture a servant again after its artwork changes.
3. **Add multiple servants** - Fallback options prevent a failed selection.
4. **Keep the filters per servant** - Set the filters on each servant, not on all servants.

### For Events

1. **Look for event CEs** - Many farming supports carry event bonus CEs.
2. **Use the Mix tab** - Event supports often appear in the Mix or Event class tab.
3. **Temporarily disable MLB** - Early in an event, MLB CEs are rare.

---

## Troubleshooting

### FGA does not select a support

- Check the images. Make sure that the servant and CE images are correct.
- Check the class tab. Make sure that you search the correct class.
- Relax the requirements. Disable **Max Ascension**, **Skills**, or the NP level check.
- Check the **Max Limit Break** switch. Disable the MLB requirement when a support may not have it.
- Check the per-servant filters. Each servant has its own filters.
- Check **Friends Only**. Disable it when you do not need friends only.

### Script stops with "SupportSelectionPreferredNotSet"

- Add at least one enabled servant, or configure one default Craft Essence slot.
- Friend names alone do not start a search.

### Script keeps refreshing the list

- FGA found no matching support.
- Add more servant or CE options.
- Check whether your requirements are too strict.

### Wrong support selected

- Your images can match more than one servant.
- Capture more specific images.
- Add extra filter requirements.
- Raise the matching threshold.

### The atlas list has no servant or CE

- Download the atlas data snapshot first.
- Check the search text and the filter chips.
- Check the type filter. Slot 3 applies the Mana Prism/Advanced Quest filter before you open the **Display options** screen.
- Reload the atlas data from the app settings.

### Grand Servant features do not appear

- Grand Servant is a JP server feature.
- Make sure that your Battle Config uses a JP server.

---

## Related Documentation

- [Atlas Data](../app/atlas.md) - Browse atlas entries and select them in this screen
- [Auto Battle](../scripts/in-battle/auto-battle.md) - Overall battle automation
- [Support Image Maker](../scripts/support-image-maker.md) - Create support images
- [Preferred Servant](../scripts/in-battle/support/preferred-servant.md) - Servant filters in detail
- [Preferred CE](../scripts/in-battle/support/preferred-ce.md) - Craft Essence filters in detail
- [Preferred Friend](../scripts/in-battle/support/preferred-friend.md) - Friend filters in detail
- [Grand Servant](../scripts/in-battle/support/grand-servant.md) - Grand Servant detection and handling
