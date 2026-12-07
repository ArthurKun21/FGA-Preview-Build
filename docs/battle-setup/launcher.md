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

The Battle Launcher opens when you tap the FGA overlay button and you have one or more battle configs. It gives you access to the run options, the config details, and the common settings. You do not need to leave the game.

## How to Access

1. Create at least one **Battle Config** in the FGA app.
2. Open FGO and go to a quest screen.
3. Tap the FGA overlay button.
4. The Battle Launcher opens.

---

## Layout

The Battle Launcher has two panels.

```text
┌─────────────────────────────────────────────────────────────┐
│                      Battle Launcher                        │
├───────────────────────┬─────────────────────────────────────┤
│                       │                                     │
│   Battle Config       │        Details Panel                │
│   List                │                                     │
│                       │   (Content changes with the tab)    │
│   • Config 1          │                                     │
│   • Config 2  ★       │                                     │
│   • Config 3          │                                     │
│   ...                 │                                     │
│                       ├─────────────────────────────────────┤
│                       │    [Run] [Info] [More Settings]     │
└───────────────────────┴─────────────────────────────────────┘
```

---

## Battle Config List

The left panel shows the battle configs for the current game server.

### Select a Config

- Tap a config name to select it.
- FGA fills the selected config with the primary color.
- A heart icon marks a favorite config.
- FGA scrolls the selected config into view. It does this when the list opens and when you change the sort order.
- If the current server has no configs, the list shows **No configs**.

### Sort Configs

Use the sort button at the top of the list. You can sort the configs by these options.

| Sort option | Order |
|-------------|-------|
| **Name (A–Z)** | Alphabetical order, ascending |
| **Name (Z–A)** | Alphabetical order, descending |
| **Most Used** | Highest usage count first |
| **Least Used** | Lowest usage count first |
| **Recently Used** | Most recent last-used time first |
| **Older Used** | Oldest last-used time first |

---

## Details Panel

The right panel shows the selected config. It has three tabs at the bottom. The tab row shows icons only. The tab names are **Run Options**, **Info**, and **More Settings**. Tap an icon to change the view. Swipe does not change the tab.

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

The resource chips are **Copper**, **Blue**, **Silver**, **Gold**, and **SQ**. Each chip shows the saved count for that type in parentheses. The selected chip does not show a count.

Tap a chip to select that resource. Tap a different chip to replace the selection. Tap the selected chip again to clear the selection. Only one resource is active at a time.

| Resource | Description |
|----------|-------------|
| **Copper** | Copper Apple. Restores a small amount of AP. |
| **Blue** | Blue (Bronze) Apple. Restores a medium amount of AP. |
| **Silver** | Silver Apple. Restores 50% of max AP. |
| **Gold** | Gold Apple. Restores 100% of max AP. |
| **SQ** | Saint Quartz. Restores 100% of max AP. |

> [!NOTE]
> If you enable **Hide SQ in AP Resources**, FGA disables the SQ chip. You cannot select it. This prevents an accidental use of SQ. See the More Settings tab.

#### Refill Count

The refill count stepper shows after you select a resource. It sets how many of the selected resource FGA can use. The range is 0 to 9999.

- Use the **-100**, **-10**, **+10**, and **+100** buttons.
- Or edit the number in the stepper.

FGA keeps a separate count for each resource type.

#### Wait for AP Regeneration

When you enable this option, the script waits for AP to regenerate on its own. It does not use apples. The script checks every 1 minute if AP is enough for another run.

#### Over Recharge AP

When you enable this option, FGA refills AP above your maximum. FGA uses the largest number of apples that fits.

> [!NOTE]
> FGA enables this option only when you select Copper, Blue, or Silver. FGA disables it for Gold, for SQ, and when you select no resource.

### Command Execution Start From

This selector sets the start point of the skill command. It shows the wave and turn steps of the selected script. You pick the step where the skill command starts to run.

- The selector shows only when the config has a script.
- Tap the header to open the step list.
- Select the step to change the start point.

### Limits

The Limits section sets the conditions that stop the script. The section header has the **Default** and **Reset All** buttons.

Each limit has a checkbox and a count. Enable the checkbox to use the limit. Set the count with the stepper. The text under each limit shows the default count for that limit.

#### Runs

Stop the script after it finishes a set number of quest runs. The range is 1 to 999.

#### CEs

Stop the script after it collects a set number of Craft Essence drops. The range is 1 to 999.

#### Skip Consumables Check

When you enable this switch, the script does not check the consumables state. FGA does not manage teapots or Ordeal Call Storm Pods. FGA also disables the Teapots limit. Disable this switch to check the consumables state again.

#### Teapots

Use teapots to finish battles at once. Set the maximum number of teapots to use.

> [!NOTE]
> Disable **Skip Consumables Check** to use this limit.

#### Ordeal Call Storm Pods

Use Ordeal Call Storm Pods to finish battles at once. Set the maximum number of pods to use. The count range is 1 to 9. FGA uses this limit only for non-Ordeal Call quests.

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

**Reset All** does these actions:

- It disables all limits.
- It sets every count to 1.
- It enables every tracked material and sets its count to 1.

> [!NOTE]
> FGA disables the **Reset All** button until you change a limit from its reset state.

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
- Enable or disable **Skip Servant Face Card Check**.
- Enable or disable a preferred support servant.

The Scripts and Command Cards section has a pager. Use **Previous** and **Next** to move through the waves and turns. Each page shows the script commands and the command card setup for that wave and turn. The command card setup selector shows the active setup. It is read-only in this tab.

FGA shows the timestamps with the date and time format that you set in the app settings.

---

## More Settings Tab

The More Settings tab groups common settings by scope.

### Per Server Preferences

These settings apply to the current game server.

| Setting | Description |
|---------|-------------|
| **Return to Main screen** | Return to the main menu after the runs finish |
| **Exit on Preset Quest** | Stop the script when it finds a preset or daily quest |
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
| **Exit on Manual Support Selection** | Stop the script when you select a support by hand |
| **Debug mode** | Highlight the regions that FGA matches on the screen |

> [!NOTE]
> FGA enables the **Bond Level Target** setting only when you enable **Stop on Bond Level Up**.

---

## Start a Battle Run

1. Select a battle config from the list.
2. Set the run options, such as the refill and the limits.
3. Go to a quest selection screen in FGO.
4. Tap the **Play** button on the FGA overlay.

---

## Run Progress

During a run, FGA tracks these values.

- The number of completed runs.
- The materials collected, when you set a material limit.
- The CEs collected, when you set a CE limit.
- The apples used, per type.

The script stops when it reaches one limit. When the script reaches a limit, that limit turns off and its count returns to the default value.

---

## Tips

### Use Apples With Care

1. Set an exact apple count. This stops FGA from using more apples than you want.
2. Use Blue or Silver apples for short sessions. Use Gold apples for long sessions.
3. Enable **Wait for AP Regeneration** for casual overnight runs that use no apples.

### Set Safe Limits

1. Use more than one limit. A run limit and a material limit together give more safety.
2. Set a material limit. This stops the script when you have enough of that material.
3. Set a CE limit. This helps during events where CE drops matter.

### Before You Start

1. Read the Info tab. Check that the settings are correct.
2. Check the support settings. Make sure your preferred supports are correct.
3. Check the party slot. Make sure the correct team is ready.

### Run Until AP Runs Out

1. Do not select a refill resource.
2. Do not enable any limit.
3. Start the script. It runs until your AP is empty, and then it stops.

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
