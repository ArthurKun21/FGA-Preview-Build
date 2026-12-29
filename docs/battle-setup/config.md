---
title: Battle Config
description: Set up FGA Preview battle configurations. Configure battle scripts, script exit switches, default run limits, farming, command card rules, support selection, raid options, and usage records.
tags:
    - battle
    - configuration
    - farming
    - setup
---

# Battle Config

A battle config stores the settings for one automated farming task. FGA reads the config when it runs battles, selects supports, and picks command cards.

## Overview

A battle config contains these groups:

| Group | What it controls |
| ----- | ---------------- |
| **General** | Name and notes |
| **Battle Scripts** | The active script, the script summary, and the script exit switches |
| **Farming** | Game servers, the party slot, the default run limits, and the tracked materials |
| **Command Card** | The active command-card rule and its summary |
| **Support** | The support class, the selection mode, and the preferred supports |
| **Raid** | The raid delay and the intro skip |
| **Additional Settings** | Target selection and card shuffling |
| **Records** | Read-only usage statistics |

Select a section name above the editor to move to that group.
If the names do not fit, scroll the row or use the arrows. The number of columns depends on the available width.

> [!NOTE]
> **Changes since `pre-2614`**
>
> - A config can contain several battle scripts. One script is active.
> - A config can contain several named command-card rules. One rule is active.
> - The **Default Ordeal Call Pods** limit is new.
> - You can select several game servers for one config.
> - The **Script Exit** switches apply to the whole config. The config screen and the Script Maker list show the same switches.
> - The quick edit dialog for skill commands is gone. Edit commands in the Script Maker.
> - A Records section tracks the usage of the config.

## General

- **Name** identifies the config. The name cannot be blank.
- **Notes** is multi-line text for extra information.

1. Tap the **Name** row or its edit button.
2. Enter a unique name of up to 64 characters.
3. Tap **Save**.

The length includes spaces. FGA ignores capitalization and surrounding spaces when it compares names.
You can change the capitalization of the current name.

Tap **Notes** to open the editor. Enter the notes. Tap **Save** to keep the text or **Back** to discard the changes.

## Battle Scripts

A battle script holds the skill commands for every wave and turn. A config can contain several scripts. FGA runs only the active script.

When the config contains more than one script, the **Active** row shows one pill for each script. Tap a pill to make that script active.

The script card shows:

- The script name, or the script position when the name is blank.
- The script notes.
- A summary of the commands for every wave and turn, or a hint to add commands when the script has none yet.
- The **Teams** preview.

Tap the script card to open [Script Maker](script-maker.md).
See [Script Management](script-management.md) to select a script, copy a team, or set a start point.

## Script Exit

