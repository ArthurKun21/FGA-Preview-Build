---
title: Materials Selection
description: Set the materials that FGA tracks in a farming session. Set a count for each material. FGA stops the script when an enabled material reaches its count.
tags:
    - battle
    - materials
    - farming
    - configuration
---

# Materials Selection

The Materials screen sets the materials that FGA tracks for one battle config. FGA counts the drops of each enabled material. FGA stops the script when one enabled material reaches its **Count**.

## Overview

Fate/Grand Order materials have three rarities. The Materials screen has one tab for each rarity.

| Tab        | Examples in this tab                                                                                                                              |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Copper** | Common items, such as Proofs, Bones, Fangs, Dust, Chains, Stingers, Fluids, Stakes, and Gunpowder. Blue skill gems for all classes are also here.   |
| **Silver** | Common items, such as Seeds, Ghost Lanterns, Crystals, Jewels, Feathers, Gears, and Pages. Class pieces and red skill gems are also here.          |
| **Gold**   | Rare items, such as Claws, Hearts, Dragon Scales, and Spirit Roots. Class monuments and gold skill gems are also here.                             |

FGA stores three values for each tracked material.

| Value             | What it does                                                                     |
| ----------------- | -------------------------------------------------------------------------------- |
| **Count**         | The number of drops that FGA must still find for this material.                  |
| **Default Count** | The count that FGA restores when the **Count** reaches zero.                     |
| **Enabled**       | Whether FGA counts this material. FGA does not scan a disabled material on the drop screen. |

## Open the Materials Screen

1. Open a battle config in the Library.
2. Go to the Farming section.
3. Tap the **Materials** card.

## Key Features

### Two Panes

The screen has a main list and an edit pane.

- On a wide window, the main list and the edit pane show side by side.
- On a narrow window, the edit pane replaces the main list. Tap the back arrow in the edit pane to close it.
- The main list uses one column on a narrow window and two columns on a wide window.

### Material Selection

Tap a material that is not tracked to add it to the battle config. The row then shows its settings and two buttons. The material stays in its place in the main list.

Tap a tracked material to open the edit pane. You can also tap its **Edit** button.

| Button    | Action                                                              |
| --------- | ------------------------------------------------------------------- |
| **Close** | Removes the material from the battle config. It does not remove the saved default. |
| **Edit**  | Opens the edit pane for this material.                              |

For a tracked material, the row shows `Limit: N (Default: M)` below the material name. `Limit` is the same value as the **Count** of the material. When the material is disabled, a second line shows `(Disabled)`.

### The Edit Pane

The edit pane shows the settings for one material. The top app bar shows the material name. Tap the back arrow to close the edit pane.

| Item                              | What it does                                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Enabled** switch                | Enables or disables the material. FGA counts only enabled materials.                                                      |
| **Count** stepper                 | Sets the number of drops that FGA must still find. The range is 1 to 999. The stepper is disabled when the material is disabled. |
| **Default Count** stepper         | Sets the count that FGA restores when the **Count** reaches zero. The range is 1 to 999.                                  |
| **Reset**                         | Enables the material. Sets the **Count** and the **Default Count** to 1. It does not load the saved default.              |
| **Load** (under **Configs**)      | Applies the saved default to this material. The button is disabled when no saved default exists.                          |
| **Save** (under **Configs**)      | Stores the current settings of this material as its saved default.                                                        |
| **Remove** (under **Configs**)    | Removes the saved default for this material. The button is disabled when no saved default exists.                         |
| **Remove** (bottom bar)           | Removes the material from the battle config. It does not remove the saved default.                                        |

When you remove the open material, the edit pane closes.

> [!NOTE]
> **How the two counts work together**
>
> The **Count** is the number of drops that remain. When the **Count** reaches zero, FGA disables the material and sets the **Count** to the **Default Count**. Set the **Default Count** before you change the **Count**.

### Global Material Defaults

The saved defaults are global. Every battle config on the device can use them. Each material has its own saved default.

**Save** stores the current settings of the material: **Enabled**, **Count**, and **Default Count**. **Load** applies the saved settings to the material in the current battle config. **Remove** under **Configs** removes the saved default. It does not change a material in a battle config.

When you add a material that has a saved default, FGA applies the saved default to the new material. When the material has no saved default, FGA enables the material and sets **Count** and **Default Count** to 1.

> [!IMPORTANT]
> **Saved defaults do not change other battle configs**
>
> FGA stores each default as a set of values. It does not update materials that are already tracked in other battle configs. FGA applies the saved default when you add the material or tap **Load**.

### Search Materials

The search field is in the top app bar.

1. Tap the search field.
2. Type part of a material name.
3. The list filters as you type.

Search ignores the difference between uppercase and lowercase letters. Example: `saber` finds `Saber Monument`, `Saber Piece`, `Gem of Saber`, and the other Saber gems.

The clear button in the field removes the query. The button is disabled when the field is empty.

### Search Button

On a narrow window, the floating toolbar shows a search button. Tap the search button to focus the search field. While the search field has focus, the button shows a clear icon. Tap the button again to remove the query.

