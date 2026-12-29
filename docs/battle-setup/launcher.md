---
title: Battle Launcher
description: Start and manage FGA Preview battle configurations. Select configs, run automated farming, and monitor battle progress.
tags:
  - battle
  - launcher
  - farming
  - automation
---

# Battle Launcher

The Battle Launcher is the main control panel for battle automation. Use it to select a battle config, set the run limits, and start a farming run.

## Overview

Use the launcher to review a config and start a session from the game.
If the list is empty, create a config in the [Library](../app/library.md).

## How to Access

1. Create at least one **Battle Config** in the FGA app.
2. Open the quest screen in FGO.
3. Tap the FGA overlay button.
4. Check that the **Battle** launcher opens.

On the support screen, the launcher can also offer [Support Image Maker](../scripts/support-image-maker.md).
Use **Start** for a battle. Select **Support Image Maker** only to capture images.

---

## Layout

On a narrow screen, open the config selector to see the list. Select a config to return to its details.
On a wide screen, the list and details appear together:

```text
┌─────────────────────────────────────────────────────────────┐
│                      Battle Launcher                        │
├───────────────────────┬─────────────────────────────────────┤
│                       │                                     │
│   Battle Config       │        Details Panel                │
│   List                │                                     │
│                       │   (Content changes with the tab)    │
│   • Config 1          │                                     │
│   • Config 2  ♥       │                                     │
│   • Config 3          │                                     │
│   ...                 │                                     │
│                       ├─────────────────────────────────────┤
│                       │ [Run Options] [Info] [More Settings]│
└───────────────────────┴─────────────────────────────────────┘
```

---

## Battle Config List

The list contains battle configs for the current game server.

### Select a Config

