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

The groups appear in this order. On a narrow screen, the groups stack in one column. On a wide screen, the groups use two columns.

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

Tap the **Name** row or its edit button to open the name dialog. Enter a name, then tap **OK**. An empty name shows **Name is blank**.

Tap the **Notes** row or its edit button to open the notes editor. Enter the notes, then tap **Save**. Tap **Back** to discard the changes.

## Battle Scripts

A battle script holds the skill commands for every wave and turn. A config can contain several scripts. FGA runs only the active script.

When the config contains more than one script, the **Active** row shows one pill for each script. Tap a pill to make that script active.

The script card shows:

- The script name, or the script position when the name is blank.
- The script notes.
- A summary of the commands for every wave and turn, or **Set Command** when the script has no commands.
- The **Teams** preview.

Tap the script card to open the [Script Maker](script-maker.md) for the active script. In the Script Maker, you can add scripts, edit commands, edit the party, and set the start point.

## Script Exit

The **Script Exit** switches apply to the whole config, not to one script. The [Script Maker](script-maker.md#set-exit-settings) script list shows the same switches.

- **Out of Commands Exit** ends the battle when the script has no commands left.
- **Off-script Exit** ends the battle when the battle reaches a wave or turn that the script does not define.

## Farming

- **Materials** selects the materials to track. Tap the materials card to open the [Materials](materials.md) editor.
- **Server** selects one or more game servers. The config appears in the Library tab of each selected server. If you select no server, the config appears only in the **Default** tab. See [Library](../app/library.md).
- **Party** selects the party slot for battles. **Use existing** keeps the party that the game already selected.

Tap **Party** to open the party dialog. The dialog shows 15 party slots. Tap **Clear** to use the existing party.

> [!NOTE]
> **Party slots**
>
> Every server uses 15 party slots.

### Default Run Configuration

The card in **Farming** shows the current default values for runs, CEs, teapots, and Ordeal Call pods. Tap the card to open the **Default Run Configuration** pane.

The pane has two sections:

| Section | What it controls | Values |
| ------- | ---------------- | ------ |
| **Defaults** | The value that FGA restores when a limit reaches zero | Runs, CEs, and teapots: 1-300. Ordeal Call pods: 1-9 |
| **Limits** | The live counters that FGA uses | Runs, CEs, and teapots: 1-999. Ordeal Call pods: 1-9 |

When a limit reaches zero, the limit turns off and its value returns to the default. Each tracked material has its own limit and default limit. Set them in the [Materials](materials.md) editor.

The **Default** button in the [Battle Launcher](launcher.md) restores every limit to the default value. The **Reset All** button turns off all limits and sets every count to 1.

## Command Card

A config can contain several named command-card rules. One rule is active. FGA uses the active rule to pick attack cards.

When the config contains more than one rule, the **Active** row shows one pill for each rule. Tap a pill to make that rule active.

The rule card shows:

- The rule name, or **Command Card Setup N** when the name is blank.
- The rule notes.
- The **Skip servant face-card checks** switch.
- A paged summary of the card settings for every wave and turn. Use **Previous** and **Next** to change the page.

Tap the rule card to open the [Command Card Priority](card-priority.md) editor for the active rule.

When **Skip servant face-card checks** is on, FGA does not identify the servant on each face card. Servant priority, brave chains, and custom card matching then have no effect. Card type and affinity priorities still apply. The switch uses error colors to show this effect.

## Support Selection

Choose how FGA picks a support servant.

### Support Class

Tap a class icon to select the class tab that FGA searches first. Tap the selected icon again to clear the class. Without a class, FGA searches the current tab. See [Support](support.md#support-class-selection).

**Also check All** searches the **All** tab when FGA does not find the preferred support in the selected class. This switch does not work for an empty class, **All**, or **Mix**.

### Selection Modes

| Mode | Behavior |
| ---- | -------- |
| **First** | Selects the first support in the list. |
| **Manual** | Stops the automatic selection. You select the support. |
| **Preferred** | Searches for your preferred servants or Craft Essences. |

The app-wide **Exit on Manual Support Selection** setting controls the **Manual** mode. When the setting is on, FGA exits the script. When the setting is off, FGA waits until you leave the support screen and then continues. See [Settings](../app/settings.md).

### Preferred Mode Options

When you select **Preferred** mode:

- **Fallback** is the selection mode that FGA uses when the preferred support is not found. Choose **First** or **Manual**.
- **Preferred Support** is the summary of the preferred servants, default Craft Essences, and default friends. Tap a row or section to open its editor. See [Support](support.md).

The default CE editor has **Send Friend Request on Default CE Match**. This switch controls the friend request after a default CE match. See [Support](support.md#send-friend-request-on-default-ce-match).

> [!NOTE]
> **Preferred mode needs one criterion**
>
> Preferred mode needs at least one enabled servant or one configured default Craft Essence. Friend settings alone do not start a search. FGA shows an error under the card when the config has no criterion.

> [!NOTE]
> **Error on Back**
>
> When Preferred mode has no criterion, the back action opens a warning dialog. Tap **Return back to library** to leave the config, or **Dismiss** to stay.

## Raid Settings

Special options for raid battles, such as Tunguska or event raids:

| Setting | Effect |
| ------- | ------ |
| **Raid Delay** | Adds a delay before the first action. |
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
| **Auto choose target** | Targets the first Danger or Servant enemy. |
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

You cannot edit the Records section. FGA updates it after each battle session:

| Item | Description |
| ---- | ----------- |
| **Usage Count** | How many times FGA used this config. |
| **Total Usage Time** | The total battle time for this config. |
| **Last Used** | When FGA last used this config. **Never** when FGA did not use the config. |

## Config Actions

Use the top bar of the config editor:

- The pin icon changes the favorite state of the config. Favorite configs appear first in the Library.
- The more options menu contains these actions:
    - **Copy** creates a duplicate. The copy name is `<name> (Copy)`. The copy starts with zero usage count and zero usage time. FGA opens the copy.
    - **Delete** deletes the config. A confirmation dialog opens first. FGA returns to the Library.
    - **Export** saves the config as a `.pb` file. Use the file as a backup.
    - **Summary** opens the read-only summary. The summary shows every setting in expandable cards. You can change the active script, the active rule, the skip switch, and the enabled state of preferred servants there. You cannot change all other values.
    - **View Raw Data** shows the config as JSON. Tap the copy icon to copy the JSON to the clipboard.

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
- Enable **Also check All** to search the **All** tab after the selected class.
- Set a fallback option for when preferred supports are unavailable.

### Battle exits unexpectedly

Check the **Script Exit** switches:

- Disable **Out of Commands Exit** if you want FGA to continue with card selection.
- Disable **Off-script Exit** if a battle can have a different number of turns.

### Preferred support error on Back

Add at least one enabled preferred servant or one default Craft Essence. Then try again. See [Support](support.md).