### Empty Results

When no material in the current tab matches the query, FGA shows `No Items Found`. Change the query, or move to another tab.

### Rarity Tabs

Tap a tab to see the materials in that rarity. When you open the screen, FGA shows the tracked materials first in each tab.

A tab shows the tracked material count in parentheses when the count is more than zero. While a query is active, the tab also shows the number of matching materials in a highlighted label. FGA shows this number only when it is more than zero.

### Toolbar Actions

The floating toolbar at the bottom shows three actions. On a narrow window, it also shows the search button.

| Button    | Action                                                                              | When the button is enabled                              |
| --------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Reset** | Restores the material settings to the state from when you opened the screen.        | The current material settings are different from the initial settings. |
| **Undo**  | Restores the material list from the last undo step.                                 | The undo history has at least one step.                 |
| **Clear** | Removes all tracked materials from the battle config. It does not remove saved defaults. | The battle config tracks at least one material.    |

**Reset** also clears the undo history. **Reset** does not change the search query or the selected tab.

> [!NOTE]
> **Undo scope**
>
> FGA records an undo step before each add, remove, **Clear**, **Load**, and edit-pane **Reset** action. A change to **Count**, **Default Count**, or **Enabled** does not create an undo step. **Undo** discards later changes to those values when it restores an older list.

## How FGA Uses the Limits

FGA counts the drops of each enabled material. FGA uses the **Count** of each material alone. FGA does not add the counts of all materials together.

1. FGA reads the drop screen after each run.
2. FGA counts each enabled material and adds the drops to the session total for that material.
3. When a session total reaches the remaining **Count** of that material, FGA stops the script. The exit reason is **Limit Materials**.
4. When the script stops, FGA subtracts the session total from the **Count** of each enabled material. When a **Count** reaches zero or less, FGA disables the material and sets the **Count** to the **Default Count**.

When a material limit stops the script, the exit summary shows the total number of drops in the session. This total includes all enabled materials, not only the material that reached its count.

FGA does not count a disabled material. FGA does not stop the script for a disabled material.

### Change the Limits Before a Run

The Battle Launcher shows the material limits for the selected battle config. It shows the **Count** and the **Default Count**. You can change the **Count** and the **Enabled** state there before you start a run. You cannot change the **Default Count** there. Use the Materials screen.

## Migration From Older Versions

FGA moves your old material settings automatically when it opens an older battle config.

- The old shared material limit becomes the **Count** of each tracked material.
- The old default material count becomes the **Default Count** of each tracked material.
- The old material-limit switch becomes the **Enabled** state of each tracked material.
- The material stepper in the Default Run Configuration panel is no longer there.
- Set the counts in the Materials screen. You can also change the **Count** in the Battle Launcher.

This change also changes when FGA stops the script. An old config with a shared limit of 5 stopped after 5 drops in total. The same config now stops when one tracked material reaches 5 drops.

> [!IMPORTANT]
> **Configs that had no material limit**
>
> An older config with the material limit disabled keeps its tracked materials. Each material is disabled. Enable a material when you want FGA to stop the script for it.

## Tips for Best Results

### Track only the materials that you need

Each enabled material adds work to each drop screen. Add only the materials that drop in your quest.

### Set the Default Count first

Set the **Default Count** to the count that you want after the **Count** reaches zero. Then change the **Count** for the current session.

### Save the material settings that you use often

Use **Save** under **Configs** for the materials that you farm often. When you add the material in a new battle config, FGA applies the saved default. You can also tap **Load** on a tracked material.

### Check the tab counts before a run

A tab shows the number of tracked materials in that rarity when the number is more than zero. Check that the numbers match your farming plan.

### Use Clear when you change quests

Tap **Clear**. Then add the materials for the new quest.

## Troubleshooting

### FGA does not count a material

1. Open the edit pane for the material.
2. Make sure that the material is enabled.
3. Make sure that the material drops in your quest.

### FGA stops the script too early

One material can reach its **Count** before the other materials. Check the **Count** of each enabled material.

### The Load or Remove button is disabled

There is no saved default for that material. Tap **Save** under **Configs** first. After that, **Load** and **Remove** become available.

### Materials are not detected

1. Make sure that the material is enabled.
2. Make sure that the material drops in your quest.
3. Make sure that the full drop screen is visible.

### Search shows no results

1. Check the spelling of your query.
2. Use a shorter query.
3. Clear the query and browse the tabs.

### Selections are not saved

FGA saves your selections to the battle config automatically. If the selections do not persist:

1. Leave the screen with the back arrow.
2. Do not force-close the app before the changes sync.

### Wrong materials after Undo

The undo history stores a copy of the material list before each add, remove, **Clear**, **Load**, and edit-pane **Reset** action. Many quick changes create many undo states. Use **Reset** to return to the initial material list.

## Related Documentation

- [Battle Config](config.md) - Full battle configuration settings
- [Battle Launcher](launcher.md) - Start and monitor farming runs
- [Materials and Drop Tracking](../scripts/in-battle/tracking/materials-tracking.md) - How FGA counts drops during a run