The **Script Exit** switches apply to the whole config, not to one script. The [Script Maker](script-maker.md#set-exit-settings) script list shows the same switches.

- **Out of Commands Exit** stops automation when FGA exhausts the scripted turns, including skipped turns.
- **Off-script Exit** also stops automation if a wave needs an extra turn. Later waves can still contain commands.

Disable both options to let FGA continue with card selection when commands end.

## Farming

- **Materials** selects the materials to track. Tap the materials card to open the [Materials](materials.md) editor.
- **Server** selects one or more game servers. The config appears in the Library tab of each selected server. If you select no server, the config appears only in the **Default** tab. See [Library](../app/library.md).
- **Party slot** selects the party slot for battles. **Current party** keeps the party that the game already selected.

1. Tap **Party slot**.
2. Select **Current party** or a numbered slot.
3. Tap **Done** to apply the selection. Tap **Cancel** to keep the previous setting.

> [!NOTE]
> **Party slots**
>
> Every server uses [15 party slots](../scripts/in-battle/script-control/party-selection.md).

### Default Run Configuration

Under **Farming**, select **Tap to edit default runs & limits**.
The **Default Runs & Limits** screen lists runs, CEs, teapots, and Ordeal Call pods.

The pane has two sections:

| Section | What it controls | Values |
| ------- | ---------------- | ------ |
| **Defaults** | The value that FGA restores when a limit reaches zero | Runs, CEs, and teapots: 1-300. Ordeal Call pods: 1-9 |
| **Limits** | The live counters that FGA uses | Runs, CEs, and teapots: 1-999. Ordeal Call pods: 1-9 |

Use the stepper to change a count. For runs, CEs, and teapots, you can also tap the number.
Enter a whole number within the indicated range. Tap **Save** or **Cancel**.

When a count reaches zero, FGA disables the limit and restores the default count.
Increasing a default above the remaining count also increases the remaining count.
Set the target and refill count for each [material](materials.md) separately.

In the [Battle Launcher](launcher.md#limit-controls), **Default** restores the saved counts. **Reset all** sets the counts to 1.
Both actions disable run, CE, teapot, and pod limits. Both enable every tracked material.

## Command Card

A config can contain several named command-card rules. One rule is active. FGA uses the active rule to pick attack cards.

When the config contains more than one rule, the **Active** row shows one pill for each rule. Tap a pill to make that rule active.

The rule card shows:

- The rule name, or **Command Card Setup N** when the name is blank.
- The rule notes. If the rule has no notes and all extra priorities are off, the card explains the optional priorities.
- The **Skip servant face-card checks** switch.
- A paged summary of the card settings for every wave and turn. Use **Previous** and **Next** to change the page.

Tap the rule card to open the [Command Card Priority](card-priority.md) editor for the active rule.

When **Skip servant face-card checks** is on, FGA does not identify the servant on each face card. Servant priority, brave chains, and custom card matching then have no effect. Card type and affinity priorities still apply. The switch uses error colors to show this effect.

## Support Selection

Choose how FGA picks a support servant.

### Support Class

Tap a class icon to select the class tab that FGA searches first. Tap the selected icon again to clear the class. Without a class, FGA searches the current tab. See [Support](support.md#support-class-selection).

**Also check the All class** adds a search on **All** if the selected class has no match.
This requires a specific class. See [Support class selection](../scripts/in-battle/support/class-picker.md).

### Selection Modes

| Mode | Behavior |
| ---- | -------- |
| **First** | Selects the first support in the list. |
| **Manual** | Stops the automatic selection. You select the support. |
| **Preferred** | Searches for your preferred servants or Craft Essences. |

With **Exit on Manual Support Selection** on, FGA pauses. Select a support and then tap **Resume**.
With the switch off, FGA waits for your selection and continues automatically.
See [Battle settings](../app/global-battle.md#exit-on-manual-support-selection).

### Preferred Mode Options

When you select **Preferred** mode:

- **Fallback** is the selection mode that FGA uses when the preferred support is not found. Choose **First** or **Manual**.
- **Preferred Support** lists the preferred servants, default Craft Essences, and default friends.
  Tap a row to open its [editor](support.md). If the list is empty, start with the servant or CE that the script needs.

The default CE editor has **Send Friend Request on Default CE Match**. This switch controls the friend request after a default CE match. See [Support](support.md#send-friend-request-on-default-craft-essence-match).

> [!NOTE]
> **Preferred mode needs one criterion**
>
> Preferred mode needs at least one enabled servant or one configured default Craft Essence. Friend settings alone do not start a search. FGA shows an error under the card when the config has no criterion.

> [!NOTE]
> **Error on Back**
>
> If Preferred mode has no servant or default CE, **Back** opens a warning.
> Tap **Set preferred support** to correct the config. Tap **Return to Library** to leave it.

## Raid Settings

Special options for raid battles, such as Tunguska or event raids:

| Setting | Effect |
| ------- | ------ |
| **Raid Delay** | Adds a delay at the start of each turn. |
| **Raid Delay (secs)** | Wait time in seconds. Range: 1-10. This row is available when **Raid Delay** is on. |
| **Skip Intro** | Skips story introductions. This setting is experimental. |

> [!TIP]
> **Why Use Raid Delay?**
>
> Some raid battles show kill counters that interfere with FGA's timing. A delay lets the overlay disappear before FGA starts to act.
>
> [![Tunguska Raid Example](https://i.ytimg.com/vi/Kpg2DsgQRBg/mqdefault.jpg)](https://youtu.be/Kpg2DsgQRBg?t=123)

## Additional Settings

| Setting | Effect |
| ------- | ------ |
| **Auto choose target** | Searches for [Danger or Servant markers](../scripts/in-battle/skill-system/auto-target.md) when the turn has no target command. |
| **Shuffle cards** | The condition that re-deals the command cards. |
| **Wave** | The wave that triggers the shuffle. Range: 1-3. |

Shuffle conditions:

| Option | Condition |
| ------ | --------- |
| **None** | Never shuffle cards. |
| **No effective cards** | The hand has no card that is effective against the enemies. |
| **No cards matching NP** | The hand has no card that matches the Noble Phantasm. |

The **Wave** row appears when you select a shuffle condition other than **None**. See [Shuffle Cards](../scripts/in-battle/card-selection/shuffle-cards.md).

## Records

FGA updates **Records** after a session with at least one completed run. Open [History](../app/history.md) for individual sessions.

| Item | Description |
| ---- | ----------- |
| **Usage Count** | Number of completed runs with this config. |
| **Total Usage Time** | The total battle time for this config. |
| **Last Used** | When FGA last used this config. **Never** when FGA did not use the config. |

## Config Actions

Use the top bar of the config editor:

- The heart icon changes the favorite state of the config. Favorite configs appear first in the Library.
- The more options menu contains these actions:
    - **Copy** creates a duplicate. The copy name is `<name> (Copy)`. The copy starts with zero usage count and zero usage time. FGA opens the copy.
    - **Delete** deletes the config. A confirmation dialog opens first. FGA returns to the Library.
    - **Export** saves the config as a `.pb` file. Use the file as a backup.
    - **Summary** groups settings in expandable cards. You can select the active script and rule.
      You can also change the face-card check switch and enable or disable preferred servants.
      Use the editor for other changes.
    - **View Raw Data** opens a JSON view of the config. Tap **Copy** to copy the JSON to the clipboard.
      If FGA cannot prepare the JSON, tap **Retry**. Use **Export** for a file that the Library can import.

## Tips for Best Results

1. **Start simple**: create a basic config first. Add more settings only when you need them.
2. **Use descriptive names**: include the quest name and the farming target. For example, `Doors - QP Farming`.
3. **Check the active script**: when a config contains several scripts, make sure the correct script is active.
4. **Test your scripts**: run the quest one time before a long farming session.
5. **Set realistic limits**: match the run counts to your AP and apples.
6. **Prepare Preferred mode**: add at least one criterion and set a fallback for when friends are unavailable.
7. **Copy a config for variants**: use **Copy** to make a new config from an existing one.

## Troubleshooting

### Config shows on wrong server

Select the servers for this config with the **Server** option. If you select no server, the config appears only in the **Default** Library tab. See [Library](../app/library.md).

### Script does not run the expected commands

Open the [Script Maker](script-maker.md) and check the command sequence for each wave and turn. Check that the wave timings match the enemy counts. Also check the **Active** row in **Battle Scripts**. FGA runs only the active script.

### Support selection fails

- Add at least one preferred servant or Craft Essence.
- Check the servant and CE images in the [Support](support.md) editor.
- Enable **Also check the All class** to search **All** after the selected class.
- Set a fallback option for when preferred supports are unavailable.

### Battle exits unexpectedly

Check the **Script Exit** switches:

- Disable both exit switches if you want FGA to continue with card selection after the last command.
- Disable **Off-script Exit** if a battle can have a different number of turns.

### Preferred support error on Back

Add at least one enabled preferred servant or one default Craft Essence. Then try again. See [Support](support.md).
