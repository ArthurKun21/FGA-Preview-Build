---
title: Script Maker Guide
description: Create and manage battle scripts in FGA Preview. Set skills, attacks, targets, Master Skills, and start points for automated battles.
tags:
    - battle
    - skills
    - commands
    - configuration
---

# Script Maker Guide

Script Maker creates battle scripts. A battle script is a list of commands. Automation runs the commands during a battle.

A battle config can hold several scripts. One script is active for each battle. Each script has its own commands, name, notes, start point, and party.

A party holds up to six servants and one Mystic Code. The party belongs to the script. When you select a global team for a script, the script copies the team. You manage global teams in the **Teams** tab. See [Teams](teams.md).

The editor reads servant names, faces, skills, and Mystic Codes from Atlas. See [Script Management](script-management.md) for team and script actions.

## Open Script Maker

1. Open a battle config.
2. Under **Battle Scripts**, tap the script card.

The editor opens for the selected script. Tap **Back** in the editor to open the script list.

The editor title is a menu. Tap the title to open the menu:

- **Create new script** creates a script and opens its party editor.
- The second group lists every script. Tap a script to open it in the editor. A tick marks the open script.

On a wide screen, the script list and the script summary share the screen. On a small screen, tapping a script card opens its summary.

## Manage the Script List

The list includes every script in the config. For multiple scripts, use **Active for automation** to choose the script that FGA runs.

Each script card shows the script name, its notes, and the party preview. The preview shows one icon per party slot and the equipped Mystic Code. A script without a party shows empty slots.

If the script has commands, the card also includes:

