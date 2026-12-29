---
title: Script Management
description: Select the active battle script. Review its commands and edit its team without changing other scripts.
tags:
    - battle
    - scripts
    - teams
---

# Script Management

A [battle config](config.md) can contain several scripts. Each script has its own commands, start point, notes, and team.
One script is active for automation.

## Select the active script

1. Open the config in the [Library](../app/library.md).
2. Under **Battle Scripts**, select the script card.
3. Use **Back** in the command editor to open the script list.
4. For multiple scripts, use **Active for automation** or the arrows to select a script.
5. Review the active script before you start a run.

Select a card to inspect its summary. This action keeps the current active script.
On a wide screen, the summary can appear beside the list.
The summary includes the team, notes, and command history. Select **Go to Script** to edit the commands.

## Manage scripts

| Task | Action |
| --- | --- |
| Add a script | Select **Create new script** in the list or the editor menu. The team editor opens. |
| Rename a script | Open the editor menu. Select **Rename**. Enter a name. Select **Confirm**. |
| Copy a script | Select **Copy** in the editor menu. The copy keeps the commands, team, notes, and start point. |
| Edit notes | Select **Notes** for the script. Keep script notes separate from team notes. |
| Delete a script | Select **Delete**. Review the script name before you approve the deletion. |

A new script or copy becomes active. Each config must keep at least one script.
Save or discard pending team changes before you delete the script.

Use the start selector on a script with commands to choose the first wave and turn.
Subsequent runs start at the first command.

Select **Script Exit** in the top bar to reach the switches below the script cards.
The [exit settings](script-maker.md#set-exit-settings) apply to every script in the config.

## Edit the team for one script

1. Open the script summary.
2. Select **Edit team for this script**.
3. Use **Select team** to copy a [saved team](teams.md) or create a team for this script.
4. Select a position to choose a servant or the support slot.
5. Select the appearance and skill versions for an owned servant.
6. Select **Apply** to update the draft.
7. Select the Mystic Code.
8. Select **Save to script** to save the draft and open [Script Maker](script-maker.md).

Drag a handle to change positions. You can also use the position menu to move a servant or swap two servants.
Use **Display options** to change the Atlas list or its filters.
With no pending changes, select **Continue**.

## Copy changes between teams

Each script keeps its own team copy. The team selector identifies the copy as **Saved in Battle Defaults**,
`Modified for this script`, or **Only in this script**.

| Action | What changes |
| --- | --- |
| **Reset script team** | The saved team replaces the script team, including unsaved edits. |
| **Replace saved team** | The current team, including unsaved edits, replaces the team in Battle Defaults. Other script copies stay unchanged. |
| **Save as new team in Battle Defaults** | FGA saves a separate team with a new name. The script stays unchanged. |
| `Remove from script` | The script loses its team. The saved team stays in Battle Defaults. |
| **Delete from Battle Defaults** | FGA deletes the saved team. Each script keeps its copy. |
| **Delete script team** | FGA deletes a team that exists only in this script. |

> [!WARNING]
> Confirm which copy you want to keep before you approve a reset or replacement.

## Keep unsaved work

- If the save fails, the team draft stays open. Try **Save to script** again.
- If the script no longer exists, open **Select team**. Use **Save as new team in Battle Defaults**.
- If you discard changes in the notes editor, the other team edits stay in the draft.
- For unsaved commands, see [Recover a script](script-maker.md#recover-a-script).
