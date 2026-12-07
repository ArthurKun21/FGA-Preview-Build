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

The editor reads servant names, faces, skills, and Mystic Codes from the Atlas data. See [Script Team and Field Display](script-team-and-field-display.md).

## Open Script Maker

1. Open a battle config.
2. Under **Battle Scripts**, tap the script card.

The editor opens for the selected script. Tap **Back** in the editor to open the script list.

The editor title is a menu. Tap the title to open the menu:

- **Create new script** creates a script and opens its party editor.
- The second group lists every script. Tap a script to open it in the editor. A check marks the script that is open.

On a wide screen, the script list and the script summary share the screen. On a small screen, tapping a script card opens its summary.

## Manage the Script List

The script list shows the exit settings and every script. When the config has more than one script, the list also shows an **Active** selector at the top. Use this selector to set the script that automation runs.

Each script card shows the script name, its notes, and the party preview. The preview shows one icon per party slot and the equipped Mystic Code. A script without a party shows empty slots.

Each card also shows:

- A summary of the commands, grouped by wave and turn.
- The start selector. See [Set the Start Point](#set-the-start-point).

On a wide screen, the selected card hides the command summary and the start selector.

Each card also has these actions:

| Action | Use |
| ------ | --- |
| **Notes** | Add or edit the notes for the script. |
| **Delete** | Delete the script. A confirmation dialog opens first. This action appears only when the config has more than one script. |

Opening a script summary does not change the active script. The **Active** selector and the up and down arrows change the active script. Creating or copying a script also makes the new script active.

Use the toolbar at the bottom of the list:

- **Add** creates a script and opens its party editor.
- The up and down arrows set the previous or next script as the active script. The toolbar shows the position, such as 2 of 3.

## Review the Script Summary

Tap a script card to open its summary. The summary shows:

- The party: one large icon per party slot and the equipped Mystic Code.
- The **Edit party** button.
- The notes of the script, when the script has notes.
- The action history of the script. The rows are read-only.

Tap **Edit party** to open the party editor. See [Manage the Party](#manage-the-party).

Tap **Go to** at the bottom of the summary to open the command editor for that script. The button shows the script name, such as **Go to Script 1**.

## Rename, Copy, and Delete a Script

Tap the overflow menu in the editor top bar:

| Action | Use |
| ------ | --- |
| **Rename** | Open the name dialog. Enter a name, then tap **Confirm**. The name cannot be blank. A script without a name uses its position, such as **Script 2**. |
| **Copy** | Duplicate the script and open the copy in the editor. When the script has a name, the copy gets the suffix **(Copy)**. |
| **Delete** | Delete the script. A confirmation dialog opens first. You cannot delete the last script. |

The copy keeps the commands, the party, the notes, and the start point of the source script.

## Manage the Party

The party drives the Atlas labels in the command editor and the Mystic Code in Master Skills. See [Script Team and Field Display](script-team-and-field-display.md).

Tap **Edit party** on the script summary to open the party editor.

The party editor has these rows and actions:

| Action | Use |
| ------ | --- |
| **Edit** (pencil icon) | Rename the party. A party without a name uses **Team**. |
| **Notes** row | Add or edit the notes for the party. |
| **Mystic Code** row | Open the equipped code. Without a code, the picker opens. See [Equip the Mystic Code](teams.md#equip-the-mystic-code). |
| Tap an empty slot | Open the servant picker for that slot. |
| Tap a filled slot | Open the servant detail screen. |
| Drag the handle of a filled slot | Swap the two servants. The app saves the order when the drag ends. |
| Open a filled slot, then tap **Remove servant** | Clear the servant slot. |
| **Select team** (top bar) | Open the team selector. See [Select the Team](#select-the-team). |

The servant detail screen also selects the skill versions of the servant. See [Select a Skill Version](teams.md#select-a-skill-version).

The party editor holds your changes as a draft. Tap **Apply** to save the draft and return to the script list. When the draft has no changes, the button shows **Continue** and opens the command editor instead. Tap **Back** to discard the draft. The draft includes the name and the notes.

## Select the Team

The selector lists the global teams. The party of the script takes the place of the team that you copied. **No team** clears the party. The script then uses the generic labels.

Tap a team to select it. The app copies the team into the script. Selecting the same team again keeps your local edits. Selecting a different team replaces the previous party. The selector closes after you select a team.

When you open the selector from the party editor, the selection stays in the draft until you tap **Apply**.

Tap **Save** in the top bar to save the current party as a new global team. Enter a name, then tap **Save**. The selector stays open. **Save** is available only when the script has a party.

Tap **Add** to create a party for this script. The app names it **Team N** and opens the party editor. This party is not a global team.

Each team row has a menu:

| Action | Use |
| ------ | --- |
| **Edit party** | Open the party editor. The selected row only. |
| **Overwrite with defaults** | Replace the party with the current content of its team. The selected row only. Offered when the party diverged from the team. A confirmation dialog opens first. |
| **Override with current team** | Replace the team with the current party. The team keeps its name. Offered when the team differs from the party. A confirmation dialog opens first. |
| **Remove from script** | Clear the party. The team stays. The selected row only. |
| **Delete** | Delete the global team after confirmation. The party stays. The selected row only. |
| **Delete team** | Clear a party that no global team backs. The selected row only. A confirmation dialog opens first. |

The menu is hidden when the script has no party.

## Set Exit Settings

The battle config has two exit settings. The script list shows them at the top.

- **Out of Commands Exit** ends the battle when the script has no commands left.
- **Off-script Exit** ends the battle when the battle reaches a wave or turn that the script does not define.

## Set the Start Point

The start point sets where automation starts a script on the first run. Use the start selector on the script card.

- The start point applies to the first run only. Later runs start at the first command.
- If the start point is no longer valid, automation starts at the first command.

## Save Changes

The command editor saves each change as you make it. It has no Save button. Tap **Back** to open the script list.

The party editor saves your changes when you tap **Apply**. See [Manage the Party](#manage-the-party).

## Editor Layout

```text
┌──────────────────────────────────────────────────────────┐
│ [Script name menu]                            [overflow] │
├──────────────────────────────────────────────────────────┤
│ Wave/turn chip | History strip                           │
│ [Delete] [Clear All] [History]                           │
├──────────────────────────────────────────────────────────┤
│ [Enemy Formation]                                        │
│ Enemy targets                                            │
├──────────────────────────────────────────────────────────┤
│ Servant 1 [target radio] [a] [b] [c]                     │
│ Servant 2 [target radio] [d] [e] [f]                     │
│ Servant 3 [target radio] [g] [h] [i]                     │
│ [Smart Target hint]                                      │
│ [Swap displayed members]                                 │
├──────────────────────────────────────────────────────────┤
│ [Command Spell] [Master Skills] [Order Change] [Attack]  │
└──────────────────────────────────────────────────────────┘
```

- **Top bar**: The script title opens the script menu. The overflow menu renames, copies, or deletes the script.
- **Action history strip**: Lists the actions of the script in order. Tap an action to select it. New actions are added after the selected action.
- **Delete, Clear All, History**: Delete the newest action, clear every action, or open the Action History pane. See [Action History, Delete, and Clear All](#action-history-delete-and-clear-all).
- **Wave and turn indicator**: Shows the wave and turn of the current editor position.
- **Enemy Formation**: Opens the formation dialog. See [Set Enemy Targets](#set-enemy-targets).
- **Enemy targets**: Contains the enemy buttons for the selected enemy formation.
- **Servant rows**: Contain the skill buttons and target selectors for each servant.
- **Smart Target hint**: Turns Smart Target on or off. See [Set Smart Target](#set-smart-target).
- **Swap displayed members**: Opens the swap dialog for the field display.
- **Bottom bar**: Opens Command Spell, Master Skills, and Attack. It shows Order Change only when it does not show a Mystic Code icon. Otherwise, open Master Skills and tap its Order Change skill.

The layout changes to fit the screen size. On a small screen, the action history strip sits above the control row. The control row has the wave and turn chip, Delete, Clear All, and History. On a wide screen, the Action History pane stays open next to the editor. The compact strip and the History button do not appear. Delete and Clear All stay in a small row above the embedded pane.

## Add Skills and Targets

Each servant has three skills. The codes are `a` to `i`: `a` to `c` for Servant 1, `d` to `f` for Servant 2, and `g` to `i` for Servant 3.

### Select a Target

Each servant row has a target selector labeled **Servant 1**, **Servant 2**, or **Servant 3**.

- Tap a target selector to select that servant as the target.
- Tap the selected target selector again to clear the target.

The selected target stays active until you change it.

### Set Smart Target

Smart Target sets which gesture adds a skill directly. Tap the gesture hint below the servant rows to turn Smart Target on or off.

| Smart Target | Tap a skill | Long press a skill |
| ------------ | ----------- | ------------------ |
| On | Adds the skill with the selected target. | Opens **Choose Target**. |
| Off | Opens **Choose Target**. | Adds the skill with the selected target. |

If you select no servant target, the direct gesture adds the skill without a target.

The hint below the servant rows states the current gestures. The hint uses the word **Hold** for a long press.

The Smart Target table applies to skill buttons without Atlas data. See the next section.

### Servant Skills with Atlas Data

When the team has a servant in a field slot, that servant's row uses the Atlas data:

- The row and the target selector show the servant's face and name.
- Each skill button shows the icon of its Atlas skill.
- A button without an Atlas skill keeps its letter code.

A skill button with an Atlas skill ignores the Smart Target setting. The button behaves as if Smart Target is On.

| Atlas target type | Tap the skill button |
| ----------------- | -------------------- |
| Special options | Opens the special option screen. See [Select Special Options](#select-special-options). |
| All allies | Adds the plain command at once. |
| One servant, or no target data | Adds the skill with the selected target selector. Without a selection, **Choose Target** opens. |

Long press a skill button with an Atlas skill to open the skill description. The description shows the skill name, icon, cooldown, and skill text.

- Tap **Use** to add the skill. **Use** does the same as a tap on the skill button.
- Tap **Dismiss** to close the description without a change.

See [Script Team and Field Display](script-team-and-field-display.md) to learn how the editor assigns servants to the field slots.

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

The **Selected Targets** section shows the sequence in order. Tap the close icon on a target chip to remove it. Tap the clear icon to remove every target.

For Master Skills and Command Spells, only the first target of the sequence applies.

The result is one command with several targets, such as `e([Ch2A]2)`. See [Servant Targets and Special Options](#servant-targets-and-special-options).

### Select Special Options

Some skills open a popup in the game: a choice between two or three options, an NP type change, or a transform. Script Maker reads these skills and their options from the Atlas data. New servants and new options appear with an Atlas data update. You do not need to update the app.

The **Servants with special skills** section appears on the Choose Target screen. It lists every servant whose skill in the same position has special options. Each card shows the servant face icon and the skill icon.

- Tap the card to open the special option screen.
- Tap the info button on the card to see the skill description and an image of the in-game popup.

The special option screen shows the skill icon, name, and skill description. It shows the cooldown when the Atlas data has one. The screen also shows:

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
| One servant | The direct gesture adds the skill with the selected servant. The other gesture opens **Choose Target** with Servant 1, 2, and 3 only. |
| Order Change | Opens **Order Change**. |

## Set Order Change

Tap **Order Change** in the bottom bar. When the bottom bar shows a Mystic Code icon, open **Master Skills** and tap the Order Change skill instead.

1. Select the starting member. This servant is in the front line.
2. Select the sub member. This servant is in the back line.
3. Tap **Ok** to add the action. Tap **Cancel** to close the screen without a change.

The command text is `l[x13]`. Master Skill 3 switches front position 1 with back position 3.

If the last action is a bare `l` (Master Skill 3 with no target), Script Maker deletes it before it adds the Order Change action.

Recording an Order Change also moves the matching servants in the editor's field display, so later skill codes keep resolving against the right servants. See [Script Team and Field Display](script-team-and-field-display.md).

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

When the team has servants, each NP button shows that servant's face and NP name. The attack sequence shows the same face and NP name for each NP card.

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

The editor records every change you make. Deletions are permanent: you cannot bring back a removed action.

- Tap **Delete** to remove the newest action. The script returns to its state before that action.
- Tap **Clear All**, then tap **Clear**, to delete every action from the script.
- Tap **History** to open the Action History pane.
- On a wide screen, the Action History pane is always open next to the editor. The compact strip and the History button do not appear. Delete and Clear All remain in a small row above the pane.

The Action History pane lists every recorded action in order. The rows group by wave and turn. The pane highlights the action at the editor position. In the compact pane, it highlights the newest action.

Each row shows the Atlas data of the recorded action. A skill row shows the servant name, the face, the skill name, and the command text. An attack row shows the NP name, the card type, and the command text. A Master Skill row shows the Mystic Code and the skill name. A row without matching Atlas data shows the command text only. See [Script Team and Field Display](script-team-and-field-display.md).

- In the compact pane, tap an earlier entry to restore the script to the state right after that action. A dialog states how many later actions the restore deletes. Tap **Confirm** to continue.
- In the wide pane, tap an entry to move the editor position to that action. The app deletes no actions.
- Tapping the newest entry does nothing in the compact pane.
- The deleted actions disappear from the pane. You cannot restore them again.
- **Clear All** resets the script and empties the action history. The cleared actions cannot be restored.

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
| Automation uses a different script | Use the **Active** selector at the top of the script list, or the up and down arrows. |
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
| Names show in Japanese | The Atlas data has no translation for your language. The app shows the Atlas original. |
| Automation starts at the wrong command | Review the start selector on the script card. The start point applies to the first run only. |
| An enemy button does not appear | Tap the **Enemy Formation** button. Select the formation that the battle uses. |
| The enemy target disappeared | You changed the enemy formation. The change deletes the recorded target. Tap the enemy again to set the target. |
| Order Change does not select the expected servants | Review the starting and sub members. The command text uses `l[x..]`. |
| Command Spell cannot be added | Each script allows three command spells. Delete one from the script to add another. |
| An edit went wrong | Tap **Delete** to remove the newest action. Or open the Action History pane and restore an earlier state. |
| Automation exits at a turn | Review the **Off-script Exit** and **Out of Commands Exit** settings. |

## Related Documentation

- [Auto Battle](../scripts/in-battle/auto-battle.md) explains how automation executes battle commands.
- [Card Priority](card-priority.md) explains how automation selects face cards.
- [Teams](teams.md) explains the global teams, the team editor, and the skill versions.
- [Script Team and Field Display](script-team-and-field-display.md) explains how the editor maps the team to the field display, order changes, and transformations.