- A summary of the commands, grouped by wave and turn.
- The start selector. See [Set the Start Point](#set-the-start-point).

The start selector stays on the card when the summary opens beside the list.

Each card also has these actions:

| Action | Use |
| ------ | --- |
| **Notes** | Add or edit the notes for the script. |
| **Delete** | Delete the script. A confirmation dialog opens first. This action appears only when the config has more than one script. |

Opening a script summary keeps the current active script. When you create or copy a script, FGA activates the new script.

Use the toolbar at the bottom of the list:

- **Create new script** creates a script and opens its party editor.
- The up and down arrows set the previous or next script as the active script. The toolbar shows the position, such as 2 of 3.

## Review the Script Summary

Tap a script card to open its summary. The summary shows:

- The party: one large icon per party slot and the equipped Mystic Code.
- The **Edit team for this script** button.
- The notes of the script, when the script has notes.
- The command history. To change a command, open the editor.

Tap **Edit team for this script** to open the party editor. See [Manage the Party](#manage-the-party).

Tap **Go to Script** to edit the script named in the title.

## Rename, Copy, and Delete a Script

Tap the overflow menu in the editor top bar:

| Action | Use |
| ------ | --- |
| **Rename** | Enter a name. Tap **Confirm**. A script without a name uses its position, such as **Script 2**. |
| **Copy** | Duplicate the script and open the copy in the editor. When the script has a name, the copy gets the suffix **(Copy)**. |
| **Delete** | Delete the script. A confirmation dialog opens first. You cannot delete the last script. |

The copy keeps the commands, the party, the notes, and the start point of the source script.

## Manage the Party

The party determines the Atlas labels in the command editor and the Mystic Code in Master Skills.

Tap **Edit team for this script** on the script summary. Changes apply only to this script unless you save them separately in Battle Defaults.

The party editor has these rows and actions:

| Action | Use |
| ------ | --- |
| **Edit** (pencil icon) | Rename the party. A party without a name uses **Team**. |
| **Notes** row | Add or edit the notes for the party. |
| **Mystic Code** row | Open the equipped code. Without a code, the picker opens. See [Equip the Mystic Code](teams.md#equip-the-mystic-code). |
| Tap an empty slot | Open the servant picker for that slot. |
| Tap a filled slot | Open the servant detail screen. |
| Drag the handle of a filled slot | Swap the two servants in the draft. |
| `Remove servant` in a filled slot | Clear the servant slot. |
| **Select team** (top bar) | Open the team selector. See [Select the Team](#select-the-team). |

The servant detail screen also selects the skill versions of the servant. See [Select a Skill Version](teams.md#select-a-skill-version).

Tap **Apply** on the servant detail screen to update the party draft. The editor returns to the party.

Tap **Save to script** to save the party, its name, and its notes.
With no pending changes, tap **Continue** to open Script Maker.

If the save fails, the draft stays open so you can try again. If the script no longer exists, open **Select team** and choose **Save as new team in Battle Defaults** to keep your draft.

If you tap **Back** with unsaved changes, the app asks before discarding them.

## Select the Team

1. Open **Select team** in the party editor.
2. Select a saved team or create a team for this script.
3. Review the starting members, substitutes, and Mystic Code.
4. Tap **Save to script** to keep the draft.

The script keeps an independent copy. Selecting the same team again keeps local edits.
See [Copy changes between teams](script-management.md#copy-changes-between-teams) before you reset a copy or replace a saved team.

## Set Exit Settings

Tap **Script Exit** in the top bar to reach the settings below the script cards.
Both switches apply to all scripts in the config.

- **Out of Commands Exit** stops automation when the script has no turns left.
- **Off-script Exit** also stops automation when the current wave requires a turn that the script does not define.

## Set the Start Point

The start point sets where automation starts a script on the first run. Use the start selector on the script card.

- The start point applies to the first run only. Later runs start at the first command.
- If the start point is no longer valid, automation starts at the first command.

## Save Changes

The command editor saves changes automatically. Tap **Back** to open the script list.
In the script notes editor, **Save** and **Back** both request a save.

The party editor saves your changes when you tap **Save to script**. See [Manage the Party](#manage-the-party).

## Recover a script

If FGA cannot read or save a script, the recovery screen opens.

- For a temporary failure, tap **Retry**. A successful retry returns you to the editor.
- If FGA cannot update the original script, use **Save as new script** when a draft is available.
- If the copy fails, the draft stays open. Correct the storage problem before you try again.

> [!WARNING]
> **Discard and leave** permanently deletes unsaved commands and notes. Cancel the dialog to keep the draft open.

## Editor Layout

```text
┌──────────────────────────────────────────────────────────┐
│ [Script name menu]                            [overflow] │
├──────────────────────────────────────────────────────────┤
│ Wave/turn chip | History strip                           │
│ [Delete selected command] [Clear All] [Action Commands]  │
├──────────────────────────────────────────────────────────┤
│ [Enemy Formation]                                        │
│ Enemy targets                                            │
├──────────────────────────────────────────────────────────┤
│ Servant 1 [target radio] [a] [b] [c]                     │
│ Servant 2 [target radio] [d] [e] [f]                     │
│ Servant 3 [target radio] [g] [h] [i]                     │
│ Skill gestures and Smart Target switch                   │
│ [Swap displayed members]                                 │
├──────────────────────────────────────────────────────────┤
│ [Command Spell] [Master Skills] [Order Change] [Attack]  │
└──────────────────────────────────────────────────────────┘
```

- **Top bar**: The script title opens the script menu. The overflow menu renames, copies, or deletes the script.
- **Action history strip**: Select a command for deletion. New actions go at the end of the script.
- **Delete selected command**, **Clear All**, and **Action Commands**: See [Action history](#action-history-delete-and-clear-all).
- **Wave and turn indicator**: Identifies the destination for the next command.
- **Enemy Formation**: Opens the formation dialog. See [Set Enemy Targets](#set-enemy-targets).
- **Enemy targets**: Contains the enemy buttons for the selected enemy formation.
- **Servant rows**: Contain the skill buttons and target selectors for each servant.
- **Smart Target**: Switches the gestures for the listed skill buttons. See [Set Smart Target](#set-smart-target).
- `Swap displayed members`: Opens the dialog for the field positions.
- **Bottom bar**: Opens Command Spell, Master Skills, and Attack. It shows Order Change only when it does not show a Mystic Code icon. Otherwise, open Master Skills and tap its Order Change skill.

On a small screen, use the strip to select a command. On a wide screen, use the list beside the editor.
The selection hint identifies the command for deletion. **Add at end** identifies the destination for new commands.

## Add Skills and Targets

Each servant has three skills. The codes are `a` to `i`: `a` to `c` for Servant 1, `d` to `f` for Servant 2, and `g` to `i` for Servant 3.

### Select a Target

Each servant row has a target selector labeled **Servant 1**, **Servant 2**, or **Servant 3**.

- Tap a target selector to select that servant as the target.
- Tap the selected target selector again to clear the target.

The selected target stays active until you change it.

### Set Smart Target

Use the **Smart Target** switch below the skills to change which gesture adds a skill directly. The switch shows **On** or **Off** and lists the affected skill letters. It appears only when it changes what a gesture does.

| Smart Target | Tap a skill | Long press a skill |
| ------------ | ----------- | ------------------ |
| On | Adds the skill with the selected target. | Opens **Choose Target**. |
| Off | Opens **Choose Target**. | Adds the skill with the selected target. |

If you select no servant target, the direct gesture adds the skill without a target.

For servant skills, the table applies only to buttons without Atlas data.

### Servant Skills with Atlas Data

When the team has a servant in a field slot, that servant's row uses the Atlas data:

- The row and the target selector include the servant's face and name.
- Each skill button shows the icon of its Atlas skill.
- A button without an Atlas skill keeps its letter code.

An Atlas servant skill ignores Smart Target. Tap to use the skill or long-press to see its details.

| Atlas target type | Tap the skill button |
| ----------------- | -------------------- |
| Special options | Opens the special option screen. See [Select Special Options](#select-special-options). |
| All allies | Adds the plain command at once. |
| One servant, or no target data | Adds the skill with the selected target selector. Without a selection, **Choose Target** opens. |

Long press a skill button with an Atlas skill to open the skill description. The description shows the skill name, icon, cooldown, and skill text.

- Tap **Use** to add the skill. **Use** does the same as a tap on the skill button.
- Tap **Dismiss** to close the description without a change.

See [Script team positions](script-team-and-field-display.md) for the mapping between servants and field slots.

### Choose a Target

The **Choose Target** screen shows the field servants as tiles. The bottom bar has **No Target** and **Custom Target**. When the team has servants, each servant tile shows that servant's face and name.

Select one option to add the skill with that target.

### Build a Custom Target

Some skills apply several targets in a row. Use the Custom Target screen to build such a sequence.

1. Tap **Custom Target** on the **Choose Target** screen.
2. Tap the targets in the order that the skill uses them.
3. Tap **Apply**. Tap **Cancel** to discard the sequence.

The screen lists these target groups:

| Group | Options |
| ----- | ------- |
| Field Targets | Servant 1, Servant 2, Servant 3. Left and Right target the left or right servant position of a two-servant field. |
| Choice (2 Options) | Option 1 or Option 2 of a two-choice popup. |
| Choice (3 Options) | Option 1, 2, or 3 of a three-choice popup. |
| Transform | The transform action. |

The **Selected Targets** section lists the sequence in order. Tap the close icon to delete one target. Tap the clear icon to clear all targets.

For Master Skills and Command Spells, only the first target of the sequence applies.

The result is one command with several targets, such as `e([Ch2A]2)`. See [Servant Targets and Special Options](#servant-targets-and-special-options).

### Select Special Options

Some skills open a popup in the game: a choice between two or three options, an NP type change, or a transform. Script Maker reads these skills and their options from the Atlas data. New servants and new options appear with an Atlas data update. You do not need to update the app.

The **Servants with special skills** section appears on the Choose Target screen. It lists every servant whose skill in the same position has special options. Each card shows the servant face icon and the skill icon.

- Tap the card to open the special option screen.
- Tap the info button on the card to see the skill description and an image of the in-game popup.

The special option screen includes the skill icon, name, and description. It includes the cooldown when Atlas supplies one.
If Atlas lacks an effect amount, the description omits the value or uses `?`.

The screen also shows:

| Item | Meaning |
| ---- | ------- |
| Transform line | The form of a transform that is not tied to an option. |
| Popup title | The title of the in-game popup. |
| Option buttons | One button per popup option. The labels are the option names from the Atlas data. |
| Transform caption | Below an option button, the form that this option changes the servant into. A caption for a different servant also shows the face icon of that form. |
| Transform button | The only button for a skill that only transforms the servant. |
| Info button | Shows the image of the in-game popup. |

Tap an option button to add the skill with that option. Some options also need a servant target. If you selected a servant target before you tap the option, the app adds the command at once. If you did not select a servant target, Choose Target opens. Select the servant there.

Some skills need a special option and a target. Parentheses hold both. For example, `e([Ch2A]2)`.

## Configure Master Skills

Tap **Master Skills** to open the Master Skills screen. The **Mystic Code** row shows the Mystic Code of the party. The row is a preview. You cannot tap it.

- The row shows the name and the icon of the equipped code.
- The row shows **No mystic code set** when the party has no code.
- Set or clear the code in the party editor. See [Manage the Party](#manage-the-party).

When the Atlas data resolves the equipped code, the screen lists the code's skills. Each row shows the skill icon, the name, the description, and its letter code. Without a resolved code, the screen shows the three letter buttons.

The top bar has the gender toggle. Tap it to switch all Mystic Code icons in the app between the male master and the female master.

The **Master Skills** button in the bottom bar shows the icon of the equipped Mystic Code. Without an equipped code, the button shows the standard icon.

Master Skill codes are `j`, `k`, and `l`. Each Master Skill uses the target type that the Atlas data defines for it.

| Target type | Result |
| ----------- | ------ |
| No target | Adds the skill at once. |
| One servant | With a servant selected, the direct gesture uses that servant and the other gesture opens **Choose Target**. Without a selection, both gestures open **Choose Target**. |
| Unknown or missing skill data | Follows the [Smart Target table](#set-smart-target). |
| Order Change | Opens **Order Change**. |

## Set Order Change

Tap **Order Change** in the bottom bar. When the bottom bar shows a Mystic Code icon, open **Master Skills** and tap the Order Change skill instead.

1. Select the starting member. This servant is in the front line.
2. Select the sub member. This servant is in the back line.
3. Tap **Ok** to add the action. Tap **Cancel** to close the screen without a change.

The command text is `l[x13]`. Master Skill 3 switches front position 1 with back position 3.

If the last action is a bare `l` (Master Skill 3 with no target), Script Maker deletes it before it adds the Order Change action.

Order Change also moves the servants in the editor. Later skill codes refer to the new positions.

## Add Command Spells

Tap **Command Spell**. The dialog title shows how many uses remain, such as **Command Spell (2)**.

Tap a spell, then choose a servant target.

| Code | Spell | Effect |
| ---- | ----- | ------ |
| `o` | CS1 | Full NP charge |
| `p` | CS2 | Full HP restore |

Each script can contain up to three command spells. If no uses remain, Script Maker shows **Ran out of Command Spell(s)** instead.

## Add an Attack

Tap **Attack** to open the attack screen.

1. Select up to three cards. Select NP cards for Servant 1, 2, or 3, and Command Cards as needed.
2. Select a Command Card more than once if needed. Each NP card can appear only once.
3. Command Cards fill the empty slots.
4. Tap a card in the sequence to delete it.
5. Tap **Next Turn in same wave** or **Next Wave**.

**Next Turn in same wave** adds the attack and moves to the next turn. **Next Wave** adds the attack and moves to the next wave.

When the team has servants, each NP button shows that servant's face, NP name and known
card type. The attack order uses the same labels. After an NP type choice, **Base NP**
identifies the original NP for that appearance. See [Field positions](script-team-and-field-display.md#how-the-editor-tracks-positions).

The top bar has the **View command card setup** action. It opens a pane with the command-card setup for the current wave and turn. When the setup comes from an earlier wave or turn, the pane shows that source. Tap **Edit command card setup** to open the rule editor.

| Code | Meaning |
| ---- | ------- |
| `{` and `}` | Start and end one attack. |
| `4`, `5`, `6` | NP for Servant 1, 2, or 3. |
| `N` | Command Card. |
| `n0`, `n1`, `n2` | Legacy codes for zero, one, or two Command Cards before the NP. |
| `,` | End the turn. |
| `,#,` | End the wave. |

For example, `{4NN},` is one attack in a turn. It uses the NP for Servant 1, and two Command Cards fill the other slots.

## Set Enemy Targets

Tap the **Enemy Formation** button above the enemy buttons. The dialog lists the formations: **3**, **6**, **Raid**, and **Raid v2**.

1. Select the formation that the battle uses.
2. Tap **Save**. Tap **Cancel** to close the dialog without a change.

The enemy buttons match the formation. A formation change records an action in the history. The change also clears the selected enemy target and deletes its recorded target action.

The **Raid** formation shows the raid boss button on top, and three minion buttons below. The **Raid v2** formation shows the raid boss button on top, and six minion buttons in two rows of three.

- Tap an enemy to add an enemy target action to the command.
- Tap the same enemy again to clear it.

Select an enemy target before you add an action that needs an enemy target. The button label matches the target name in the table. On a small screen, the button shows only the letter or the minion number.

| Code | Target | Formation |
| ---- | ------ | --------- |
| `t1` | Enemy A, left | 3 enemies |
| `t2` | Enemy B, center | 3 enemies |
| `t3` | Enemy C, right | 3 enemies |
| `t[A-L2]` to `t[F-L2]` | Enemy A to Enemy F | 6 enemies |
| `t[RaidBoss-L3]` | Raid boss | Raid |
| `t[RM1-L3]` to `t[RM3-L3]` | Raid minion 1 to 3 | Raid |
| `t[RaidBoss-L4]` | Raid boss | Raid v2 |
| `t[RM1-L4]` to `t[RM6-L4]` | Raid minion 1 to 6 | Raid v2 |

Script Maker writes the codes in the table when you tap an enemy button. It also reads the legacy codes `t4` to `t9` for the 6-enemy formation, and `tR`, `tX`, `tY`, and `tZ` for the Raid formation. A legacy code targets the same enemy as the new code. The Raid v2 formation has no legacy codes.

## Action History, Delete, and Clear All

> [!WARNING]
> Command deletion is permanent. Copy the script first if you need the original sequence.

The history groups actions by wave and turn. It describes this script. For previous runs, see [History](../app/history.md).

| Task | Procedure |
| --- | --- |
| Delete one command | Select the command in the strip or editor list. Tap **Delete selected command**. Ordinary skills disappear immediately. |
| Delete an attack | Read the confirmation dialog. The later commands stay in the script. |
| Delete a turn or wave boundary | Review the attached attack. Deletion also deletes that attack and merges the next turn or wave into this one. |
| Keep only the first part of a script | Open **Action Commands**. Choose the last command to keep. Review the count. Tap **Delete later commands**. |
| Delete every command | Tap **Clear All**. Approve the deletion in the dialog. |

History groups consecutive Command Cards within an attack, including cards that fill empty slots. For example, `{4NN},` shows the NP followed by **2 Command Cards**. An attack with three NPs has no Command Card row.

Skill rows identify the servant and skill. Attack rows include the NP name and card type when available.
Master Skill rows identify the Mystic Code and skill. If Atlas cannot match the action, the row contains only the command.

## Remaining Commands During a Run

When you pause a battle, the pause screen lists the commands that the current run has not run yet. The list groups commands by wave and turn. A command leaves the list after automation runs it.

## Command Reference

### Servant Skills

| Code | Servant | Skill | Color |
| ---- | ------- | ----- | ----- |
| `a`, `b`, `c` | Servant 1 | Skills 1, 2, 3 | Red |
| `d`, `e`, `f` | Servant 2 | Skills 1, 2, 3 | Blue |
| `g`, `h`, `i` | Servant 3 | Skills 1, 2, 3 | Orange |

### Master Skills and Command Spells

| Code | Action |
| ---- | ------ |
| `j`, `k`, `l` | Master Skills 1, 2, 3 |
| `o` | Command Spell CS1: full NP charge |
| `p` | Command Spell CS2: full HP restore |

### Servant Targets and Special Options

| Code | Meaning |
| ---- | ------- |
| `1`, `2`, `3` | Target Servant 1, 2, or 3 |
| `7`, `8` | Left or right button for a two-option action |
| `K`, `U` | Legacy codes for the first or second option |
| `[Ch2A]`, `[Ch2B]` | Option A or B for a two-choice skill |
| `[Ch3A]`, `[Ch3B]`, `[Ch3C]` | Option A, B, or C for a three-choice skill |
| `[Tfrm]` | Transform action |
| `[x12]` | Order Change target. Use it with Master Skill 3, such as `l[x12]`. |

Some skills need more than one target. Use parentheses for multiple targets. For example, `e([Ch2A]2)` applies skill `e` with option A and servant target 2.

Order Change in older command text can use `x12` without Master Skill 3. Script Maker still reads this form.

## Example Commands

The examples below use command text. The editor writes attacks in braces, such as `{4NN},`. Command text without braces is also valid.

### Three-Wave Farm

```text
abc1jkl,#,def2,#,ghi3
```

- Wave 1: skills `a` and `b`, skill `c` on Servant 1, then Master Skills `j`, `k`, and `l`.
- Wave 2: skills `d` and `e`, skill `f` on Servant 2.
- Wave 3: skills `g` and `h`, skill `i` on Servant 3.

### NP Loop

```text
a1b1c1j1456,#,456,#,456
```

- Wave 1: skills `a`, `b`, and `c` on Servant 1, Master Skill `j` on Servant 1, then NPs 4, 5, and 6.
- Waves 2 and 3: NPs 4, 5, and 6.

### Order Change

```text
a1b1l[x13]k2456,#,456,#,456
```

- Wave 1: skills `a` and `b` on Servant 1.
- Order Change switches front position 1 with back position 3.
- Master Skill `k` on Servant 2, then NPs 4, 5, and 6.
- Waves 2 and 3: NPs 4, 5, and 6.

## Troubleshooting

| Problem | Review |
| ------- | ------ |
| Automation uses a different script | Use **Active for automation** at the top of the script list or the up and down arrows. |
| A skill uses the wrong target | Review the target selector for the servant row. Review the Smart Target setting and the gesture you used. |
| A skill adds without a target | You did not select a servant target. Tap a target selector before you tap the skill. |
| A skill option screen does not appear | Only skills with special options open the special option screen. |
| A skill button shows a letter, not an icon | The party has no servant in that slot. Or the Atlas data has no skill for that slot. |
| The script card shows empty party slots | The script has no party. Open the party editor and select a team. See [Select the Team](#select-the-team). |
| A team edit does not change a script | The script runs with its own copy. See [Select the Team](#select-the-team). |
| The **Mystic Code** row does not open a picker | The row is a preview. Set the code in the party editor. See [Manage the Party](#manage-the-party). |
| The Order Change button is missing from the bottom bar | The bottom bar shows a Mystic Code icon. Open **Master Skills** and tap its Order Change skill. |
| A long press opens a skill description | Skills with Atlas data use the long press for the description. Tap **Use** in the description to add the skill. |
| History rows show the command only | The recorded servant, skill, or Mystic Code no longer matches the party. Restore the party or record the action again. |
| Names appear in Japanese | Atlas has no translation for your language. FGA uses the original name. |
| Automation starts at the wrong command | Review the start selector on the script card. The start point applies to the first run only. |
| An enemy button does not appear | Tap the **Enemy Formation** button. Select the formation that the battle uses. |
| The enemy target disappeared | You changed the enemy formation. The change deletes the recorded target. Tap the enemy again to set the target. |
| Order Change does not select the expected servants | Review the starting and sub members. The command text uses `l[x..]`. |
| Command Spell cannot be added | Each script allows three command spells. Delete one from the script to add another. |
| An edit went wrong | Review the affected commands. Delete the incorrect command or the commands after the last correct step. Enter the required sequence again. |
| Automation exits at a turn | Review the **Off-script Exit** and **Out of Commands Exit** settings. |

## Related Documentation

- [Auto Battle](../scripts/in-battle/auto-battle.md) explains how automation executes battle commands.
- [Card Priority](card-priority.md) explains how automation selects face cards.
- [Teams](teams.md) explains the global teams, the team editor, and the skill versions.
- [Script team positions](script-team-and-field-display.md) explains position changes and transformations.