- Tap a config name to select it.
- FGA fills the selected config with the primary color.
- A heart icon marks a favorite config.
- FGA scrolls the selected config into view. It does this when the list opens and when you change the sort order.
- If no config appears, check the server in the [config editor](config.md#farming).

### Sort Configs

Use the sort button at the top of the list. You can sort the configs by these options.

| Sort option | Order |
|-------------|-------|
| **Name (A–Z)** | Alphabetical order, ascending |
| **Name (Z–A)** | Alphabetical order, descending |
| **Most Used** | Highest usage count first |
| **Least Used** | Lowest usage count first |
| **Recently Used** | Most recent last-used time first |
| **Oldest Used** | Oldest last-used time first |

---

## Details Panel

Use the tabs to change the view. **Info** requires a config. **Start** requires a config that FGA can load.

| Icon | Tab | Purpose |
|------|-----|---------|
| 🤖 | **Run Options** | Set the AP refill and the run limits |
| ℹ️ | **Info** | Read a summary of the config |
| ⚙️ | **More Settings** | Change common settings |

---

## Run Options Tab

The Run Options tab controls how many times the script runs and how it refills AP. The items are in this order: refill, AP options, command start point, and limits.

### Refill

The Refill section controls what FGA does when AP runs out.

#### Refill Resources

Each button includes the saved count in parentheses. The **Refill** heading identifies the selection.

Tap a chip to select that resource. Tap a different chip to replace the selection. Tap the selected chip again to clear the selection. Only one resource is active at a time.

| Resource | Description |
|----------|-------------|
| **Copper** | Copper Apple. Restores a small amount of AP. |
| **Blue** | Blue (Bronze) Apple. Restores a medium amount of AP. |
| **Silver** | Silver Apple. Restores 50% of max AP. |
| **Gold** | Gold Apple. Restores 100% of max AP. |
| **SQ** | Saint Quartz. Restores 100% of max AP. |

> [!WARNING]
> **Hide SQ in AP Resources** disables the SQ button. A previous selection can still spend Saint Quartz.
> Clear the selection before you hide SQ. See [AP management](../scripts/in-battle/resources/energy-refill.md#wait-without-spending-resources).

#### Refill Count

The refill count stepper shows after you select a resource. It sets how many of the selected resource FGA can use. The range is 0 to 9999.

- Use the **-100**, **-10**, **+10**, and **+100** buttons.
- Or edit the number in the stepper.

FGA keeps a separate count for each resource type.

#### Wait for AP Regeneration

With this option on, FGA waits 60 seconds if no refill is available or the next run is the last one.
On earlier runs, FGA can spend the selected resource. Clear the selection to wait without spending resources.

#### Over Recharge AP

FGA uses the maximum quantity in the game dialog if it fits the remaining count.
Otherwise, it checks the minimum. If the minimum exceeds the remaining count, FGA stops before spending the items.

> [!NOTE]
> FGA enables this option only when you select Copper, Blue, or Silver. FGA disables it for Gold, for SQ, and when you select no resource.

### Command Execution Start From

This selector sets the start point of the skill command. It shows the wave and turn steps of the selected script. You pick the step where the skill command starts to run.

- The selector shows only when the config has a script.
- Tap the header to open the step list.
- Select the step to change the start point.

### Limits

Run and drop limits can stop the script. Teapot and pod limits control item use.

Each limit has a checkbox and a count. Enable the checkbox to use the limit. Set the count with the stepper. The text under each limit shows the default count for that limit.

#### Runs

Stop the script after it finishes a set number of quest runs. The range is 1 to 999.

#### CEs

Stop the script after it collects a set number of Craft Essence drops. The range is 1 to 999.

#### Skip Consumables Check

This switch disables teapot controls and skips checks for both items. The pod control can remain visible.
Check both switches in the game. FGA leaves them unchanged when it skips these checks.

#### Teapots

Set **Remaining Teapots** to limit [teapot use](../scripts/in-battle/resources/teapots.md) for extra bond points.

> [!NOTE]
> Disable **Skip Consumables Check** to use this limit.

#### Ordeal Call Storm Pods

Set **Remaining Ordeal Call Pods** from 1 to 9 for quests with an optional [pod switch](../scripts/in-battle/resources/storm-pods.md).
This setting cannot change an Ordeal Call quest's entry requirements.

> [!NOTE]
> Disable **Skip Consumables Check** to use this limit.

#### Materials

Each tracked material has its own limit. Enable a material to count it. Set the count that the script must still find for that material. The text under each material shows its default count. The range is 1 to 999.

FGA stops the script when the collected drops reach the count of one enabled material. See [Materials Selection](materials.md) for how to add or remove tracked materials.

If the config tracks no material, the section shows **Materials** with the value **None**.

### Limit Controls

**Default** does these actions:

- It disables the runs, CEs, teapots, and Ordeal Call Storm Pods limits.
- It sets each count to the default value in the config.
- It enables every tracked material and sets its count to the default value.

**Reset all** does these actions:

- It disables run, CE, teapot, and pod limits.
- It sets every count to 1.
- It enables every tracked material and sets its count to 1.

> [!NOTE]
> Both buttons enable all tracked materials. Check the material counts before you start.

---

## Info Tab

The Info tab shows a summary of the selected config. You do not need to open the full editor. The summary has these sections.

- **General**: the config name, the notes, and the favorite state.
- **Scripts and Command Cards**: the active script, the script notes, the team preview, the active command card setup, and the command card order hint.
- **Default Run Configuration**: the default counts for runs, CEs, teapots, and Ordeal Call pods.
- **Farming**: the tracked materials and their counts, the game server, and the party slot.
- **Support**: the support class, the also-check-all option, the selection mode, the fallback mode, the preferred servants, the preferred CE, and the preferred friend.
- **Script Exit**: the exit-on-out-of-commands and exit-on-off-script options.
- **Raid**: the raid delay and the story intro skip option.
- **Additional Settings**: the auto-choose-target option and the shuffle-cards option.
- **Records**: the usage count, the total usage time, and the last used time.

You can also do these tasks in the Info tab.

- Select a different script for the config.
- Enable or disable **Skip servant face-card checks**.
- Enable or disable a preferred support servant.

Use **Previous** and **Next** to review each wave and turn.
Each page includes the commands and active card setup. To change the setup, open the [card editor](card-priority.md).

FGA shows the timestamps with the date and time format that you set in the app settings.

---

## More Settings Tab

The More Settings tab groups common settings by scope.

### Per Server Preferences

These settings apply to the current game server.

| Setting | Description |
|---------|-------------|
| **Return to Main screen** | Return to the main menu after the runs finish |
| **Exit on Preset Quest** | Stop when FGA cannot detect the party indicator during the preset quest check. |
| **Send Friend Request** | Override the friend request behavior of the battle config |
| **Manual Battle Config** | Skip battle screen automation |

> [!NOTE]
> **Send Friend Request override**
>
> The **Send Friend Request** setting has three states.
>
> - **Default**: FGA follows the friend request settings of the battle config.
> - **Always**: FGA sends a request on every friend request screen.
> - **Never**: FGA rejects every request.
>
> See [Support Selection](support.md) for the friend request settings of the battle config.

### App Preferences

These settings apply to the whole app.

| Setting | Description |
|---------|-------------|
| **Story Skip** | Skip the quest story |
| **Hide SQ in AP Resources** | Disable the SQ resource so you cannot tap it by mistake |
| **Treat Support like own Servants** | Use normal face card checks instead of the Support icon check |
| **Stop on Bond Level Up** | Stop the script when a servant reaches the target bond level |
| **Bond Level Target** | The bond level that stops the script. The range is 10 to 16. |
| **Screenshot Bond** | Save a screenshot of each bond level up to the `bond` folder |
| **Exit on Manual Support Selection** | Pause for manual support. Select the support before you resume. |
| **Debug mode** | Highlight the regions that FGA matches on the screen |

> [!NOTE]
> FGA enables the **Bond Level Target** setting only when you enable **Stop on Bond Level Up**.

---

## Start a Battle Run

1. Select a battle config from the list.
2. Set the run options, such as the refill and the limits.
3. Check the active script and the party.
4. Tap **Start** in the launcher.

---

## Run Progress

During a run, FGA tracks these values.

- The number of completed runs.
- The materials collected, when you set a material limit.
- The CE drops that FGA detects, even without a CE limit.
- The quantity of the selected refill resource that FGA used.

FGA stops when it reaches the run limit, CE target, or any enabled material target.
See [History](../app/history.md) to review the result.

---

## Tips

### Use Apples With Care

1. Set an exact apple count. This stops FGA from using more apples than you want.
2. Use Blue or Silver apples for short sessions. Use Gold apples for long sessions.
3. Clear the refill selection before you use **Wait for AP Regeneration** without apples.

### Set Safe Limits

1. Use more than one limit. A run limit and a material limit together give more safety.
2. Set a material limit. This stops the script when you have enough of that material.
3. Set a CE limit. This helps during events where CE drops matter.

### Before You Start

1. Read the Info tab. Check that the settings are correct.
2. Check the support settings. Make sure your preferred supports are correct.
3. Check the party slot. Make sure the correct team is ready.

### Run Until AP Runs Out

1. Clear the refill selection.
2. Disable **Wait for AP Regeneration**.
3. Review the other stop conditions.
4. Start the script. FGA stops at the AP prompt unless another condition stops it first.

---

## Troubleshooting

### A config does not show in the list

- Make sure you save the config in the FGA app.
- Make sure the config is for the current game server. The list shows only the configs for the selected server.

### A config shows no details

- The config file can be corrupted. FGA shows an error message and no details for that config.
- Select a different config. Use the Library to check or remove the corrupted config.

### FGA does not use apples

- Make sure you select a refill resource.
- Make sure the refill count is more than 0.

### The script stops too early

- Read all the limit settings.
- Check that you did not enable a limit by mistake.

### The script does not stop

- Make sure at least one limit is on.
- Material and CE limits need correct drop detection to work.

### The Teapots or Ordeal Call limit is not available

- Disable **Skip Consumables Check**. FGA does not manage consumables when you enable this switch.

---

## Related Documentation

- [Auto Battle](../scripts/in-battle/auto-battle.md) - How the battle automation works
- [Battle Config](config.md) - Full battle configuration settings
- [Materials Selection](materials.md) - Set the tracked materials and their counts
- [Command Card Priority](card-priority.md) - Card priority configuration
- [Script Maker](script-maker.md) - Skill command configuration
- [Preferred Support](support.md) - Support selection setup
- [Materials and Drop Tracking](../scripts/in-battle/tracking/materials-tracking.md) - How FGA counts drops during a run
